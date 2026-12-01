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
