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
