# Database benchmarking framework

A benchmarking framework for branchable database backends (Dolt, Neon, Xata,
SeekDB, MatrixOne, Bauplan, Chronos DB, plain Postgres copies, ...). Every
backend is driven through one git-like API (`dblib/db_api.py`): `branch`,
`commit`, `diff`, `log`, `merge`, `rebase`, `revert`, `reset`, `delete`, plus
`exec()` to run a workload script on one or more branches. Each operation is
timed and storage-measured. An operation that errors is recorded and the
workload goes on; one the backend cannot perform ends the run as unsupported,
naming the verb. Includes macrobenchmark and microbenchmark workloads.

## Quick start

```bash
# 1. Setup environment (installs Python 3.13 and all dependencies into .venv)
#    Requires uv (https://docs.astral.sh/uv/) and protoc (brew install protobuf)
uv sync

# 2. Run a macrobenchmark scenario (schema and data are generated)
# Mini config, always start with this
./scripts/run_macrobench.sh --mini --outdir run_stats rl_env dolt

# Full config at W=5 with a 2h timeout
./scripts/run_macrobench.sh --outdir run_stats --max-runtime-sec 7200 data_agent dolt 5

# 3. Run a microbenchmark (latency)
./scripts/run_single_thread_bench.sh dolt db_setup/tpcc_schema.sql 16

# 4. Run a microbenchmark (throughput)
./scripts/run_throughput_bench.sh dolt db_setup/ch-w1.sql --sweep-proportional

# 5. Run the unit tests (fake backend, no server needed)
uv run python -m pytest tests/
```

All commands are run from the repository root.

## Prerequisites

1. **[uv](https://docs.astral.sh/uv/)**: manages Python (3.13, pinned in
   `.python-version`) and the dependencies (locked in `uv.lock`)
2. **protoc** (`brew install protobuf`): the install step compiles the
   `.proto` files into the untracked `*_pb2.py` modules
3. **PostgreSQL-compatible backend**:
   - **Dolt**: Follow setup at https://github.com/dolthub/doltgresql
   - **Neon**: Configure via Neon console
4. **psql** client for database setup

Install with `uv sync` (add `--group dev` for pytest, then run
`uv run pytest tests/`). The project is installed in editable mode, and
`uv sync` / `uv run` recompile the protos whenever a `.proto` file changes.
Run Python through `uv run` (e.g. `uv run python scripts/...`), or activate
the environment with `source .venv/bin/activate`. The `scripts/run_*.sh` scripts
already use `uv run`. To add a dependency, use `uv add <package>` and commit
the updated `uv.lock`.

## Repository layout

```
dblib/              # The git-like DB API, backend implementations, result collection
microbench/         # Microbenchmark runner and operations
macrobench/         # Macrobenchmark scenarios, schema generators and runner
util/               # Shared helpers (SQL loading, DB utilities)
db_setup/           # SQL dumps/schemas and database setup scripts
scripts/            # Benchmark entry points (run_*.sh)
scripts/plotting/   # Plotting and analysis scripts
tests/              # API tests against an in-memory fake backend
```

## Docs

- [docs/api.md](docs/api.md): the verbs, `exec()`, result rows, and which backend supports what
- [docs/macrobench.md](docs/macrobench.md): the six scenarios (S1-S6), configuration, running, storage, output
- [docs/microbench.md](docs/microbench.md): latency and throughput benchmarks, plotting, output files
- [docs/backends.md](docs/backends.md): setup and behaviour of each backend

## Macrobenchmarks

Six agent-workflow scenarios (BranchBench S1-S6): `rl_env`, `context_mgmt`,
`multi_agent`, `dev_agent`, `ops_agent`, `data_agent`. Each run records every
branch op and statement, which verbs the backend could not perform, and
whether the sentinel-based invariance checks held.

```bash
./scripts/run_macrobench.sh [--mini] [--outdir DIR] [--max-runtime-sec N] [--op-stall-sec N] \
    [--measure-storage] [--storage-sample-interval SEC] [--branch-intensity X] [--data-intensity Y] \
    <scenario> <backend> [scale_factor]
```

`macrobench/configs/<key>.textproto` holds the paper-scale parameters and
`<key>_mini.textproto` a smoke-test size. Details: [docs/macrobench.md](docs/macrobench.md).

## Backends

`dolt`, `dolt_mysql`, `seekdb`, `matrixone`, `bauplan`, `neon`, `xata`,
`file_copy`, `chronos`, `chronosdb`, and `terminusdb` (microbench only).
`chronos` (MIT's mitdbg/chronos) and `chronosdb` (Chronos DB) are different
systems. Setup for each: [docs/backends.md](docs/backends.md). Support
matrix: [docs/api.md](docs/api.md).

## Headline results

Chronos DB six-scenario run: one run of each full configuration at W=5 with
the 2 h cap, one job at a time on a GCP c2d-standard-16, against `file_copy`
(Postgres 18.6, XFS with reflinks) and `dolt` (Doltgres 1.4.0) on the same VM.
Seconds of workflow, then invariants passed:

| Scenario | chronosdb | file_copy | dolt |
|----------|-----------|-----------|------|
| S1 rl_env | 1,130 s, 560/560 | 2,529 s, 560/560 | 2 h cap (12 of 16 tasks), 420/420 |
| S2 context_mgmt | 2.2 s, 3/3 | 53 s, 3/3 | 13 s, 3/3 |
| S3 multi_agent | 3.9 s, 8/8 | 149 s, 8/8 | 19 s, 8/8 |
| S4 dev_agent | 663 s, 122/122 | 4,987 s, 123/123 | 563 s, 121/121 |
| S5 ops_agent | 515 s, 10/10 | 1,817 s, 10/10 | 634 s, 10/10 |
| S6 data_agent | 2,275 s, 128/128 | 2,817 s, 128/128 | 1,493 s, 64/128 |

Rerun of the chronosdb column with the 0.4.2 statements, same VM:
S1 994 s, S2 2.0 s, S3 4.7 s, S4 580 s (124/124), S5 505 s (recovery
10.4 s), S6 2,221 s, every invariant passed.

Notes, weak spots and the TerminusDB microbenchmark:
[docs/backends.md](docs/backends.md) ("What the six-scenario run showed",
"What the microbenchmark measured").

## Environment variables

Create a `.env` file for backend-specific configuration:

```bash
# Neon API key for programmatic access
NEON_API_KEY_ORG=your_key_here

# PostgreSQL server of the file_copy backend (PostgreSQL 18, file_copy_method = clone)
PGSQL_USER=postgres
PGSQL_PASSWORD=password
PGSQL_HOST=127.0.0.1
PGSQL_PORT=5434
PGSQL_DATA_DIR=/mnt/pgbench   # volume dedicated to the server; storage = its usage minus WAL
# The chronos backend uses the same server (PGSQL_*), one database per run.

# Chronos DB server of the chronosdb backend (a different system from chronos)
CHRONOSDB_HOST=127.0.0.1
CHRONOSDB_PORT=5433

# TerminusDB server of the terminusdb backend (see its section for the rest)
TERMINUSDB_URL=http://127.0.0.1:6363
TERMINUSDB_USER=admin
TERMINUSDB_PASSWORD=root

# Database connection strings (if needed)
DOLT_CONNECTION_STRING=postgresql://user:pass@localhost:5432/dbname
NEON_CONNECTION_STRING=postgresql://user:pass@host.neon.tech/dbname

# Bauplan (see "Bauplan backend"); the key can instead come from ~/.bauplan/config.yaml
BAUPLAN_API_KEY=...
BAUPLAN_S3_URI=s3://<bucket>/<prefix>
AWS_ACCESS_KEY_ID=...
AWS_SECRET_ACCESS_KEY=...
AWS_REGION=us-east-2
```

## Additional resources

- **Scenario configurations**: See `macrobench/configs/` and `macrobench/task.proto`
- **Microbenchmark configs**: See `microbench/configs/` for example configurations
- **Database schemas**: See `db_setup/` for SQL dump files
