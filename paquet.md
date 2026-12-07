Here is the full picture for this option, built around one example workbook so each step is concrete.

The division of labour

Each store does one job:

Store	Holds	Size for a 1.2M-row workbook
Blob Storage	original .xlsx, one Parquet per sheet, manifest JSON	~250 MB total
Postgres	one table per sheet, plus a catalog table describing every loaded sheet	~150 MB
Azure AI Search	one small document per sheet: title, summary, column list, pointer	~3 documents, a few KB

The search index stops being the place where spreadsheet data lives. It only answers "which sheet is this question about". 
Postgres answers the question itself. Parquet is the durable, cheap copy you can reload from at any time, so Postgres becomes 
disposable: if you drop a table or change the schema design, you reload from Parquet in seconds instead of re-parsing Excel.

Worked example: ingesting sales_2024.xlsx

Say a user uploads a 180 MB workbook with three sheets: Transactions (1.1M rows), Targets (2,400 rows), and Notes (300 rows of free-text comments). 
Today that produces over a million index documents. Here is the new path.

Step 1, split the workbook into sheet jobs. The blob trigger reads only the sheet names and enqueues one message per sheet. That is what lets 
the Function App scale horizontally.

import fastexcel
reader = fastexcel.read_excel(local_path)
for name in reader.sheet_names:
    queue.send({"upload_id": upload_id, "blob": blob_url, "sheet": name})

Step 2, convert and load one sheet. A worker reads the sheet with calamine, cleans column names, writes Parquet to Blob, and bulk-loads Postgres. 
For Transactions this is a few seconds to read and a few more to load.

import re, polars as pl

def clean(name: str) -> str:
    return re.sub(r"\W+", "_", name.strip().lower()).strip("_")[:63] or "col"

df = pl.read_excel(local_path, sheet_name=sheet, engine="calamine",
                   infer_schema_length=None, drop_empty_rows=True, drop_empty_cols=True)
df = df.rename({c: clean(c) for c in df.columns})

parquet_url = f"az://rag-data/{upload_id}/{clean(sheet)}.parquet"
df.write_parquet(parquet_url, compression="zstd", statistics=True,
                 storage_options=blob_opts)

table = f"wb_{upload_id}.{clean(sheet)}"              # one schema per upload
df.write_database(table, pg_uri, engine="adbc", if_table_exists="replace")

The ADBC engine streams the Arrow buffers straight into Postgres with a bulk ingest, so a million rows load in the order of ten to twenty seconds. 
If you prefer psycopg, the equivalent is cursor.copy("COPY ... FROM STDIN") fed with write_row, which is the same mechanism with more code.

Step 3, profile and summarise. Run the Polars profile from the previous reply on the same DataFrame, call the LLM once for a plain-language summary, 
and write a catalog row.

CREATE TABLE rag_catalog (
  upload_id    text,
  file_name    text,
  sheet_name   text,
  pg_table     text,          -- 'wb_7f3a.transactions'
  parquet_url  text,
  row_count    bigint,
  columns      jsonb,         -- [{"name":"region","type":"text","role":"category","examples":[...]}]
  summary      text,
  kind         text,          -- 'table' or 'text'
  loaded_at    timestamptz,
  PRIMARY KEY (upload_id, sheet_name)
);

Step 4, index the summary. One document per sheet goes to Azure AI Search with the summary as the embedded text and the catalog key as metadata. 
The Notes sheet, which the profiler flags as text-heavy, is the one exception: its rows are chunked in groups and indexed as ordinary text, because people 
ask about notes the way they ask about documents.

Result for this workbook: 3 index documents plus about 15 text chunks for Notes, instead of 1.1 million. Ingestion time drops from tens of minutes to under a minute, 
and nothing about the workbook was thrown away.

Worked example: answering a question

User asks: "Which regions missed their target in March 2024?"

Vector search over the index returns the Transactions and Targets summaries as top hits. The router sees kind = table and takes the SQL path.
The service loads both catalog rows and gives the LLM the table names, column lists with roles and example values, and the question. It asks for one PostgreSQL SELECT.
The LLM returns something like:
SELECT t.region, SUM(x.net_amount) AS actual, t.target_amount
FROM wb_7f3a.transactions x
JOIN wb_7f3a.targets t ON t.region = x.region AND t.month = date_trunc('month', x.invoice_date)
WHERE x.invoice_date >= '2024-03-01' AND x.invoice_date < '2024-04-01'
GROUP BY t.region, t.target_amount
HAVING SUM(x.net_amount) < t.target_amount;
The service runs it under guardrails and gets back four rows.
The LLM phrases the answer and cites the file and sheets. If the query errors, the error text goes back to the LLM for one retry, which fixes most column-name mistakes.

The guardrails are what make running model-written SQL acceptable:

import psycopg

with psycopg.connect(pg_uri_readonly_role) as conn:   # role has SELECT only, on wb_* schemas
    conn.read_only = True
    with conn.cursor() as cur:
        cur.execute("SET LOCAL statement_timeout = '15s'")
        cur.execute("SET LOCAL search_path = %s", (f"wb_{upload_id}",))
        if not sql.lstrip().lower().startswith("select"):
            raise ValueError("only SELECT allowed")
        cur.execute(f"SELECT * FROM ({sql.rstrip(';')}) q LIMIT 200")
        rows = cur.fetchall()

A dedicated Postgres role with SELECT only, a read-only transaction, a 15-second timeout, a row cap, and a search path pinned to the one upload's schema. 
Even a bad query cannot write, cannot run forever, cannot return a million rows, and cannot see another tenant's upload.

Why this handles very large workbooks

Parsing cost is paid once per sheet, in parallel across Function App instances, with the fastest available parser. No embedding calls for data rows at all.
Postgres is built for a million rows. Aggregations over a 1M-row table take well under a second. Add a B-tree index on the one or two columns users filter on most, 
typically a date and a category, and it stays fast as uploads accumulate.
Re-uploads are clean. A new version gets a new upload id and schema. When its load finishes, you update the catalog pointer and drop the old schema. No orphaned rows, 
no duplicate index entries.
Cold data can leave Postgres. If a workbook has not been queried in 90 days, drop its schema and keep the Parquet. Reloading from Parquet when someone asks is a few seconds, 
so Postgres only holds what is active.
Very wide or very tall sheets that exceed Function memory can be read in row batches, since fastexcel supports skip_rows and n_rows on sheet loads, appending each batch to the 
same Postgres table and the same Parquet dataset.

What to decide before building

One Postgres schema per upload is simple and tenant-safe. If you need cross-workbook queries, add a tenant_id column and a shared schema instead.
Decide the threshold for "text sheet versus data sheet". A starting rule is average cell length above 40 characters or more than half the columns being free text.
Column names from Excel are messy. The cleaner above handles most cases, but keep the original header in the catalog so the LLM can map the user's words to the cleaned name.

If this is going to your team for sign-off, I can turn it into a shareable design page with the diagrams and the schema.

