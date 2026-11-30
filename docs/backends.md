# Backends

Setup and behaviour of each backend. Environment variables are in the [README](../README.md#environment-variables).

## Dolt (MySQL) backend — `dolt_mysql`

Runs against Dolt's MySQL-compatible server (port 3306). Start it with:

`dolt sql-server --host 127.0.0.1 --port 3306 --data-dir ~/dolt/databases`

and set a commit identity (`dolt config --global --add user.name` / `user.email`).

The loader reads Postgres `pg_dump` files (e.g. `ch-w1.sql`) directly and
converts them to MySQL, so no separate MySQL schema is needed.

Supports single-threaded, multi-threaded, and async (`concurrent_requests > 1`)
microbenchmark runs via `runner2.py`. In async mode each thread opens a pool
of `concurrent_requests` connections; `exec_async()` checks out the target
branch on a pooled connection the first time it is used there.

## SeekDB backend — `seekdb`

Runs against SeekDB (OceanBase's MySQL-compatible server, port 2881). Install
and start it with `brew tap oceanbase/seekdb && brew install seekdb &&
seekdb-start`, or run a source build's `bin/seekdb` from its base directory.

Connection settings come from `SEEKDB_HOST` (default `127.0.0.1`),
`SEEKDB_PORT` (`2881`), `SEEKDB_USER` (`root`) and `SEEKDB_PASSWORD` (empty).
Storage is measured on the server's data directory, `SEEKDB_DATA_DIR`
(default: `~/seekdb/store` if it exists, else the brew install's
`/opt/homebrew/var/seekdb/data`); it covers the whole server, since SeekDB
has no per-database directory. It uses the same `pg_dump` loader as
`dolt_mysql`. Every connection raises `ob_query_timeout` to one hour: the
default 10 s is too short for seeding and for the joins behind merge/rebase.

SeekDB branches by forking whole databases (copy-on-write, milliseconds), so
each branch is its own database: `main` is `<db_name>`, and branch `X` is
`<db_name>__X`. `branch()` runs `FORK DATABASE`, connecting runs `USE`, and
`delete()` runs `DROP DATABASE` (forked databases can take several seconds to
drop). A multi-branch script addresses another branch as
`` `<db>__<branch>`.`<table>` ``.

SeekDB has no commits, so the history verbs are built from two primitives it
does have: `current_scn()` with flashback reads (`<table> AS OF SNAPSHOT
<scn>`), and database forks.

- `commit()` records the current SCN in the branch database's `_bb_commits`
  table (its id is the SCN in hex) together with the table and column list at
  that point. Forks copy that table, so a branch inherits its parent's log;
  `log()` reads it.
- `diff()`, `reset()`, `revert()` and `branch(name, "b@commit")` read the
  commit's snapshot with flashback queries and apply the differences with
  anti-joins (`DELETE ... NOT IN`, `REPLACE INTO ... SELECT`). A fork's
  tables have no history from before the fork, so each log row names the
  database whose flashback holds its snapshot; a snapshot older than the
  server's `undo_retention` (default 30 min; raise it with
  `ALTER SYSTEM SET undo_retention = 86400`) can no longer be read. Flashback
  cannot roll back DDL, so a restore drops the tables and columns the commit's
  recorded schema does not list (indexes stay). An index built after row
  updates makes that table's earlier snapshots unreadable for good (error
  1412): a restore then keeps the table's current rows, a merge or rebase
  uses the fallback fork point or, failing that, a two-way merge for it,
  and the verb's result lists the table (`not_restored`,
  `fallback_base_tables`, `two_way_tables`) with a warning.
- `merge()` and `rebase()` are a SQL three-way merge: base = the fork point
  of whichever side descends from the other (the fork's own content right
  after the fork; the parent at the SCN just before the fork is kept as a
  fallback for tables whose history later DDL made unreadable), ours = the
  target database, theirs = the other branch. Rows are matched by primary key; a row changed differently on
  both sides is a conflict, resolved per `on_conflict` (a callable gets rows
  in Dolt's `base_*` / `our_*` / `their_*` shape). Tables and columns added
  on one side are added to the other; a differing primary key is a schema
  conflict and the verb fails without touching data. Tables without a
  primary key (`history`) only receive the other side's new rows. `rebase()`
  reads the upstream at one SCN, which becomes the branch's new fork point,
  and the merge after it is then a fast-forward.
- `SEEKDB_NATIVE_MERGE=1` makes `merge()` use SeekDB's own `MERGE TABLE ...
  STRATEGY OURS|THEIRS` per table instead. It has no common ancestor (every
  differing row is a conflict; the source's deletes are never applied) but
  measures the native primitive; conflicts are counted with `STRATEGY FAIL`.

A commit ref used with `exec()` is materialised as a temporary fork
(`<db>__tmp_*`) restored to that snapshot and dropped when the connection
closes.

Async mode (`use_async` / `concurrent_requests > 1`) uses an aiomysql pool,
like `dolt_mysql`. Each pool connection is opened on the worker's branch
database.

---

## MatrixOne backend — `matrixone`

Runs against MatrixOne (MySQL-compatible, port 6001). Build it from source
(`make build` in a checkout of https://github.com/matrixorigin/matrixone, Go
1.26+ and cmake needed; v4.2.5 was used here) and start it with
`./mo-service -launch ./etc/launch/launch.toml`, or run the
`matrixorigin/matrixone` image. Connection settings come from `MO_HOST`
(default `127.0.0.1`), `MO_PORT` (`6001`), `MO_USER` (`root`) and
`MO_PASSWORD` (`111`, the standalone default). Storage is measured on the
server's data directory, `MO_DATA_DIR` (default `~/mo/matrixone/mo-data`),
which covers the whole server.

MatrixOne ships "git for data" primitives: database and table branches with
recorded lineage (`DATA BRANCH CREATE DATABASE ... FROM ... {snapshot}`), a
three-way `DATA BRANCH DIFF` / `DATA BRANCH MERGE` that finds the lowest
common ancestor itself, `DATA BRANCH PICK ... BETWEEN SNAPSHOT`, named
snapshots with time-travel reads (`t{snapshot = 'x'}`, readable even after
the database is dropped) and `RESTORE DATABASE ... {snapshot}`. As on
SeekDB, each branch is its own database (`main` is `<db_name>`, branch `X`
is `<db_name>__X`), and a multi-branch script addresses another branch as
`` `<db>__<branch>`.`<table>` `` or a commit as `` `<db>`.`<table>`{snapshot = '...'} ``.

A commit is a database snapshot; its message and order live in the branch
database's `_bb_commits` table, which branches inherit. Per verb
(`MatrixOneToolSuite.IMPLEMENTATION` / `IMPLEMENTATION_NOTES` carry the
same summary for the report):

- `branch()` (native): `CREATE SNAPSHOT` on the parent (the fork point)
  and `DATA BRANCH CREATE DATABASE ... FROM ... {snapshot}`; the new branch
  is snapshotted too so its own delta can be read later.
- `commit()` (composed): `CREATE SNAPSHOT FOR DATABASE` plus the log row.
  `log()` (simulated) reads the table.
- `diff()` (native): `DATA BRANCH DIFF ... OUTPUT SUMMARY` per table.
- `merge()` (composed): `DATA BRANCH MERGE <src>.<t> INTO <dst>.<t> WHEN
  CONFLICT SKIP|ACCEPT` per table ("ours" | "theirs"); the conflict count,
  and the rows a resolve callable gets (Dolt's `base_*`/`our_*`/`their_*`
  shape), come from the two sides' native diffs against the fork snapshot.
  A callable runs over the SKIP result. Tables and columns the source has
  and the target lacks are added first (`DATA BRANCH CREATE TABLE ... FROM`,
  `ALTER TABLE ADD COLUMN`); a differing primary key is a schema conflict
  and the verb fails without touching data. Set `MO_COUNT_CONFLICTS=0` to
  skip the conflict count when `on_conflict` is "ours"/"theirs".
- `rebase()` (composed): a re-fork. A temporary clone of the upstream's
  head snapshot receives the branch's delta since its fork point through
  `DATA BRANCH PICK ... BETWEEN SNAPSHOT` (the branch's own snapshots;
  key-less tables are replayed row by row), conflicts with the upstream's
  delta over the same period are resolved per `on_conflict` ("ours" = the
  upstream, "theirs" = the branch, as in git), and the clone replaces the
  branch. Its lineage now starts at the upstream head, so MatrixOne's LCA
  for a later merge is that head and the merge sees only newer changes.
- `reset()` (composed): `DATA BRANCH DIFF` of the head against the commit's
  snapshot, undone with SQL (rows added since are deleted, rows changed or
  deleted put back, tables and columns created since dropped). The native
  `RESTORE DATABASE <branch> {snapshot}` (`MO_NATIVE_RESET=1`) does it in
  one statement but gives the tables new identities, and later lineage
  diffs across that edge report updated rows as inserted on both sides,
  which broke the rebase of reset batches in S6. A commit inherited from
  the parent is restored row by row from the snapshot's time-travel view.
- `revert()` (simulated): `DATA BRANCH DIFF` between the commit's snapshot
  and its predecessor, inverse applied with SQL.
- `delete()` (native): `DATA BRANCH DELETE DATABASE` (`DROP DATABASE` after
  a restore, which leaves the database without branch metadata).

MatrixOne's diff is reliable for two snapshots of one table, for a clone
(or chain of clones) against its ancestor's head, and for a clone against
the exact snapshot it was cloned from; it drops the ancestor's updates and
deletes when a clone is compared with an *older* snapshot of the ancestor,
which is why `rebase()` replays the branch's delta with `PICK` instead of
merging the branch into the clone. `DATA BRANCH DIFF ... OUTPUT AS` fails
on a table altered since the base (v4.2.5), so diff rows are fetched to the
client. A native-merge conflict between an update and a delete keeps the
update (the row is resurrected). Snapshot names are silently truncated to
64 characters; the backend keeps its own below that. `CREATE INDEX IF NOT
EXISTS` is not accepted (S2 falls back to `CREATE INDEX`).

A commit ref used with `exec()` is materialised as a temporary branch
(`<db>__tmp_*`) created from the snapshot and dropped when the connection
closes. `drop_database()` drops every branch database and every snapshot of
the run (`bb_<db>_*`). Async mode uses an aiomysql pool, like `dolt_mysql`.

---

## Bauplan backend — `bauplan`

Runs against a [Bauplan](https://www.bauplanlabs.com/) lakehouse (Iceberg
tables over S3, with git-like branches, commits, tags and merges in its
catalog). Macrobench only for now: no SQL dump loading (so no microbench) and
no `exec_async`.

### Setup

1. A Bauplan API key (Settings → API Keys), either as `BAUPLAN_API_KEY` in
   `.env` or in a `~/.bauplan/config.yaml` profile (the default profile is
   used; pick another with `BAUPLAN_PROFILE`). The branch prefix is the key's
   user (`client.info()`), or `BAUPLAN_USERNAME`.
2. An S3 bucket the Bauplan deployment can read. The public sandbox only
   imports from a **public, listable** bucket, so use a dedicated bucket:
   everything the benchmark writes there is world-readable.
   ```json
   {"Statement": [{"Effect": "Allow", "Principal": "*",
     "Action": ["s3:GetObject", "s3:ListBucket"],
     "Resource": ["arn:aws:s3:::<bucket>", "arn:aws:s3:::<bucket>/*"]}]}
   ```
3. AWS credentials allowed to write and delete under that prefix, and the
   location, in `.env` (see [Environment Variables](../README.md#environment-variables)).
   The bucket's region is looked up, so `AWS_REGION` need not match it.

`uv run pytest tests/test_bauplan_live.py` checks the setup (slow: tens of
minutes; skipped when `BAUPLAN_S3_URI` is unset). The local parts are
covered offline by `tests/test_bauplan_workspace.py`.

### How it works

A non-admin user can only write branches named `<user>.<name>`, so a run's
root branch (the benchmark's `main`) is `<user>.<db_name>`, created from
`BAUPLAN_SOURCE_REF` (default `main`), branch `x` is `<user>.<db_name>__x`,
and the run's tables live in their own namespace, `bb_<db_name>`.

Bauplan has no SQL writes (`query()` is read-only), so `exec()` works on a
local copy: reads go to `query()` on the branch's head as of the script's
first statement; a statement that writes runs on local DuckDB copies of the
tables it touches (pulled with `scan()`, primary key enforced), and reads of
those tables then run locally too. When the script ends, each changed table
is written to S3 as Parquet and loaded with `create_table(replace=True)` +
`import_data` on a temporary branch, which is merged into the branch: one
atomic commit per `exec()`. If another writer changed one of those tables
meanwhile, the merge conflicts and the script runs again from the new head
(up to `BAUPLAN_PUBLISH_RETRIES` times), so no update is lost. Writes are
therefore visible to other sessions when the script ends, not per
statement; per-statement rows time only the local work, and the EXEC row
includes the publish.

Iceberg keeps neither primary keys nor declared types the way merge needs
them, so each table version (a replaced table gets a new id) has a schema
sidecar in S3, `<BAUPLAN_S3_URI>/<db>/_schema/<id>.json`.

- `branch()` (native): `create_branch`, from a branch or a commit's tag.
- `commit()` (composed): every Bauplan write is already a commit, so a
  commit tags the branch head: `<user>.<db>.c<id>[.m<base32 message>]`.
- `log()` (composed): `get_commits`, keeping the commits the run's tags point
  at, plus the commits a merge carried over (listed in its `bb_commits`
  commit property).
- `diff()` (simulated): tables whose ids differ are row-diffed locally.
- `merge()` (native): `merge_branch`. Bauplan detects conflicts per table;
  on a `MergeConflictError` the conflicting tables are merged row by row
  locally (three-way, base = the newest shared commit), tables only the
  source changed are copied with `revert_table`, and the result is merged in.
  `on_conflict` ("ours", "theirs" or a callable getting Dolt-shaped rows)
  applies to rows both sides changed.
- `rebase()` (composed): a branch from the upstream gets the branch's
  changes as above (`"ours"` = the upstream, as in Dolt), then replaces the
  branch (`delete_branch` + `rename_branch`).
- `reset()` (composed): a branch from the commit's tag replaces the branch.
- `revert()` (simulated): the commit's row changes, inverted locally and
  published.
- `delete()` (native): `delete_branch`.

A deleted or renamed branch's `<name>@<hash>` refs stop resolving, so commit
refs resolve through tags. Commit refs are read-only in `exec()`. Multi-branch
scripts are not supported (`query()` reads one ref). `drop_database()`
deletes the run's branches, tags and S3 files.

### Behaviour to expect

- Each `exec()` that writes costs a temporary branch, an S3 upload plus
  `create_table` and `import_data` jobs per changed table (about 10 s each;
  tables are published in parallel), and a merge. Reads through `query()`
  take about 2 s. Start with `--mini`.
- Every write rewrites the whole table.
- Conflicts are detected per table, so concurrent writers to one table
  (the TPC-C spine load) often re-run their scripts.
- FOREIGN KEY and CHECK constraints are accepted and ignored; indexes are
  not supported.
- Bauplan stores tables only, so a view's definition is kept in the
  branch's `_bb_views` table (published, branched and merged like a table)
  and the view is recreated locally over the tables it reads; a statement
  that reads a view therefore runs locally.
- Per-operation storage is not measured (`--measure-storage` is ignored).

---

## Neon backend — `neon` (Lakebase Postgres on Neon)

Runs against Neon's API (`console.neon.tech/api/v2`) with `NEON_API_KEY_ORG`
from `.env`. Each run creates a project of its own (`project_<db_name>`,
region `NEON_REGION`, default `aws-us-east-1`, Postgres `NEON_PG_VERSION`
17, a 2-day history window `NEON_HISTORY_RETENTION_SEC`) and deletes it
afterwards; stale benchmark projects left by interrupted runs are deleted
before a run starts. Every compute is a fixed `NEON_COMPUTE_CU` (2 CU) and never
auto-suspends (`NEON_BRANCH_SUSPEND_TIMEOUT_SEC=-1`): Neon's scale-to-zero
counts only running statements as activity, so with the plan default (5
min on Launch) a compute that a worker holds but has not queried for 5
minutes, or one a merge reads over `postgres_fdw` while busy elsewhere, is
suspended under its connections ("SSL connection has been closed
unexpectedly"). Computes are suspended explicitly instead, by the
active-compute budget below and on delete.

Branches are Neon branches with one read-write compute each. Neon versions
storage but has no commits, diff or merge, so the adapter builds them from
point-in-time branching (`parent_lsn`), branch restore and `postgres_fdw`:

- `branch()` (native): `POST /branches` with `parent_id`, `parent_lsn` for a
  commit ref, and a compute; the verb waits for the operations to finish
  and writes a fork row on the new branch (its own LSN and the parent point
  it was cloned from, the base of later merges).
- `commit()` (composed): a row in the branch's `_bb_commits` table plus
  `pg_current_wal_flush_lsn()` as the commit's point in time; `log()` reads
  the table. A commit ref is read through a temporary branch at that LSN,
  cached between uses, deleted when the connection closes.
- `diff()`: per table a row hash on each compute; the differing tables are
  pulled over `postgres_fdw` into temp tables and compared locally.
- `merge()`: SQL three-way merge on the target's compute. The base is a
  temporary branch at the source's fork LSN (its creation is inside the
  verb's latency), theirs is the source's compute, both pulled over
  `postgres_fdw`; rows are matched by primary key, conflicts resolved per
  `on_conflict` with the same callable row shape as the other backends;
  deletes go in reverse foreign-key order and upserts in forward order
  (the role is not a superuser, so constraints stay on).
- `rebase()`: the same three-way merge of the upstream into the branch,
  then a rebase row moves the branch's base to the upstream's LSN so the
  merge back only sees newer changes.
- `revert()`: temporary branches at the commit's LSN and its predecessor,
  inverse delta applied locally.
- `reset()` (native): `POST /branches/{id}/restore` to the commit's LSN.
  Neon requires `preserve_under_name` and keeps the pre-restore state in a
  backup branch (`<branch>_bk_*`) that cannot be deleted before the project.
- `delete()` (native): `DELETE /branches/{id}`; a branch that still has
  children is deferred and retried after later deletes and at close.
- Multi-branch queries (`exec(mode="multi")`) are not provided: Neon has no
  multi-branch query semantics, and the scenarios' cross-branch reads run
  once per branch instead (recorded as the `multi_ref_exec: unsupported`
  implementation entry).

Quotas are capacity, not errors. Neon limits *active computes* per
project (20 on the Launch plan, the default branch exempt), not branches,
so the process keeps at most `NEON_ACTIVE_BUDGET` (18) computes active:
when a compute is needed above that, the least recently used one that no
connection holds is suspended first (`NEON_SUSPEND_ON_SWITCH=1` instead
suspends a branch's compute whenever the connection moves off it); a
suspended compute resumes on the next connect, and both land in `CONNECT`.
A connect refused for the compute limit rebuilds the registry from
Neon's own list of active computes, suspends the least recently used
ones no connection holds, and retries (`active_compute_limit_hits`,
`limit_suspends` and `active_compute_unregistered` in the e2e stats'
`backend_observations` count how often that happened). All API calls share one process-wide token bucket under the
documented 700 requests/minute (`NEON_API_RATE_PER_MIN`, `NEON_API_BURST`);
bucket waits are part of the verb's cost and are summed in the e2e stats'
`backend_observations`, while reactive waits (429/423/503 backoff, compute
limit) are recorded as `API_RETRY_WAIT` rows. Connections use the unpooled
endpoint: the pooler runs PgBouncer in transaction mode, where session
state (temp tables, the `search_path` postgres_fdw sets on its remote
sessions) leaks between clients. Storage is the sum of the branches'
`logical_size` from the API; there is no GC hook.

---

## PostgreSQL file-copy backend — `file_copy`

Plain PostgreSQL (18 or later) where a branch is a database. The one native
branching primitive is `CREATE DATABASE <child> TEMPLATE <parent> STRATEGY =
FILE_COPY`; with `file_copy_method = clone` (the run sets it server-wide,
`FILE_COPY_METHOD`) the data files are reflinked, so on a copy-on-write
file system (XFS with `reflink=1`, Btrfs, APFS) a clone shares its blocks
with the template until either side writes. Connection settings come from
`PGSQL_USER`, `PGSQL_PASSWORD`, `PGSQL_HOST`, `PGSQL_PORT` (also read from
`.env`). This repository's server is PostgreSQL 18 on an XFS loop volume
mounted at `/mnt/pgbench` (`sudo -u postgres /usr/lib/postgresql/18/bin/pg_ctl
-D /mnt/pgbench/pgdata -l /mnt/pgbench/pg.log start`, port 5434).

Everything beyond branch and delete is built on that clone, on
`postgres_fdw` (one database reading another's tables) and on plain SQL;
`DBToolSuite.implementation()` records which is which:

- `branch()` (composed): the clone of the parent, plus, for a fork from a
  branch head, a second clone of the child kept as the merge base (the
  parent moves on); a fork from a commit uses the commit's snapshot as its
  base. A template may have no other connection while it is copied, so the
  backend keeps every connection it opens in a process-wide registry: a
  clone closes the idle connections to its template (a parked connection
  reopens on its next use, recorded as a `CONNECT`), waits for the busy
  ones (a verb or exec in flight) and holds new ones back until the copy is
  done. The wait is part of the verb's latency; the e2e stats'
  `backend_observations` count `parked_connections`, `quiesce_waits`,
  `quiesce_wait_sec` and `clone_retries`.
- `commit()` (composed): a row in the branch's `_bb_commits` table, then a
  clone of the branch database as the commit's snapshot (read-only; a
  commit ref connects to it). A clone costs two checkpoints plus one
  reflink per data file, with the branch's connections parked meanwhile.
  `log()` reads the table.
- `diff()`, `merge()`, `rebase()`, `revert()` (simulated): the same SQL
  three-way machinery as Neon's (`dblib/pg_merge.py`), on local databases
  instead of computes. The merge base is the fork or last-rebase snapshot
  of whichever side descends from the other; `rebase()` first clones the
  upstream (its head keeps moving under load) and that clone becomes the
  branch's new base, so commits are not replayed and lineage is not
  rewritten; `revert()` applies the inverse of (predecessor snapshot ->
  commit snapshot) and records the result as a commit with its own
  snapshot.
- `reset()` (composed): `DROP DATABASE` of the branch, then `CREATE DATABASE
  ... TEMPLATE <commit snapshot>`; the snapshot's log ends at that commit.
- `delete()` (native): `DROP DATABASE` of the branch, its bases and its
  snapshots; a snapshot another branch's log still references (a commit
  merged into the spine, a fork from a commit) is kept until the run's
  cleanup, so reverting a deleted candidate's commit still works.
- Multi-branch queries (simulated): `db.table(ref, t)` imports the other
  ref's table into the session's database through `postgres_fdw` (once per
  exec; the foreign-server connection is dropped when the exec ends, since
  it would otherwise count as a connection to that database).

Storage: with `PGSQL_DATA_DIR` set to the mount point of a volume dedicated
to the server, storage is the volume's usage minus WAL (`pg_ls_waldir()`),
which counts shared blocks once (`server` scope); without it, the sum of
`pg_database_size()` over the run's databases, which counts them once per
clone. `gc()` is a `CHECKPOINT`. All databases of a run share the prefix
`<db_name>__`; cleanup (and the start of a run) drops them with `FORCE`.

---

## Chronos backend — `chronos`

[Chronos](https://github.com/mitdbg/chronos) (arXiv:2609.14889) is a
bolt-on branching library, not a server: every registered table lives once
in a physical interval table (`_chronos_b_interval_<t>`) whose rows carry a
half-open visibility interval `[live_lo, live_hi)` and a tombstone; a
branch owns an interval and reads the versions that contain its branch
point. A fork is a metadata transaction (the parent's interval is split, no
data is copied), a read is a range predicate, a write splits the inherited
version at the writer's interval. The library speaks its own Python API
(`ChronosBranchContext`: `create_branch`, `checkout` sessions with
`query`/`execute`, `create_checkpoint`, `diff`, `merge_apply`,
`delete_branch`) and runs the application's SQL itself over a parsed
subset. `dblib/chronos.py` is a shim between that API and the suite.

Setup: the backend uses the same PostgreSQL server as `file_copy`
(`PGSQL_*`), one database per run, and needs the optional dependency
(`uv sync --extra chronos`, a source build of `chronos-core` pinned to the
commit the backend was written against; it needs `libpq-dev`, `libboost-dev`,
`libsqlite3-dev`, `python3-dev` and a C++17 compiler). The run's schema and
seed data are loaded as ordinary PostgreSQL tables with full SQL; the first
versioning verb *adopts* them: every table is registered with Chronos (its
rows copied into the interval table, a table without a primary key gets a
synthetic `_bb_rowid` key, the original is dropped) — the integration path
the Chronos documentation describes. From then on every statement goes
through a Chronos branch session. Chronos runs with
`enable_schema_branching=True` because the scenarios create tables and
columns on branches; in that mode Chronos refuses its native
`merge_apply`, so merge and everything derived from it are built here on
its native diff and bulk-write primitives. `DBToolSuite.implementation()`
records which is which:

- `branch()` (composed): `create_checkpoint` on the parent (the fork base,
  kept for later merges) and `create_branch_from_checkpoint`; a fork from a
  commit forks from that commit's checkpoint. Both are metadata
  transactions. Chronos has no checkpoint deletion, so fork bases and
  commits pin their versions for the run.
- `commit()` (composed): `create_checkpoint` (an immutable interval split;
  a commit ref is a read-only session on it) plus a row in the `_bb_log`
  bookkeeping table, which `log()` reads (simulated: Chronos keeps no
  commit history).
- `diff()` (composed): `ChronosBranchContext.diff` between two branches; a
  commit ref is read through a temporary branch forked from its checkpoint.
- `merge()`, `rebase()` (simulated): a three-way merge in the shim —
  native `diff(base, source)` and `diff(base, target)` against the fork or
  last sync checkpoint, conflicts compared by key, the changes applied with
  native `upsert_rows`/`delete_keys`, tables and columns added on the
  source replayed as DDL on the target (a differing key or type is a schema
  conflict and fails the verb). After a merge or rebase the source gets a
  sync checkpoint that becomes the next base. `rebase()` is the same merge
  with the upstream as the source (the branch's own changes are "theirs").
- `revert()` (simulated): the inverse of the diff between the commit's
  checkpoint and its predecessor's, applied with the same primitives, then
  a commit. `reset()` (simulated): the diff from the branch to the commit's
  checkpoint applied back, with tables and columns added since dropped;
  Chronos cannot move a branch's read point.
- `delete()` (native): `delete_branch` (metadata; versions are reclaimed by
  Chronos's background GC). Chronos deletes a branch's whole subtree, so a
  branch with live children is tombstoned (hidden) and deleted once they
  are gone (`deferred_deletes` in `backend_observations`).
- Multi-branch queries (simulated): `db.table(ref, t)` creates a temporary
  view over the interval table with the visibility predicate of the ref's
  branch point — what Chronos itself substitutes for a table — and the
  SELECT, rewritten by the session for its own branch, runs on a plain
  connection.

What the six-scenario sweep showed (PostgreSQL 18 on this box, CH scale 1,
chronos-core 607418d): a fork, checkpoint or delete costs 10 to 25 ms, in
the range of Dolt's and well below the clone-based backends, and the
per-statement overhead of Chronos's own DML executor is 2 to 10× plain
PostgreSQL. Three properties of the design dominate the longer scenarios:

- History accumulates in the live tables. Every write after a checkpoint
  splits the row into an old and a new version in the same physical table,
  checkpoints pin the old versions for the run, and SELECTs carry no index
  on the interval bounds, so analytical queries scan every version. S4
  (spine checkpoint every 2 s under eight TPC-C clients) had four
  order_line versions per visible row after twelve minutes, and the spine's
  CH queries dominated its 41 minutes.
- Branch-local DDL copies the table. `ALTER TABLE` on a branch creates a new
  physical table with the rows visible to that branch (S4: one copy of
  customer per dev branch, one of stock per spine migration).
- Branch management contends with the branch's writers. Every write holds a
  `FOR SHARE` lock on its branch's metadata row and `create_branch`,
  `create_checkpoint` and `delete_branch` need the row exclusively (they
  also raise `chronos_session_barrier_in_progress` instead of waiting when
  another one is in flight). The shim retries the barrier and holds a
  per-branch gate while the management call runs (`gate_waits`,
  `barrier_retries_*` in `backend_observations`); without it S5's branch
  deletes starved under the spine load until the stall watchdog cancelled
  them.

Two more things the shim guards against: the background interval-GC worker
dies on its first error (in S1 "out of shared memory", PostgreSQL's
`max_locks_per_transaction` exhausted by a GC transaction touching every
physical table) and would then block the context's close forever, so the
shim clears the flag and runs the reclamation synchronously in `gc()`
(`gc_worker_died`); the rows a merge applies are re-read from the
source branch rather than taken from the diff's reported values
(`diff_values_stale` counts disagreements); and a bulk `upsert_rows` or
`delete_keys` that raises a duplicate version key falls back to one
statement per row through Chronos's own executor
(`bulk_write_fallback_rows`). The two merge guards came from S6, where the
first run lost one roll-up increment (a merge wrote a row back to its
pre-rebase value) and the second run's merge failed on exactly that
duplicate key; the third run passed every invariant with neither guard
firing, so both failures are intermittent and are recorded, not explained
(`run_stats/macro_20261011/logs/data_agent_chronos_run{1,2}.log`). The
shim's merge is not atomic: it writes table by table into the live target,
so a failure midway leaves a partial merge, unlike Chronos's staged native
merge. Concurrent TPC-C deliveries on
the spine race on the tombstone of the same new_order row and fail with a
duplicate key, which Chronos retries three times before the driver's own
retry (`DELETE_ROWS` failures in the stats).

The SQL shim: SELECTs run as Chronos rewrites them (each registered table
replaced by its visible-version subquery; joins, CTEs, subqueries and
window functions pass through to PostgreSQL). DML is executed by Chronos's
own evaluator over its subset — `INSERT ... VALUES` with a column list,
`UPDATE` with simple assignments, `DELETE`; no `INSERT ... SELECT`,
`RETURNING`, `NOW()`, `BETWEEN`, scalar subqueries. A statement it rejects
is simulated: the shim evaluates it as a SELECT on the branch (PostgreSQL
computes the new values) and applies the rows with
`upsert_rows`/`delete_keys` (`simulated_update` etc. in
`backend_observations`). `CREATE TABLE` is normalised to what Chronos
accepts (table-level `PRIMARY KEY` made inline; `NOT NULL`, `UNIQUE`,
`CHECK`, `FOREIGN KEY` and non-constant defaults dropped; a keyless table
gets `_bb_rowid`), `CREATE VIEW` is simulated by inlining the view's query
into later SELECTs, a `UNIQUE` index becomes a plain one (Chronos enforces
no constraints beyond the logical key). Parameters are translated from
`%s` to Chronos's named form. Storage is `pg_database_size()` of the run's
database (`database` scope); `gc()` waits for Chronos's background
reclamation and runs `VACUUM`.

---

## Chronos DB backend — `chronosdb`

**Not the `chronos` backend above.** `chronos` is MIT's Chronos
(mitdbg/chronos), a library that adds interval branching to a PostgreSQL
database. [Chronos DB](https://github.com/Abhishekxdg/chronosdb-engine) is a
separate system, unrelated to it: a database server of its own (Rust, the
Postgres wire protocol, `chronos serve`) whose copy-on-write branches are
called *worlds*. The backend is `dblib/chronosdb.py`; it talks to the server
with psycopg, and every verb is one or two of the engine's SQL statements.

### Setup

```bash
chronos serve /path/to/folder          # Postgres protocol on 127.0.0.1:5433
./scripts/run_macrobench.sh --mini rl_env chronosdb
uv run pytest tests/test_chronosdb_live.py tests/test_chronosdb_unit.py
```

| Variable | Meaning (default) |
|----------|-------------------|
| `CHRONOSDB_HOST`, `CHRONOSDB_PORT` | server (`127.0.0.1`, `5433`) |
| `CHRONOSDB_USER`, `CHRONOSDB_PASSWORD` | role (`chronos`) and the server's token, if it was started with one |
| `CHRONOSDB_HISTORY_RETENTION` | how far back commits stay readable, set server-wide at setup (`1 day`) |
| `CHRONOSDB_BY_COLUMNS` | merge a row both sides changed column by column, as Dolt merges cells (`1`); `0` for whole rows |
| `CHRONOSDB_LEGACY` | `auto` (by `version()`), `1` for 0.4.1's statements, `0` for 0.4.2's (`auto`) |

The run's database is a world of its own: `CREATE DATABASE <db_name>` makes
an empty world with no parent, which is the run's `main`; branch `x` is the
world `<db_name>__x` (Chronos DB's own `main` is left alone, and is
protected against direct writes by default). One server folder can hold
several runs, one at a time for clean storage numbers: storage is `SHOW
DISK`'s total, the whole folder (`server` scope); `gc()` is `CHECKPOINT`.

### Verbs

| Verb | Statement(s) | Kind |
|------|--------------|------|
| `branch` | `CREATE WORLD <db>__x FROM <src>` (a fork copies two pointers); from a commit, `FROM '<world>@<moment>'` | native |
| connect | `SWITCH WORLD`; a commit ref is `USE WORLD '<world>@<moment>'`, read only (releases up to 0.4.1 refuse that form; the backend then connects to the database `<world>@<moment>`, counted as `past_connections`) | native |
| `commit` | a row in the world's `_bb_commits` table, then the server's clock (ms) as the commit's moment | composed |
| `log` | `SELECT` from `_bb_commits` (forks inherit it, merges carry it, a reset rewinds it) | simulated |
| `diff` | `DIFF WORLD a TO b SUMMARY` (rows counted per table without reading them; 0.4.1: `DIFF WORLD a TO b`, its rows counted); the schema half from the same table-level rows | native |
| `merge` | `MERGE WORLD src` (into its parent), `REBASE WORLD dst` (a parent merged into its child), or `MERGE WORLD src INTO dst` (any other pair) | native |
| `rebase` | `REBASE WORLD x` (onto its parent); a parent rebased onto its own child is `MERGE WORLD child` | native |
| `revert` | `UNDO DIFF 'w@previous' TO 'w@commit' EXCEPT TABLES (_bb_commits)` on the branch, then a commit (0.4.1: `DIFF WORLD 'w@commit' TO 'w@previous' AS SQL`, run in one transaction) | native |
| `reset` | `RESTORE WORLD x TO <moment>` | native |
| `delete` | `DROP WORLD x` | native |

- **Commits are moments.** Chronos DB keeps every version of every world for
  `history_retention`, so a commit copies nothing: it records a time, and
  `'world@time'` reads the world as it was then. The first read of a moment
  rebuilds it from the log (up to a checkpoint's worth of log), later reads
  hit a cache. The backend waits for the next millisecond after a commit so
  the next write falls after its moment.
- **A merge consumes its source.** A whole merge into the parent drops the
  merged world, as the engine defines it; a later `delete()` of it records
  OK and counts `delete_after_merge`. `merge(into=parent_of_x, source=x)`
  after `rebase(parent, onto=x)` (S2's reject path) finds x merged already
  and returns `up_to_date` (`merge_already_merged`).
- **Conflicts.** Merges and rebases run `BY COLUMNS`: a row both sides
  changed in different columns is combined, and only a column both changed
  (or a row one side deleted and the other changed) is a conflict, as Dolt
  counts cells (`CHRONOSDB_BY_COLUMNS=0` for whole rows). With `"ours"` or
  `"theirs"` the verb is one statement, `... BY COLUMNS USING OURS|THEIRS`,
  and its NOTICE gives the count (Chronos DB 0.4.2 on). Chronos's `OURS`
  is the world being merged, so the benchmark's `"ours"` (the target) is
  `THEIRS` for a child merged into its parent and `OURS` for a parent merged
  into its child. With a resolve callable, or before 0.4.2: a plain
  `MERGE`/`REBASE` fails on a conflict (40001), the backend lists the rows
  with `MERGE WORLD ... DRY RUN` and redoes the statement with `USING`; the
  callable gets the dry run's rows in Dolt's `base_`/`our_`/`their_` shape
  and runs on the target after a merge that kept the target's rows. All the
  statements are in the verb's latency. Chronos DB has no fast-forward:
  every merge is three-way and `fast_forward` is always false.
- **Schema conflicts.** When both sides added different columns to one
  table (S4: the spine adds `c_tier`, a dev branch adds its own column),
  the merge or rebase takes both. Both changing the same column (S4's
  same-named `c_tier` with another type) is refused ("both sides changed
  table customer") and the verb fails with `schema conflict`. Releases up
  to 0.4.1 refuse any table whose columns both sides changed.
- **No multi-branch statements.** A statement reads one world (and its own
  past through `AS OF`); cross-branch reads run once per branch.
- **Revert conflicts.** `UNDO DIFF` fails (40001) when a row the commit
  changed has changed again since, as git and Dolt fail a revert on a
  conflict; the verb fails with `revert conflict` and nothing is reverted.
  On 0.4.1 the inverse diff's statements overwrite such rows instead.
- **Server version.** The three 0.4.2 statements above (the merge's NOTICE,
  `DIFF ... SUMMARY`, `UNDO DIFF`) are used when `version()` says Chronos
  0.4.2 or later; `CHRONOSDB_LEGACY=1` keeps the 0.4.1 statements, `=0`
  uses the new ones on a build that still says 0.4.1.
- **Delete with forks.** `DROP WORLD` is refused while the world has forks
  (2BP01); the delete is deferred and retried after later deletes and at
  close (`deferred_deletes`).

### What the six-scenario run showed

One run of each full configuration at W=5 with the 2 h cap, one job at a
time on a GCP c2d-standard-16, against `file_copy` (Postgres 18.6, XFS with
reflinks) and `dolt` (Doltgres 1.4.0) on the same VM. Chronos DB was `main`
after the engine fixes this benchmark led to (#237 to #244, and #257 for S4);
seconds of workflow, then invariants passed:

| Scenario | chronosdb | file_copy | dolt |
|----------|-----------|-----------|------|
| S1 rl_env | 1,130 s, 560/560 | 2,529 s, 560/560 | 2 h cap (12 of 16 tasks), 420/420 |
| S2 context_mgmt | 2.2 s, 3/3 | 53 s, 3/3 | 13 s, 3/3 |
| S3 multi_agent | 3.9 s, 8/8 | 149 s, 8/8 | 19 s, 8/8 |
| S4 dev_agent | 663 s, 122/122 | 4,987 s, 123/123 | 563 s, 121/121 |
| S5 ops_agent | 515 s, 10/10 | 1,817 s, 10/10 | 634 s, 10/10 |
| S6 data_agent | 2,275 s, 128/128 | 2,817 s, 128/128 | 1,493 s, 64/128 |

- S5's time to recovery (the reset to before the bad deploy) was 18.8 s,
  against 195 s on `file_copy` and 208 s on `dolt`.
- The `dolt` S6 failures are S6.2: `dolt_reset('--hard', ...)` succeeded
  and the batch still held the rows loaded after the commit. Possibly this
  Doltgres version; not investigated.
- Conflict counts are not comparable: in this run Chronos DB counted every
  row both sides changed (whole-row merge), and Dolt's count is
  `dolt_merge()`'s `conflicts` result, about one per merge (508 over S3's
  512 merges), not a row count.
- Chronos DB's weak spots in this run: the CH queries (Q3/Q18 about 4x
  Postgres at W=1), memory under eight concurrent CH queries (23 GB RSS at
  the peak), the spine's TPC-C throughput while agents work (S4: 28 txn/s,
  `dolt` 30, `file_copy` 73), and `diff` / `revert` of many rows (10,000
  rows: 0.5 s / 2 s).
- Before those fixes, Chronos DB 0.4.1 ran BranchBench's three-column joins
  as nested loops (S1 made no progress) and was OOM-killed in S4.

Rerun of the chronosdb column with the 0.4.2 statements (merges `BY
COLUMNS` in one statement, `DIFF ... SUMMARY`, `UNDO DIFF`), same VM:
S1 994 s, S2 2.0 s, S3 4.7 s, S4 580 s (124/124), S5 505 s (recovery
10.4 s), S6 2,221 s, every invariant passed. S4's rebase conflicts went
from 2,174 rows to 254 (Dolt 117). Verbs microbenchmark at 10,000 rows:
`diff` 14 ms (was 495), `revert` 120 ms (was 2,051).

---

## TerminusDB backend — `terminusdb`

[TerminusDB](https://terminusdb.org) is a document/graph database with
git-like branches. It has **no SQL interface**: data goes through a JSON
document API, WOQL (a Datalog-style query language) and GraphQL, and every
write request is one commit. The macrobenchmark issues SQL, so TerminusDB
is wired for the **microbenchmark only**; `dblib/terminusdb.py` runs no
SQL and is not in the macrobenchmark's backend list.

Start a server and install the one extra dependency (a SQL parser, used to
recognise the microbenchmark's statements):

```bash
docker run -d --name terminusdb -p 127.0.0.1:6363:6363 \
    -e TERMINUSDB_ADMIN_PASS=root terminusdb/terminusdb-server:latest
uv sync --extra terminusdb
TERMINUSDB_REUSE_LOAD=1 ./scripts/run_single_thread_bench.sh terminusdb db_setup/ch-w1.sql 16 \
    --operations READ,INSERT,BRANCH_CREATE,BRANCH_MERGE
uv run pytest tests/test_terminusdb_live.py tests/test_tpcc_woql_live.py
```

| Variable | Meaning (default) |
|----------|-------------------|
| `TERMINUSDB_URL` | server (`http://127.0.0.1:6363`) |
| `TERMINUSDB_USER`, `TERMINUSDB_PASSWORD` | credentials (`admin`, `root`) |
| `TERMINUSDB_TEAM` | organisation that owns the database (`admin`) |
| `TERMINUSDB_STORAGE_DIR` | host path of the server's storage directory, for storage measurements (whole server) |
| `TERMINUSDB_CONTAINER` | alternatively, the Docker container to run `du` in |
| `TERMINUSDB_LOAD_BATCH` | documents per request while loading (`5000`) |
| `TERMINUSDB_REUSE_LOAD` | `1`: keep the loaded database between runs and restore it (delete the other branches, reset `main`) instead of loading the dump again |
| `TERMINUSDB_TIMEOUT_SEC` | give up on a request after this long (wait forever) |

### Data model and statements

A table is a document class whose properties are the columns (all
optional); a row is a document with the id `<table>/<pk1>_<pk2>...`. The
loader reads the SQL dumps the other backends load (`CREATE TABLE`,
`ALTER TABLE ... PRIMARY KEY`, `COPY ... FROM stdin`, `INSERT`) and writes
a schema plus documents; each class keeps its column list, SQL types and
primary key in `@metadata`. `util/db_helpers.py` reads that catalog where
it queries `information_schema` on the SQL backends.

The microbenchmark sends SQL text through `exec()`. The backend parses
each statement once and issues the matching native call:

| Statement | TerminusDB call |
|-----------|-----------------|
| `SELECT ... WHERE <whole primary key> = ...` | `GET` one document by id |
| `INSERT INTO t (...) VALUES (...)` | `POST` documents |
| `UPDATE` of every non-key column `WHERE <whole primary key>` | `PUT` (replace) one document |
| `DELETE ... WHERE <whole primary key>` | `DELETE` one document by id |
| `SELECT` with any other conjunctive filter, `COUNT(*)`, `LIMIT` | one WOQL query |
| `UPDATE` / `DELETE` with any other filter | one WOQL query, one commit |

An equality in a filter is a triple with the value as its object (an index
lookup); a range bound binds the column and compares, and a row-value
comparison `(a, b) >= (x, y)` is expanded lexicographically. Anything else
(joins, `GROUP BY`, `ORDER BY`, expressions in `SET`, DDL, `BEGIN`) raises
`NotSupportedError` and the `exec()` is recorded `FAILED`. The `DDL_*`
operations are therefore not available.

### Verbs

| Verb | Implementation |
|------|----------------|
| `branch`, `delete`, `log`, `diff`, `reset`, `rebase` | one native call each |
| `commit` | every write is already a commit, so `commit()` writes nothing: it reads the branch head and returns it as the commit id (`simulated`). The first write since the previous `commit()` is remembered from the write responses, so `revert` can undo all a `commit()` covers |
| `merge` | TerminusDB has no merge. Composed: the source head, the common ancestor (remembered per branch pair; found from the two logs the first time) and one `apply` of the diff between them as a squash commit. `apply` refuses a conflicting diff (HTTP 409, nothing applied) and names the documents; `ours` then applies the source's other documents and `theirs` all of them. A callable policy is treated as `ours` |
| `revert` | one log request for the parent of the first write the commit covers, then `apply` of the inverse diff |
| connection switch | the API is stateless: a switch changes the URL of the next request and costs nothing |
| commit refs | reads at `branch@commit` are native; writes there are refused |

`exec_async` and multi-branch exec are not supported.

### What the microbenchmark measured

One run on TerminusDB 12.0.7 in Docker on a laptop (WSL2), `db_setup/ch-w1.sql`
(609,078 rows in 12 tables), table `orders` (30,000 rows), 16 spine
branches, one thread; `results/terminusdb/micro_w1/run.sh` is the driver.
Loading the dump took about 12 minutes.

| Operation | Median | p95 | n |
|-----------|--------|-----|---|
| Read (one row) | 6.8 ms | 8.0 ms | 1000 |
| Insert | 43 ms | 68 ms | 1000 |
| Update (one row) | 47 ms | 101 ms | 1000 |
| Delete (one row) | 51 ms | 77 ms | 1000 |
| Range read (200 rows) | 1.3 s | 1.3 s | 200 |
| Range update (200 rows) | 1.6 s | 2.8 s | 200 |
| Branch create | 18 ms | 21 ms | 50 |
| Connect | < 0.01 ms | < 0.01 ms | 949 |
| Commit | 12 ms | 19 ms | 100 |
| Diff | 21 ms | 26 ms | 100 |
| Log (10 entries) | 25 ms | 28 ms | 100 |
| Merge | 121 ms | 162 ms | 100 |
| Rebase | 21.8 s | 40.7 s | 20 |
| Revert | 131 ms | 228 ms | 100 |
| Reset | 20 ms | 26 ms | 100 |
| Branch delete | 18 ms | 35 ms | 15 |

* **Every write is a commit**, so the insert, update and delete latencies
  include one. A point read is one request.
* **Range operations scan.** A range on the primary key is a WOQL filter
  over the property triples of the whole class; there is no ordered index
  to seek in, so a 200-row range over 30,000 rows costs over a second.
* **Rebase grows with the database.** It took 0.3 s on an almost empty
  database and about 22 s on this one (two sizes measured, nothing in
  between). Merge and revert, which use `apply`, stayed near 0.1 s.
* **Rebase fails now and then with a bare HTTP 500** and leaves the branch
  untouched; the same request then succeeds. The backend repeats it (up to
  4 attempts) and counts `rebase_retries` in the summary's
  `backend_observations`. In an isolated test 3 of 40 rebases needed it;
  3 of the 20 here took about twice the median.
* **Concurrent writers slow each other down.** In one small run with four
  threads, each inserting on its own branch, an insert took about 280 ms
  against 30 ms with one thread on the same data, and total throughput
  fell from about 33 to 6 inserts per second. Not investigated further.
* **One TCP connection per request.** On a kept-alive connection the
  response body waits for a delayed ACK: a point read took 56 ms against
  5 ms on a fresh connection. The backend sends `Connection: close`.

### The macrobenchmark's workload in WOQL

`macrobench/tpcc_woql.py` is `macrobench/tpcc.py` written by hand for
TerminusDB: the five TPC-C transactions and the five CH queries, one
document-API or WOQL request per SQL statement, in the same order.
`tests/test_tpcc_woql_live.py` loads the same seeded data into PostgreSQL
and TerminusDB, runs the SQL on one and the WOQL on the other, and checks
that the transactions return the same values, leave the same table
contents, and that the five queries return the same rows.

```bash
uv run python scripts/run_terminusdb_tpcc.py --output-dir run_stats/terminusdb_tpcc
```

seeds the CH dataset the macrobenchmark uses (seed 42, one warehouse), runs
a TPC-C mix on a fresh branch, then each CH query, and records every
request under the SQL statement it stands for, in the usual parquet layout.

One run on the same server, at the macrobenchmark's default scale
(608,435 rows: 100,000 items and stock rows, 30,000 customers and orders,
299,394 order lines; seeding took 13 minutes), 200 transactions and three
runs of each query looking back 7 days; results in
`results/terminusdb/tpcc_woql/`:

| Transaction or query | Median | p95 | n |
|----------------------|--------|-----|---|
| new_order (about 35 requests) | 1.2 s | 2.1 s | 96 |
| payment (4 requests) | 158 ms | 279 ms | 80 |
| delivery (10 districts, 7 requests each) | 11.9 s | 22.8 s | 6 |
| order_status (3 requests) | 71 ms | 137 ms | 7 |
| stock_level (2 requests) | 232 ms | 574 ms | 11 |
| CH Q1 | 238.6 s | 240.8 s | 3 |
| CH Q3 | 32.0 s | 32.1 s | 3 |
| CH Q6 | 15.0 s | 15.0 s | 3 |
| CH Q12 | 183.3 s | 184.2 s | 3 |
| CH Q18 | 29.1 s | 29.1 s | 3 |

All 200 transactions and all 15 query runs completed. A request that
writes one row took 29 to 43 ms (a commit each) and a read by primary key
8 to 16 ms, whatever the statement, so a transaction costs roughly its
number of requests times that. The statements that are not a lookup are
slower: `MIN(no_o_id)` over a district's 900 pending orders took 0.6 s and
the stock-level count 0.2 s. The CH queries, which scan and group the
order lines, took from 15 s (Q6) to 4 minutes (Q1). WOQL does not reorder a
conjunction, so these timings depend on how each query is written; they
are one hand-written form, checked for correctness but not tuned by a
TerminusDB expert.

This is a measure of TerminusDB running this relational workload, not of
TerminusDB at its best: the tables are kept as flat documents with foreign
keys as plain values, so every join is a value join, where a schema
designed for TerminusDB would link documents. A sequence of requests is
also not a transaction: each write commits on its own, and another client
can interleave.

