Good topic. Short version: the index filling up and the ingestion being slow are the same problem. Excel is being turned into far more index documents than it should be, and every one of those costs a vector, a text copy, and an upload. Fix the shape of what goes in first, then scale the workers.

Why Excel blows up the index

A spreadsheet chunked row by row produces thousands of chunks per sheet. Each chunk carries an embedding of 1536 or 3072 floats, which is 6 to 12 KB on its own, plus the text, plus metadata. A 50k-row workbook becomes hundreds of MB of index.
Row chunks are also poor retrieval units. The header is lost, numbers embed badly, and a question like "total sales in Q3" is not answerable by similarity search anyway.
Re-uploads of the same workbook usually add new documents instead of replacing old ones unless the document key is deterministic.

Shrink what goes into the index

Treat spreadsheets as structured data, not prose. Load each sheet into a table store such as Postgres, DuckDB, or Parquet on Blob. Index only a small description per sheet: name, column schema, a few sample rows, and an LLM-written summary. At query time, route table questions to text-to-SQL over the stored data. This typically cuts spreadsheet index volume by 99 percent and gives better answers.
Where you still need vector chunks of a sheet, chunk by logical groups of rows with the header repeated, not per row or per cell.
On the Azure AI Search side, turn off vector storage copies with stored: false on the vector field and enable scalar or binary quantization. Together those roughly halve vector storage. Mark the content field non-retrievable and keep a blob pointer plus offsets instead of storing full text twice.
Use a smaller embedding dimension. text-embedding-3-large truncated to 1024 dims loses little quality and saves two thirds of the vector footprint.
Make the document key a hash of file id plus chunk index, and use merge-or-upload, so re-ingestion replaces rather than appends. Add a purge path for deleted or superseded files.

Check the tier

S3 HD is built for many small tenant indexes, with a lower storage ceiling per partition than standard S3. If you have a few large indexes, S3 HD is the wrong tier and you will keep hitting storage no matter how you tune. Standard S3 or the L-series storage-optimized tiers fit better, and partitions add storage while replicas add query throughput. Tier changes require a new service and reindex, so decide this before the next big load.

Make ingestion fast

More workers helps, but only if the work is split so workers can run in parallel. One function that parses a whole workbook, embeds, and uploads will hit timeouts and never use a second instance.

Fan out. Blob trigger puts one message per file on a queue. A splitter function breaks the workbook into sheets or row ranges and enqueues each as its own message. Worker functions embed and upload one batch each. Durable Functions fan-out/fan-in or Service Bus both work.
Batch the expensive calls. Send up to 2048 inputs per embedding request, and upload to Search in batches of several hundred documents rather than one at a time. Single-document uploads are the most common cause of slow indexing.
Scale the Function App horizontally with a Premium or Flex Consumption plan. For Python, set FUNCTIONS_WORKER_PROCESS_COUNT above 1 and use async I/O, since each Python worker process handles one invocation at a time.
Expect the embedding endpoint to be the real bottleneck. Raise the TPM quota or use provisioned throughput, and add exponential backoff on 429s so retries do not amplify load.
Parse Excel in streaming mode with openpyxl read-only or calamine, so a large workbook does not exhaust memory and crash the instance.

Two things would sharpen this advice: how you chunk Excel today, and whether your index count is many small indexes or a few large ones. The second decides whether S3 HD stays.


=============================================================================================================================================================





Yes, and this is the highest-leverage change you can make. The trick is to stop thinking of "the Excel file" as one thing. A workbook is really three things with different best formats: the data, the meaning of the data, and the original file.

**Convert the data to Parquet**

Each sheet becomes one Parquet file in Blob Storage. Parquet is columnar and compressed, so a 200 MB workbook typically lands at 10 to 30 MB and loads in seconds with pandas, polars, or DuckDB. It keeps types, so dates and numbers stay dates and numbers instead of strings. For messy sheets with merged headers or multiple tables per sheet, a normalization step at conversion time pays for itself: detect the header row, drop blank rows and columns, and name the columns.

For the question-answering side, DuckDB can query Parquet in Blob directly with no database server. Postgres is the better choice if you need concurrent users, row-level security, or joins across many uploaded files.

**Index only the description**

What goes into Azure AI Search is one small document per sheet, not the rows:

- Sheet name, file name, owner, upload date
- Column names with inferred types and a few example values each
- Row count and a short LLM-generated summary of what the table is about
- A pointer to the Parquet file

That document is a few KB with one vector. A workbook that used to produce 50,000 index entries now produces 5. Index growth from spreadsheets effectively stops.

**Keep the original in Blob**

Store the uploaded .xlsx as-is for audit, download, and reprocessing when you improve the converter. It costs cents and never touches the index.

**How it stays usable at query time**

The RAG pipeline becomes a router:

1. Search the index normally. If the top hits are spreadsheet descriptions, the question is about tabular data.
2. Hand the LLM the matching sheet schema and samples, and ask it to write a SQL query.
3. Run the query against the Parquet file with DuckDB, with a row limit and a read-only connection.
4. Return the result rows to the LLM to phrase the answer, with the file and sheet cited.

This answers aggregations, filters, and lookups that vector search over row chunks could never do reliably. A question like "which region missed target in March" becomes a real query instead of a guess from the nearest-looking rows.

**When you still want some text chunks**

Some sheets are really documents: a list of policy notes, a glossary, free-text comments. Detect these by column type: if a sheet is dominated by long text columns, chunk those rows in groups of 20 to 50 with the header repeated and index them as normal text. Numeric-heavy sheets go to Parquet only. A simple heuristic on average cell length and fraction of numeric cells handles most workbooks.

**Conversion pipeline**

Blob trigger on .xlsx upload, then a function that streams the workbook with openpyxl in read-only mode or calamine, writes one Parquet per sheet, computes the schema and samples, calls the LLM once for the summary, and uploads the handful of index documents. Parsing and writing Parquet is fast enough that a single function invocation handles most workbooks. Only very large multi-sheet files need fan-out per sheet.

**What you give up**

Formulas, formatting, charts, and cell comments do not survive. Values are stored as computed, which is what you want for answering questions. If users ask about how a number was calculated, keep the original file for that and point them to it.

If you tell me what kinds of spreadsheets dominate your uploads, financial tables, lists, exports from another system, I can suggest the right normalization rules and whether DuckDB or Postgres fits.





==================================================================================================================================================================================
No. Parquet captures the cell values only. Everything else in a workbook needs its own handling, and for most of it the honest answer is that nothing in a RAG index can hold it faithfully, so you store it separately and index a description of it.

Here is what a workbook can contain and what to do with each.

**Charts**

A chart is a rendering of cell data that is already in your Parquet file, so the numbers are not lost. What is lost is the fact that someone chose to present that data as a chart, plus the title and axis labels. openpyxl exposes chart objects with their title, type, and the cell ranges they reference. Extract that into a short text record: "Bar chart 'Revenue by region' on sheet Sales, plotting B2:B14 against A2:A14". Index that text. If a user asks about the chart, the router answers from the underlying data and can say which chart it came from. Rendering the chart to an image requires LibreOffice or Excel itself, and it is rarely worth it.

**Embedded images**

openpyxl can pull images out of a sheet. Store each as a file in Blob, run it through a vision model or Azure Document Intelligence to get a caption or OCR text, and index that text with a pointer to the image. This is the same path you should already use for images inside PDFs. If the image is a screenshot of a table, OCR recovers the data and you can treat it like a small sheet.

**Formulas**

Values are what matter for answering questions, so Parquet of the computed values is correct for retrieval. If the "how" matters, formulas can be extracted as text per cell and stored in a sidecar JSON, indexed only as a summary of which columns are computed and how. Note that openpyxl reads either formulas or cached values, not both at once, so you open the file twice. Files saved by tools other than Excel may have no cached values at all, which means you need LibreOffice headless to recalculate.

**Pivot tables**

A pivot is a view over a source range. Index the source data as a sheet, and record the pivot's layout as text the same way as a chart. Do not try to index the pivot's rendered cells as a separate table.

**Cell comments and notes**

These are often the most valuable free text in a workbook. Extract them as text with their cell reference and sheet, and index them as normal text chunks.

**Merged cells, multi-table sheets, and formatting**

These affect parsing, not storage. Your conversion step must unmerge headers, split sheets that contain more than one table, and detect header rows. Colors and fonts carry meaning sometimes, red cells for overdue items for example, but there is no good general way to keep that. Accept the loss unless a specific customer workbook depends on it.

**Hidden sheets, data validation lists, named ranges, macros**

Hidden sheets should still be converted, but flagged so the router can respect visibility if it matters. Named ranges give you good human names for data regions and are worth recording. Data validation and macros carry no retrievable content and can be dropped. Never execute macros.

**The practical shape**

Each uploaded workbook produces a small bundle in Blob:

- One Parquet file per data table
- Extracted images as files
- One manifest JSON describing sheets, charts, pivots, comments, formulas, named ranges, and image captions
- The original .xlsx

And a small number of index documents: one per table, one per image caption, and chunks of the manifest text for comments and chart descriptions. The index stays small, and nothing is thrown away because the original and the manifest are always one pointer away.

**What you should decide, not engineer**

Covering every feature costs a lot of parser code and most of it will rarely be queried. Sample your actual uploads and count how many contain charts, images, or comments. Build the extractors for what appears in more than a few percent of files, and for the rest let the router fall back to "this workbook also contains a chart and two images, here is the original file".


======================================================================================================================================================


The idea is a two-step profile. Parquet makes step one cheap because it is columnar: computing a column's min, max, distinct count, or top values reads only that column, and row counts and min/max per column are already in the file footer. You then hand that compact profile to the LLM once and get a plain-language summary. Rows never go to the model or the index.

**Step 1: compute a statistical profile with DuckDB**

For each column you want type, null rate, distinct count, and a few representative values. Numeric columns get min, max, mean. Date columns get the range. Text columns get the most frequent values. Plus the row count and a handful of sample rows.

```python
import duckdb, json

def profile_sheet(parquet_path: str, sample_rows: int = 5) -> dict:
    con = duckdb.connect()
    rel = con.sql(f"SELECT * FROM read_parquet('{parquet_path}')")
    cols = rel.columns
    types = dict(zip(cols, [str(t) for t in rel.types]))
    row_count = con.sql(f"SELECT count(*) FROM read_parquet('{parquet_path}')").fetchone()[0]

    profile = {"row_count": row_count, "columns": []}
    for col in cols:
        q = f'"{col}"'
        base = f"read_parquet('{parquet_path}')"
        nulls, distinct = con.sql(
            f"SELECT count(*) - count({q}), approx_count_distinct({q}) FROM {base}"
        ).fetchone()
        entry = {"name": col, "type": types[col],
                 "null_pct": round(100 * nulls / max(row_count, 1), 1),
                 "distinct": distinct}
        if types[col] in ("BIGINT", "DOUBLE", "DECIMAL", "INTEGER", "HUGEINT"):
            entry["min"], entry["max"], entry["mean"] = con.sql(
                f"SELECT min({q}), max({q}), round(avg({q}), 2) FROM {base}"
            ).fetchone()
        elif types[col].startswith(("DATE", "TIMESTAMP")):
            entry["min"], entry["max"] = con.sql(
                f"SELECT min({q}), max({q}) FROM {base}"
            ).fetchone()
        else:
            entry["top_values"] = [r[0] for r in con.sql(
                f"SELECT {q} FROM {base} WHERE {q} IS NOT NULL "
                f"GROUP BY {q} ORDER BY count(*) DESC LIMIT 5"
            ).fetchall()]
        profile["columns"].append(entry)

    profile["sample_rows"] = con.sql(
        f"SELECT * FROM read_parquet('{parquet_path}') USING SAMPLE {sample_rows} ROWS"
    ).fetchall()
    return profile
```

For a 500k-row sheet this runs in a second or two and produces a few KB of JSON regardless of row count. `SUMMARIZE read_parquet(...)` in DuckDB gives you most of this in one call if you want less code.

**Step 2: let the LLM write the summary from the profile**

Send the profile, the sheet and file name, and any header text or comments you extracted, with a prompt along these lines: describe what this table is about, what each column means, the time period and entities it covers, and what questions it could answer. Ask for 3 to 5 sentences plus a one-line title. Cap the input by truncating top values and samples, so the call costs the same whether the sheet has 100 rows or 10 million.

A typical output: "Monthly sales transactions for the EMEA region from Jan 2023 to Sep 2024, 48,210 rows. Each row is one invoice line with customer, product SKU, quantity, unit price and net amount in EUR. Covers 312 customers and 1,140 products. Suitable for revenue by period, customer or product, and top-seller questions."

**Step 3: what goes into the index**

One document per sheet, containing:

- Title and LLM summary as the searchable text, with one embedding
- The column list with types as a filterable or plain text field
- Row count, date range, file name, sheet name, upload date as metadata
- Pointer to the Parquet file and the original xlsx

Keep the full profile JSON in Blob next to the Parquet, not in the index. The router loads it when it needs to write SQL, so the LLM sees exact column names and value examples at query time without them ever being indexed.

**Two things that make the summary better**

Infer semantic roles, not just types. A column with 48k distinct values and type VARCHAR is probably an ID. One with 12 distinct values is a category. One named "amount" with a mean in the thousands is money. A few rules on distinct ratio and name patterns let you tell the LLM "customer_id (identifier), region (category, 5 values), net_amount (currency)". The summaries get noticeably more accurate.

Carry forward the workbook context. The file name, sheet name, the cell above the header, and any title row you stripped during normalization often say what the sheet is better than the data does. Pass those into the summary prompt.

**Cost at scale**

Profiling is pure DuckDB work on the Function App, no API calls. The only LLM call is one per sheet of a few thousand tokens, so a workbook with ten sheets costs ten small calls instead of thousands of embedding calls over row chunks. That is where both the index growth and the ingestion time disappear.
