# RAG ingestion for large Excel files: Postgres + Parquet (Option B)

## The problem

Spreadsheets are currently chunked into thousands of tiny search documents. A 1.1M-row sheet becomes 1.1M index entries, each carrying an embedding, the text and metadata. That is what fills the Azure AI Search S3 HD index (single-index cap: 100 GB) and makes ingestion slow.

The fix is to stop treating a spreadsheet as a document and treat it as a database table.

## The division of labour

| Store            | Holds                                                               | Size for a 1.2M-row workbook |
|------------------|---------------------------------------------------------------------|------------------------------|
| Blob Storage     | original `.xlsx`, one Parquet per sheet, manifest JSON              | ~250 MB total                |
| Postgres         | one table per sheet, plus a catalog table describing every sheet    | ~150 MB                      |
| Azure AI Search  | one small document per sheet: title, summary, column list, pointer  | ~3 documents, a few KB       |

- The **search index** only answers "which sheet is this question about".
- **Postgres** answers the question itself with SQL.
- **Parquet** is the durable, cheap copy. Postgres becomes disposable: drop a table or change the schema design and reload from Parquet in seconds instead of re-parsing Excel.

## Worked example: ingesting `sales_2024.xlsx`

A user uploads a 180 MB workbook with three sheets:

- **Transactions**: 1.1M rows
- **Targets**: 2,400 rows
- **Notes**: 300 rows of free-text comments

Today that produces over a million index documents. The new path:

### Step 1: split the workbook into sheet jobs

The blob trigger reads only the sheet names and enqueues one message per sheet. This is what lets the Function App scale horizontally.

```python
import fastexcel

reader = fastexcel.read_excel(local_path)
for name in reader.sheet_names:
    queue.send({"upload_id": upload_id, "blob": blob_url, "sheet": name})
```

### Step 2: convert and load one sheet

A worker reads the sheet with calamine (Rust parser, roughly 10x faster than openpyxl), cleans column names, writes Parquet to Blob, and bulk-loads Postgres.

```python
import re
import polars as pl

def clean(name: str) -> str:
    return re.sub(r"\W+", "_", name.strip().lower()).strip("_")[:63] or "col"

df = pl.read_excel(
    local_path,
    sheet_name=sheet,
    engine="calamine",
    infer_schema_length=None,   # scan all rows; Excel columns mix types
    drop_empty_rows=True,
    drop_empty_cols=True,
)
df = df.rename({c: clean(c) for c in df.columns})

# 1. Durable copy in Blob
parquet_url = f"az://rag-data/{upload_id}/{clean(sheet)}.parquet"
df.write_parquet(
    parquet_url,
    compression="zstd",
    statistics=True,
    storage_options=blob_opts,
)

# 2. Queryable copy in Postgres, one schema per upload
table = f"wb_{upload_id}.{clean(sheet)}"
df.write_database(table, pg_uri, engine="adbc", if_table_exists="replace")
```

The ADBC engine streams the Arrow buffers straight into Postgres as a bulk ingest, so a million rows load in roughly 10 to 20 seconds. The psycopg equivalent is `cursor.copy("COPY ... FROM STDIN")` fed with `write_row`.

### Step 3: profile and summarise

Profile the DataFrame that is already in memory (no second read), call the LLM once for a plain-language summary, and write a catalog row.

```python
def profile_sheet(df: pl.DataFrame, sample_rows: int = 5) -> dict:
    profile = {
        "row_count": df.height,
        "columns": [],
        "sample_rows": df.sample(min(sample_rows, df.height)).to_dicts(),
    }
    for name, dtype in df.schema.items():
        col = df[name]
        entry = {
            "name": name,
            "type": str(dtype),
            "null_pct": round(100 * col.null_count() / max(df.height, 1), 1),
            "distinct": col.n_unique(),
        }
        if dtype.is_numeric() or dtype.is_temporal():
            entry["min"], entry["max"] = col.min(), col.max()
        else:
            entry["top_values"] = (
                col.drop_nulls().value_counts(sort=True).head(5)[name].to_list()
            )
        profile["columns"].append(entry)
    return profile
```

Catalog table:

```sql
CREATE TABLE rag_catalog (
  upload_id    text,
  file_name    text,
  sheet_name   text,
  pg_table     text,          -- 'wb_7f3a.transactions'
  parquet_url  text,
  row_count    bigint,
  columns      jsonb,         -- [{"name":"region","type":"text","role":"category","examples":[...]}]
  summary      text,          -- LLM-written, 3 to 5 sentences
  kind         text,          -- 'table' or 'text'
  loaded_at    timestamptz,
  PRIMARY KEY (upload_id, sheet_name)
);
```

### Step 4: index the summary

One document per sheet goes to Azure AI Search with the summary as the embedded text and the catalog key as metadata.

The **Notes** sheet is the exception: the profiler flags it as text-heavy (long cells, mostly string columns), so its rows are chunked in groups of 20 to 50 with the header repeated and indexed as ordinary text.

**Result for this workbook:** 3 index documents plus about 15 text chunks for Notes, instead of 1.1 million. Ingestion drops from tens of minutes to under a minute. Nothing was thrown away.

## Worked example: answering a question

User asks: *"Which regions missed their target in March 2024?"*

1. Vector search over the index returns the Transactions and Targets summaries. The router sees `kind = table` and takes the SQL path.
2. The service loads both catalog rows and gives the LLM the table names, column lists with roles and example values, and the question. It asks for one PostgreSQL `SELECT`.
3. The LLM returns:

```sql
SELECT t.region, SUM(x.net_amount) AS actual, t.target_amount
FROM wb_7f3a.transactions x
JOIN wb_7f3a.targets t
  ON t.region = x.region
 AND t.month  = date_trunc('month', x.invoice_date)
WHERE x.invoice_date >= '2024-03-01'
  AND x.invoice_date <  '2024-04-01'
GROUP BY t.region, t.target_amount
HAVING SUM(x.net_amount) < t.target_amount;
```

4. The service runs it under guardrails and gets back four rows.
5. The LLM phrases the answer and cites the file and sheets. On a SQL error, the error text goes back to the LLM for one retry.

### Guardrails for model-written SQL

```python
import psycopg

with psycopg.connect(pg_uri_readonly_role) as conn:   # role has SELECT only on wb_* schemas
    conn.read_only = True
    with conn.cursor() as cur:
        cur.execute("SET LOCAL statement_timeout = '15s'")
        cur.execute("SET LOCAL search_path = %s", (f"wb_{upload_id}",))
        if not sql.lstrip().lower().startswith("select"):
            raise ValueError("only SELECT allowed")
        cur.execute(f"SELECT * FROM ({sql.rstrip(';')}) q LIMIT 200")
        rows = cur.fetchall()
```

- Dedicated Postgres role with `SELECT` only
- Read-only transaction
- 15-second statement timeout
- Row cap of 200
- `search_path` pinned to the one upload's schema, so one tenant cannot see another's data

## Why this handles very large workbooks

- **Parsing cost is paid once per sheet**, in parallel across Function App instances, with the fastest available parser. No embedding calls for data rows at all.
- **Postgres is built for a million rows.** Aggregations over a 1M-row table take well under a second. Add a B-tree index on the one or two columns users filter on most (typically a date and a category).
- **Re-uploads are clean.** A new version gets a new `upload_id` and schema. When its load finishes, update the catalog pointer and drop the old schema.
- **Cold data can leave Postgres.** If a workbook has not been queried in 90 days, drop its schema and keep the Parquet. Reloading takes seconds.
- **Very wide or tall sheets** that exceed Function memory can be read in row batches (`fastexcel` supports `skip_rows` and `n_rows`), appending each batch to the same table and Parquet dataset.

## Function App settings

| Setting                          | Value                               |
|----------------------------------|-------------------------------------|
| Plan                             | Flex Consumption, 4,096 MB instance |
| `FUNCTIONS_WORKER_PROCESS_COUNT` | 2 to 4 (Python)                     |
| Fan-out                          | one queue message per sheet         |
| Dependencies for Excel path      | `polars`, `fastexcel`, `adbc-driver-postgresql` (or `psycopg[binary]`) |
| Build                            | remote build (keeps package under 1 GB) |

## Decisions to make before building

- **Schema per upload vs shared schema.** One schema per upload is simple and tenant-safe. For cross-workbook queries, use a shared schema with a `tenant_id` column instead.
- **Text sheet vs data sheet threshold.** Starting rule: average cell length above 40 characters, or more than half the columns being free text, means "text".
- **Column name mapping.** Keep the original Excel header in the catalog next to the cleaned name so the LLM can map the user's words to the right column.
- **Formulas.** calamine returns cached values and does not recalculate. Files saved by tools that never computed formulas need a LibreOffice headless pass first.

## Index-side changes (do once, in the new index)

- `stored: false` on vector fields (up to 50% storage saving, irreversible, index-creation only)
- Scalar or binary quantization on (cuts the in-memory vector quota about 4x)
- Content field non-retrievable; keep a Blob pointer instead
- Move off S3 HD to standard S3 or an L tier once the Excel pipeline is fixed, since S3 HD caps a single index at 100 GB

## References

- Polars `read_excel`: https://docs.pola.rs/api/python/stable/reference/api/polars.read_excel.html
- Polars `write_parquet`: https://docs.pola.rs/api/python/stable/reference/api/polars.DataFrame.write_parquet.html
- Polars `write_database`: https://docs.pola.rs/api/python/stable/reference/api/polars.DataFrame.write_database.html
- fastexcel: https://pypi.org/project/fastexcel
- psycopg 3 COPY: https://www.psycopg.org/psycopg3/docs/basic/copy.html
- psycopg 3 transactions: https://www.psycopg.org/psycopg3/docs/basic/transactions.html
- Azure AI Search service limits: https://learn.microsoft.com/azure/search/search-limits-quotas-capacity
- Azure AI Search vector compression: https://learn.microsoft.com/azure/search/vector-search-how-to-configure-compression-storage
- Azure AI Search push indexing: https://learn.microsoft.com/azure/search/tutorial-optimize-indexing-push-api
- Azure Functions Flex Consumption: https://learn.microsoft.com/azure/azure-functions/flex-consumption-plan
- Excel reader benchmark: https://hakibenita.com/fast-excel-python
- SQuARE paper on spreadsheet RAG: https://arxiv.org/html/2512.04292v1






```python

"""
Chat-with-Excel on streaming Parquet + a deterministic Arrow query builder.

Two halves:

1. Ingestion   excel_to_parquet()   Excel sheet -> Parquet (zstd, row groups, statistics)
2. Query time  describe_parquet()   footer-only metadata handed to the LLM
               QueryPlan            the strict JSON the LLM must return
               execute_plan()       plan -> pyarrow.dataset scanner (columns + filter pushed
                                    down, HTTP range requests, row-group skipping) ->
                                    pyarrow.compute aggregation in C++

No Python loop ever touches a data row. Nothing here loads a whole file.

Dependencies: pyarrow, fastexcel, pydantic (and adlfs for Azure Blob).
"""

from __future__ import annotations

import json
from datetime import date, datetime
from pathlib import Path
from typing import Any, Callable, Literal

import fastexcel
import pyarrow as pa
import pyarrow.compute as pc
import pyarrow.dataset as ds
import pyarrow.parquet as pq
from pyarrow import fs as pafs
from pydantic import BaseModel, Field, field_validator

# --------------------------------------------------------------------------- #
# Filesystems
# --------------------------------------------------------------------------- #


def local_fs() -> pafs.FileSystem:
    return pafs.LocalFileSystem()


def azure_fs(account_name: str, *, account_key: str | None = None, credential: Any = None) -> pafs.FileSystem:
    """
    Azure Blob through adlfs, wrapped so pyarrow.dataset treats it as a native FileSystem.
    adlfs serves pyarrow's seek/read calls as HTTP range requests, so a scanner that asks
    for two columns in three row groups downloads only those byte ranges.

    Pass `credential=DefaultAzureCredential()` for managed identity, or `account_key`.
    Paths are then "container/path/to/file.parquet".
    """
    from adlfs import AzureBlobFileSystem  # imported lazily so local runs need no Azure deps

    abfs = AzureBlobFileSystem(account_name=account_name, account_key=account_key, credential=credential)
    return pafs.PyFileSystem(pafs.FSSpecHandler(abfs))


def azure_fs_native(account_name: str, *, account_key: str | None = None) -> pafs.FileSystem:
    """
    PyArrow's own C++ Azure filesystem (pyarrow >= 16). No Python in the read path at all,
    so range requests and readahead are issued from C++. Account key or, with no key,
    the default Azure credential chain. Paths are "container/path/to/file.parquet".
    Use this when you want the fewest moving parts; use azure_fs() if you need adlfs features.
    """
    return pafs.AzureFileSystem(account_name=account_name, account_key=account_key)


# --------------------------------------------------------------------------- #
# 1. Ingestion: Excel -> Parquet
# --------------------------------------------------------------------------- #


def excel_to_parquet(
    xlsx_path: str,
    out_dir: str,
    filesystem: pafs.FileSystem,
    *,
    row_group_size: int = 100_000,
) -> list[str]:
    """
    Convert every non-empty sheet of a workbook to its own Parquet file.

    - fastexcel (Rust calamine) parses the sheet straight into an Arrow table, no pandas.
    - zstd compression; dictionary encoding is on by default for text columns.
    - Statistics are written per row group, which is what lets the scanner skip row groups.
    - row_group_size controls the skip granularity: smaller groups skip more precisely but
      add footer metadata. 100k rows is a sensible default for sheets up to a few million rows.
    """
    written: list[str] = []
    reader = fastexcel.read_excel(xlsx_path)
    for sheet_name in reader.sheet_names:
        arrow = reader.load_sheet_by_name(sheet_name).to_arrow()  # RecordBatch or Table by version
        table = arrow if isinstance(arrow, pa.Table) else pa.Table.from_batches([arrow])
        if table.num_rows == 0:
            continue
        table = table.rename_columns([_clean(c) for c in table.column_names])
        target = f"{out_dir.rstrip('/')}/{_clean(sheet_name)}.parquet"
        with filesystem.open_output_stream(target) as sink:
            pq.write_table(
                table,
                sink,
                compression="zstd",
                row_group_size=row_group_size,
                write_statistics=True,
            )
        written.append(target)
    return written


def _clean(name: str) -> str:
    out = "".join(ch.lower() if ch.isalnum() else "_" for ch in name.strip()).strip("_")
    while "__" in out:
        out = out.replace("__", "_")
    return out or "col"


# --------------------------------------------------------------------------- #
# 2a. Footer-only metadata: what the LLM is allowed to know and use
# --------------------------------------------------------------------------- #


def describe_parquet(path: str, filesystem: pafs.FileSystem) -> dict[str, Any]:
    """
    Read ONLY the Parquet footer (one small range request) and return the schema plus
    per-column min/max from row-group statistics. This is the dynamic column list that
    goes into the LLM prompt. No data pages are read.
    """
    pf = pq.ParquetFile(path, filesystem=filesystem)
    meta = pf.metadata
    schema = pf.schema_arrow

    columns: list[dict[str, Any]] = []
    for i, field in enumerate(schema):
        lo: Any = None
        hi: Any = None
        for rg in range(meta.num_row_groups):
            st = meta.row_group(rg).column(i).statistics
            if st is None or not st.has_min_max:
                continue
            lo = st.min if lo is None else min(lo, st.min)
            hi = st.max if hi is None else max(hi, st.max)
        columns.append(
            {
                "name": field.name,
                "type": _type_label(field.type),
                "min": _jsonable(lo),
                "max": _jsonable(hi),
            }
        )
    return {
        "file_path": path,
        "row_count": meta.num_rows,
        "row_groups": meta.num_row_groups,
        "columns": columns,
    }


def _type_label(t: pa.DataType) -> str:
    if pa.types.is_integer(t) or pa.types.is_floating(t) or pa.types.is_decimal(t):
        return "number"
    if pa.types.is_temporal(t):
        return "datetime"
    if pa.types.is_boolean(t):
        return "boolean"
    return "text"


def _jsonable(v: Any) -> Any:
    if isinstance(v, (datetime, date)):
        return v.isoformat()
    if isinstance(v, bytes):
        return v.decode("utf-8", errors="replace")
    return v


# --------------------------------------------------------------------------- #
# 2b. The deterministic plan schema the LLM must fill in
# --------------------------------------------------------------------------- #

Op = Literal["==", "!=", ">", ">=", "<", "<=", "in", "not_in", "between", "contains", "is_null", "not_null"]
AggFunc = Literal["sum", "mean", "min", "max", "count", "count_distinct"]


class Filter(BaseModel):
    column: str
    op: Op
    value: Any = None  # scalar, list for in/not_in, [lo, hi] for between, None for null checks


class Aggregation(BaseModel):
    group_by: list[str] = Field(default_factory=list)
    metric_column: str
    func: AggFunc


class QueryPlan(BaseModel):
    file_path: str
    select_columns: list[str] = Field(default_factory=list)
    filters: list[Filter] = Field(default_factory=list)
    aggregation: Aggregation | None = None
    limit: int | None = Field(default=None, ge=1, le=10_000)

    @field_validator("select_columns")
    @classmethod
    def _dedupe(cls, v: list[str]) -> list[str]:
        return list(dict.fromkeys(v))


# --------------------------------------------------------------------------- #
# 2c. Plan -> Arrow expressions -> scanner -> compute
# --------------------------------------------------------------------------- #


def build_filter(filters: list[Filter], schema: pa.Schema) -> pc.Expression | None:
    """Translate the JSON filters into one Arrow expression (AND-ed). Values are cast to the
    column's real type, so '2026-03-01' becomes a date32 scalar and '150' becomes int64."""
    expr: pc.Expression | None = None
    for f in filters:
        if f.column not in schema.names:
            raise ValueError(f"unknown column {f.column!r}")
        col_type = schema.field(f.column).type
        field = pc.field(f.column)

        if f.op == "is_null":
            part = field.is_null()
        elif f.op == "not_null":
            part = field.is_valid()
        elif f.op in ("in", "not_in"):
            values = pa.array([_coerce(v, col_type) for v in _as_list(f.value)], type=col_type)
            part = field.isin(values) if f.op == "in" else ~field.isin(values)
        elif f.op == "between":
            lo, hi = _as_list(f.value)
            part = (field >= _scalar(lo, col_type)) & (field <= _scalar(hi, col_type))
        elif f.op == "contains":
            part = pc.match_substring(field, str(f.value), ignore_case=True)
        else:
            s = _scalar(f.value, col_type)
            part = {
                "==": field == s,
                "!=": field != s,
                ">": field > s,
                ">=": field >= s,
                "<": field < s,
                "<=": field <= s,
            }[f.op]
        expr = part if expr is None else expr & part
    return expr


def execute_plan(plan: QueryPlan, filesystem: pafs.FileSystem) -> pa.Table:
    """
    The only place data is touched, and it never leaves C++:

    - scanner(columns=..., filter=...) pushes both down. Parquet statistics eliminate whole
      row groups; only the column chunks named are fetched (range requests on Blob).
    - group_by().aggregate() runs Arrow's hash aggregation kernels on the filtered batches.
    """
    dataset = ds.dataset(plan.file_path, filesystem=filesystem, format="parquet")
    schema = dataset.schema

    needed = list(plan.select_columns)
    if plan.aggregation:
        needed += plan.aggregation.group_by + [plan.aggregation.metric_column]
    needed = list(dict.fromkeys(needed)) or schema.names
    missing = [c for c in needed if c not in schema.names]
    if missing:
        raise ValueError(f"unknown columns {missing}")

    scanner = dataset.scanner(columns=needed, filter=build_filter(plan.filters, schema))

    if plan.aggregation is None:
        # Plain lookup: stream batches, stop as soon as the limit is satisfied.
        if plan.limit is None:
            return scanner.to_table()
        return scanner.head(plan.limit)

    agg = plan.aggregation
    table = scanner.to_table()  # already projected + filtered
    if agg.group_by:
        result = table.group_by(agg.group_by).aggregate([(agg.metric_column, agg.func)])
    else:
        # No keys: a single-row aggregate. Grouping by a constant keeps it in the same kernel.
        result = (
            table.append_column("_all", pa.array([0] * table.num_rows, pa.int8()))
            .group_by("_all")
            .aggregate([(agg.metric_column, agg.func)])
            .drop_columns(["_all"])
        )
    return result.slice(0, plan.limit) if plan.limit else result


# --------------------------------------------------------------------------- #
# 2d. Prompt + glue for the chatbot
# --------------------------------------------------------------------------- #

PLAN_INSTRUCTIONS = """You translate a user's question about a spreadsheet into a JSON query plan.
Return ONLY a JSON object with exactly these keys:
  file_path       string, copy from the metadata
  select_columns  list of column names to return (empty when aggregating)
  filters         list of {"column": str, "op": str, "value": any}
                  op is one of ==, !=, >, >=, <, <=, in, not_in, between, contains, is_null, not_null
                  value: scalar; list for in/not_in; [low, high] for between; omit for null checks
                  dates as ISO strings "YYYY-MM-DD"
  aggregation     null, or {"group_by": [str], "metric_column": str, "func": str}
                  func is one of sum, mean, min, max, count, count_distinct
  limit           null or an integer
Use only column names that appear in the metadata. Do not invent columns.
"""


def plan_prompt(question: str, metadata: dict[str, Any]) -> str:
    return f"{PLAN_INSTRUCTIONS}\nMETADATA:\n{json.dumps(metadata, indent=1)}\n\nQUESTION: {question}\n"


def answer(
    question: str,
    parquet_path: str,
    filesystem: pafs.FileSystem,
    llm_json: Callable[[str], dict[str, Any]],
) -> tuple[QueryPlan, pa.Table]:
    """
    llm_json(prompt) -> dict  is whatever model client you use, asked for JSON output.
    Everything after it is deterministic and validated.
    """
    metadata = describe_parquet(parquet_path, filesystem)
    raw = llm_json(plan_prompt(question, metadata))
    plan = QueryPlan.model_validate(raw)
    if plan.file_path != parquet_path:  # never let the model pick a different file
        plan.file_path = parquet_path
    return plan, execute_plan(plan, filesystem)


# --------------------------------------------------------------------------- #
# helpers
# --------------------------------------------------------------------------- #


def _as_list(v: Any) -> list[Any]:
    if isinstance(v, (list, tuple)):
        return list(v)
    raise ValueError(f"expected a list, got {v!r}")


def _coerce(v: Any, t: pa.DataType) -> Any:
    if v is None:
        return None
    if pa.types.is_date(t) and isinstance(v, str):
        return date.fromisoformat(v)
    if pa.types.is_timestamp(t) and isinstance(v, str):
        return datetime.fromisoformat(v)
    if pa.types.is_integer(t):
        return int(v)
    if pa.types.is_floating(t) or pa.types.is_decimal(t):
        return float(v)
    if pa.types.is_boolean(t) and isinstance(v, str):
        return v.lower() in ("true", "1", "yes")
    return v


def _scalar(v: Any, t: pa.DataType) -> pa.Scalar:
    return pa.scalar(_coerce(v, t), type=t)


# --------------------------------------------------------------------------- #
# demo: python excel_arrow_chat.py
# --------------------------------------------------------------------------- #

if __name__ == "__main__":
    import random
    import tempfile

    from openpyxl import Workbook

    work = Path(tempfile.mkdtemp())
    xlsx = work / "invoices_2026.xlsx"

    wb = Workbook()
    ws = wb.active
    ws.title = "Invoices"
    ws.append(["Invoice ID", "Invoice Date", "Region", "Customer", "Amount"])
    random.seed(1)
    regions = ["EMEA", "APAC", "NA", "LATAM"]
    for i in range(1, 50_001):
        ws.append(
            [
                f"INV-{i:06d}",
                date(2026, 1 + (i % 12), 1 + (i % 28)),
                random.choice(regions),
                f"Customer {i % 300}",
                round(random.uniform(10, 5000), 2),
            ]
        )
    wb.save(xlsx)

    fs = local_fs()
    files = excel_to_parquet(str(xlsx), str(work), fs, row_group_size=10_000)
    parquet = files[0]
    meta = describe_parquet(parquet, fs)
    print("metadata handed to the LLM:")
    print(json.dumps(meta, indent=1))

    # What a model would return for: "total amount per region for invoices over 1000 in March 2026"
    fake_llm_output = {
        "file_path": parquet,
        "select_columns": [],
        "filters": [
            {"column": "amount", "op": ">", "value": 1000},
            {"column": "invoice_date", "op": "between", "value": ["2026-03-01", "2026-03-31"]},
        ],
        "aggregation": {"group_by": ["region"], "metric_column": "amount", "func": "sum"},
        "limit": None,
    }
    plan, result = answer("total amount per region ...", parquet, fs, lambda _prompt: fake_llm_output)
    print("\nvalidated plan:", plan.model_dump_json())
    print("\nresult:")
    print(result.to_pylist())

    # A plain lookup with a limit
    lookup = QueryPlan(
        file_path=parquet,
        select_columns=["invoice_id", "customer", "amount"],
        filters=[{"column": "customer", "op": "contains", "value": "customer 42"}],
        limit=5,
    )
    print("\nlookup:")
    print(execute_plan(lookup, fs))
```

The module does two things: turns Excel into Parquet once, and answers questions about that Parquet without ever loading it.

At upload time

Read each sheet with fastexcel, a fast Rust parser, straight into an Arrow table.
Write it as a Parquet file: compressed, split into row groups of 100k rows, with min and max recorded for every column in every row group.

At question time

Look at the footer only. describe_parquet reads the tiny metadata block at the end of the file and gets the column names, types, and min and max values. This is a few KB even for a file with millions of rows.
Ask the LLM for a plan, not an answer. The prompt contains the question plus that column list. The model returns a small JSON: which file, which columns, which filters, which aggregation, which limit. It never sees data and never writes code.
Validate the plan. Pydantic checks the JSON against a fixed set of operators and functions, and the code checks every column name against the real schema. Bad plans fail here, before any I/O.
Turn the plan into Arrow expressions. Each filter becomes a pyarrow.compute expression with the value cast to the column's real type.
Scan with pushdown. The columns and the filter expression are handed to a pyarrow.dataset scanner. It uses the row-group statistics to skip row groups that cannot match, and fetches only the column chunks it needs. On Azure Blob those fetches are HTTP range requests, so a question about March reads the March row groups and two columns, not the file.
Aggregate in C++. The filtered batches go to Arrow's group-by kernels for sum, mean, count, and so on. Python only sees the final small result table.
Return the result to the chatbot, which phrases it for the user.

Why it is safe and fast

The model fills in a form. It cannot produce arbitrary SQL or code.
Everything heavy, parsing, filtering, aggregating, runs in Rust or C++.
Memory is bounded by the matching rows, not the file size.
No database to run, back up, or secure. Blob plus the Function App is the whole stack.
