# Databricks Analytics & Engineering with R & Python Skill

> **Usage:** Load this file into Claude Code (via CLAUDE.md pointer) or paste into an LLM session when connecting R, Quarto, or Python workflows to Databricks SQL warehouses and Unity Catalog — covering safe client/workspace boundaries, serverless SQL execution, `dbplyr` pushdown, `COPY INTO` layered loading, table cards, and pre-join validation.

Comprehensive reference for reproducible, governed analytics on **Databricks** (Unity Catalog + Serverless SQL Warehouses + Databricks Connect) from R (`DBI`, `odbc`, `dbplyr`, `httr2`, `sparklyr`/`pysparklyr`), Quarto, and Python (`databricks-sdk`).

---

## 1) Division of Work & Data-Residency Boundary

Keep **ingestion/warehouse-API tooling** strictly separate from **in-workspace compute**:

| Layer | Where It Lives | Responsibility |
|---|---|---|
| **Client side** (`databricks/` in project repo) | Approved analysis server (outside Databricks) | Pre-flight access probes, CSV export prep, Unity Catalog volume uploads, `COPY INTO` loading, scripted warehouse SQL |
| **Workspace side** (separate repo cloned as Databricks Git folder) | Inside Databricks workspace compute | Notebooks and Spark jobs running directly against Unity Catalog tables |

- **Placement rule:** If a file loads data or calls the warehouse API, put it in the client repo. If it computes on tables inside the workspace, put it in the workspace repo.
- **Execution boundary:** Anything that pulls rows across the network (`DBI::dbGetQuery()`, `dplyr::collect()`, `toPandas()`) runs **only** on an approved server — never on a personal laptop. Use laptops strictly as a Remote-SSH window; remember that returned rows live in the client machine's memory and logs.

---

## 2) Authentication & Connecting (R and Python)

### Named Profiles & Token Hygiene
- Store one named profile per workspace in `~/.databrickscfg` on the approved server (using `auth_type = azure-cli`, managed OAuth/Entra ID, or a per-workspace token).
- **Workspaces are isolated:** A token created in Workspace A will not authenticate against Workspace B.
- **Separate token audiences:** An Entra / Azure AD token acquired for Azure SQL has the wrong audience for Databricks. Passing a database login check proves nothing about Databricks access — always probe Databricks independently.
- **Reproducible client toolchain:** Pin the CLI/SDK environment via Nix (`flake.nix`) and Python packages via `uv` + `pyproject.toml` so `nix develop` delivers the exact same client on every host.

### Connecting from R (Three Idiomatic Patterns)

#### Pattern A: `DBI` + `odbc::databricks()` + `dbplyr` (Aggregate in Warehouse)
Push all filtering, joining, and summarizing to the SQL warehouse and `collect()` only the final small aggregate table:

```r
library(DBI)
library(odbc)
library(dplyr)
library(dbplyr)

con <- DBI::dbConnect(
  odbc::databricks(),
  httpPath = Sys.getenv("DATABRICKS_HTTP_PATH"),
  workspace = Sys.getenv("DATABRICKS_HOST")
)
on.exit(DBI::dbDisconnect(con), add = TRUE)

monthly_rates <- tbl(con, I("catalog.schema.cur_events")) |>
  filter(event_date >= as.Date("2026-01-01")) |>
  summarise(
    n_events = n(),
    n_completed = sum(if_else(status == "complete", 1L, 0L), na.rm = TRUE),
    .by = c(event_month, site_group)
  ) |>
  mutate(completion_rate = n_completed / n_events) |>
  collect()
```

#### Pattern B: Pure-R Statement Execution API (`httr2`, Zero ODBC Drivers)
For serverless SQL warehouses without ODBC driver setup, call `/api/2.0/sql/statements` directly — no cluster to start or keep alive:

```r
library(httr2)
library(jsonlite)
library(tibble)
library(rlang)

databricks_sql_exec <- function(
  sql,
  host = Sys.getenv("DATABRICKS_HOST"),
  token = Sys.getenv("DATABRICKS_TOKEN"),
  warehouse_id = Sys.getenv("DATABRICKS_WAREHOUSE_ID"),
  wait_timeout = "50s",
  poll_limit_sec = 300
) {
  base_url <- paste0("https://", sub("^https?://", "", host))

  req <- httr2::request(paste0(base_url, "/api/2.0/sql/statements")) |>
    httr2::req_auth_bearer_token(token) |>
    httr2::req_body_json(list(
      warehouse_id = warehouse_id,
      statement = sql,
      wait_timeout = wait_timeout,
      disposition = "INLINE",
      format = "JSON_ARRAY"
    ))

  res <- httr2::req_perform(req) |> httr2::resp_body_json(simplifyVector = TRUE)
  stmt_id <- res$statement_id
  state <- res$status$state
  started <- proc.time()[["elapsed"]]

  while (state %in% c("PENDING", "RUNNING")) {
    if ((proc.time()[["elapsed"]] - started) > poll_limit_sec) {
      rlang::abort(paste("Databricks statement timed out:", stmt_id))
    }
    Sys.sleep(2)
    res <- httr2::request(paste0(base_url, "/api/2.0/sql/statements/", stmt_id)) |>
      httr2::req_auth_bearer_token(token) |>
      httr2::req_perform() |>
      httr2::resp_body_json(simplifyVector = TRUE)
    state <- res$status$state
  }

  if (!identical(state, "SUCCEEDED")) {
    rlang::abort(paste0("Databricks SQL failed (", state, "): ", res$status$error$message))
  }

  cols <- res$manifest$schema$columns$name
  rows <- res$result$data_array
  if (is.null(rows) || length(rows) == 0L) return(tibble::tibble())
  as_tibble(as.data.frame(rows, stringsAsFactors = FALSE), .name_repair = "minimal") |>
    rlang::set_names(cols)
}
```

#### Pattern C: Interactive Spark from Positron / VS Code (`pysparklyr` / Databricks Connect)
- **Strict version rule:** `databricks-connect` must be **no newer than** the workspace's serverless environment version — pick the newest release `<=` the serverless runtime version, and pin the matching Python version in `pyproject.toml`.
- For Python scripts or Quarto Python chunks, share one repo helper (e.g., `query_warehouse.py`) wrapping `WorkspaceClient(profile=...).statement_execution.execute_statement(warehouse_id=..., statement=sql, wait_timeout="50s")` + poll loop until `SUCCEEDED`, rather than duplicating API calls in notebooks.

---

## 3) Ordered Pre-Flight Access Checks

Before loading or running analytics, run a fail-fast probe script in this exact order (stop at the first failure):

1. Named profile exists in `~/.databrickscfg`.
2. Client/SDK loads cleanly.
3. Profile authenticates (`current_user` / identity check).
4. Target SQL warehouse exists and report its state.
5. `SELECT 1` succeeds (allow ~2 minutes for serverless warehouse cold start).
6. Target schema can be listed (table names only — no row reads).
7. Optional write check: create scratch table `zzcheck_<timestamp>`, insert a test row, read it back, and **always `DROP TABLE IF EXISTS` in a `finally`/`on.exit` block**. Support a `--read-only` flag to skip step 7.

- **Log hygiene:** A `--probe` run emits only metadata (grants + PASS/FAIL) and is safe to commit. Any other query writes rows into logs — warn before committing and keep row-level logs out of git.
- **What probes cannot prove:** (a) whether a scheduled job's service principal + secret scope works, (b) whether pipeline entitlements/compute/grants align, or (c) whether a managed external connector works. Only a small real end-to-end test proves those.

---

## 4) Layered Data Loading (`raw_*` → `cur_*`) & `COPY INTO`

### Raw vs. Curated Layers
- **Raw layer (`raw_*`):** Land **every column as `STRING`** matching the exact extracted text. Never guess types during ingest; placeholder values (e.g., sentinel dates like `1111-01-01`) should be preserved in raw and parsed once in curated.
- **Curated layer (`cur_*`):** Cast types, normalize dates/nulls, and apply domain rules in `build_cur_*.sql`. Pair every table with a verification query (`verify_raw_*.sql` and `verify_cur_*.sql`).

### Idempotent Loading via Unity Catalog Volume + `COPY INTO`
1. Stream source SQL extract to a gzipped CSV.
2. Upload the `.csv.gz` to a Unity Catalog volume.
3. Create the `raw_*` table if absent, load with **`COPY INTO`**, stamp `load_ts` and `source_file`, and apply the table comment.
- **Why `COPY INTO`:** Databricks tracks which files have already been loaded, so re-running the exact same command is idempotent.
- **Avoid `INSERT ... VALUES` except for tiny dimensions:** Batched `INSERT` has row caps and no load ledger, so re-runs silently duplicate rows.

### Manifest-Driven Monthly Loads & Freshness Guards
Drive loads from a declarative manifest (`load-manifest.toml` listing target months, extract query, date window, `month_expr`, `active`, `waiting_on`) — edit the manifest, not the loader code:
- **Check the target table, not file names:** Query the table for which months already exist and load only missing months (filenames can change across refreshes).
- **Support reconciliation & refresh:**
  - `--check YYYY-MM`: compare fresh source row counts against the target table.
  - `--refresh YYYY-MM`: delete that month and reload it so early partial months do not stay incomplete forever.
- **Stale-extract guard:** Reuse a cached local extract **only** when its mtime is strictly newer than the SQL query file that generated it.
- **Unmistakable dry runs:** `--dry-run` prints statements without executing them; never silently pass `--dry-run` inside wrapper scripts, and print a prominent `DRY RUN` banner in the run summary so a dry run is never mistaken for a real load.

### Preparing External CSV Exports Before Loading
For dashboard/vendor CSV exports, run a deterministic pre-load step per export (`databricks/ingest/<name>/`):
1. **Structural check:** Verify every row has the exact header field count; report malformed rows by **line number only**, never printing row content.
2. **Drop sensitive identifiers:** Remove columns listed in `exclude_columns.txt` before upload.
3. **Deterministic Delta-safe header normalization:** Delta rejects spaces and most punctuation. Convert to lowercase, collapse non-alphanumeric runs to `_`, append a short hash to overly long names, disambiguate collisions (`_2`, `_3`), and save the map to `column_mapping.csv`.
4. **Schema contract check:** Compare kept columns against `expected_columns.txt` so upstream export drift fails fast instead of silently shifting columns.
5. **Sidecar manifest:** Write a JSON sidecar recording kept columns, row count, and file checksums.

---

## 5) Table Documentation ("Table Cards")

Keep one plain-text card per table (e.g. `databricks/comments/<table>.txt`) and write it into Unity Catalog via `COMMENT ON TABLE`:

- **Required fields:** grain (what one row represents), source & export date (written in words), row and column counts, dropped identifier columns, primary join key, known grain anomalies (blank keys, duplicate keys, keys spanning multiple dates), date timezone, and which columns contain free text.
- **Strict rules:**
  - Never put actual data values or example rows in a table card.
  - **No semicolons (`;`)** in table cards or embedded SQL comments — loaders and multi-statement SQL runners split on semicolons.

---

## 6) Aggregate-in-Workspace Analysis & Pre-Join Checks

- **Push compute to Databricks:** Aggregate inside SQL or Spark and pull back only counts, rates, or compact summary tables.
- **Standard diagnostic SQL suite (`databricks/sql/`):**
  - `what_is_in_the_schema.sql` / `table_schemas.sql` — inspect catalog/schema tables and column types.
  - `coverage.sql` — compute `MIN(date)` and `MAX(date)` per month per table before trusting any month as complete.
  - `check_*.sql` — verify cardinality (rows per key, duplicate rates, site coverage) **before** writing joins or models.
- **Join discipline:** Before joining two tables on a shared identifier, write down explicit rules for blank, duplicate, and conflicting keys, and verify rows-per-key on both sides (in R `dplyr::left_join(..., relationship = "many-to-one")` enforces the cardinality assumption at runtime!).
- **Quarto reports:** Import the shared query helper, aggregate inside Databricks, emit only counts/summaries in rendered output, and keep row-level query logs out of git.

---

## 7) Ten-Point Checklist

1. Separate loading/API code from in-workspace compute (by repo and by machine); never pull rows to a laptop.
2. Use one named `~/.databrickscfg` profile per workspace and verify Databricks auth independently of other cloud DBs.
3. Use Statement Execution API on a serverless SQL warehouse for scripted SQL, and Databricks Connect (`<=` serverless runtime version) for interactive Spark.
4. Land `raw_*` columns as `STRING`; cast and validate in `cur_*` with paired `build_*` and `verify_*` SQL scripts.
5. Load via UC volumes + `COPY INTO` driven by a manifest; detect missing months from the table, not filenames.
6. Reuse cached extracts only if newer than their SQL source; label dry runs unmistakably in summaries.
7. Validate CSV exports against a column contract (`exclude_columns.txt`, `expected_columns.txt`, `column_mapping.csv`) before loading.
8. Document every table with a data-free, semicolon-free table card capturing grain and known key quirks.
9. Run monthly `coverage.sql` and rows-per-key checks before every join (`relationship = ...` in R).
10. Aggregate in Databricks, return the smallest result, and commit only metadata-only logs.
