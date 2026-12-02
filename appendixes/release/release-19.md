<a id="RELEASE-19"></a>

# E.1. Release 19 [#](#e.1.-release-19)

<dl class="toc"><dt><span class="sect2"><a href="#e.1.1.-overview">E.1.1. Overview</a></span></dt><dt><span class="sect2"><a href="#e.1.2.-migration-to-version-19">E.1.2. Migration to Version 19</a></span></dt><dt><span class="sect2"><a href="#e.1.3.-changes">E.1.3. Changes</a></span></dt><dt><span class="sect2"><a href="#e.1.4.-acknowledgments">E.1.4. Acknowledgments</a></span></dt></dl>

**Release date:**2026-11-19

<a id="RELEASE-19-HIGHLIGHTS"></a>

### E.1.1. Overview [#](#e.1.1.-overview)

PostgreSQL 19 contains many new features
and enhancements, including:

* New [REPACK](../../reference/sql-commands/sql-repack.md "REPACK") command that reclaims disk space and
  reorganizes table contents, which can improve query performance.
  `REPACK (CONCURRENTLY)` allows repacking without
  blocking reads and writes to the table.
* [pg_plan_advice](../contrib/pgplanadvice.md "F.30. pg_plan_advice — help the planner get the right plan") extension for controlling query planner
  decisions and [pg_stash_advice](../contrib/pgstashadvice.md "F.33. pg_stash_advice — store and automatically apply plan advice") extension that applies plan
  advice automatically based on the query.
* Better performance in many areas, including automatic scaling of the
  number of I/O worker processes, quicker foreign-key checks, and further
  planning and execution optimizations.
* Logical replication can now be enabled without a server restart when
  [wal_level](https://www.postgresql.org/docs/19/runtime-config-wal.html#GUC-WAL-LEVEL) is set to `replica`.
* Logical replication of
  [sequence values](../../server-administration/logical-replication/logical-replication-sequences.md "29.7. Replicating Sequences").
* Support for “read-your-writes” consistency on standbys via
  the new [WAIT](../../reference/sql-commands/sql-wait.md "WAIT") command.
* [Parallel autovacuum of table indexes](https://www.postgresql.org/docs/19/runtime-config-vacuum.html#GUC-AUTOVACUUM-MAX-PARALLEL-WORKERS)
  and
  [autovacuum prioritization](https://www.postgresql.org/docs/19/routine-vacuuming.html#AUTOVACUUM-PRIORITY "24.1.6.1. Autovacuum Prioritization")
  through a new scoring system.

The above items and other new features of
PostgreSQL 19 are explained in more detail
in the sections below.

<a id="RELEASE-19-MIGRATION"></a>

### E.1.2. Migration to Version 19 [#](#e.1.2.-migration-to-version-19)

A dump/restore using [pg_dumpall](../../reference/reference-client/app-pg-dumpall.md "pg_dumpall") or use of
[pg_upgrade](../../reference/reference-server/pgupgrade.md "pg_upgrade") or logical replication is required for
those wishing to migrate data from any previous release. See [Section 18.6](../../server-administration/runtime/upgrading.md "18.6. Upgrading a PostgreSQL Cluster") for general information on migrating to new
major releases.

Version 19 contains a number of changes that may affect compatibility
with previous releases. Observe the following incompatibilities:

* Add server variable [`password_expiration_warning_threshold`](https://www.postgresql.org/docs/19/runtime-config-connection.html#GUC-PASSWORD-EXPIRATION-WARNING-THRESHOLD)
  to warn about password expiration (Gilles Darold, Nathan Bossart)
  [§](https://postgr.es/c/1d92e0c2c)

  The default warning period is seven days.
* Issue a warning after successful MD5 password authentication
  (Nathan Bossart)
  [§](https://postgr.es/c/bc60ee860)

  The warning can be disabled via server variable [`md5_password_warnings`](https://www.postgresql.org/docs/19/runtime-config-connection.html#GUC-MD5-PASSWORD-WARNINGS).
  MD5 passwords were marked as deprecated in
  PostgreSQL 18.
* Remove RADIUS support (Thomas Munro)
  [§](https://postgr.es/c/a1643d40b)

  PostgreSQL only supported
  RADIUS over UDP, which is
  unfixably insecure.
* Force [`standard_conforming_strings`](https://www.postgresql.org/docs/19/runtime-config-compatible.html#GUC-STANDARD-CONFORMING-STRINGS)
  to always be `on` in the database server (Tom Lane)
  [§](https://postgr.es/c/457620845)

  Dumps created using
  pre-PostgreSQL 19 versions of [pg_dump](../../reference/reference-client/app-pgdump.md "pg_dump")
  or [pg_dumpall](../../reference/reference-client/app-pg-dumpall.md "pg_dumpall"),
  and using `standard_conforming_strings = off`,
  will not properly load into PostgreSQL
  19 and later servers. Users should create dumps using
  PostgreSQL 19 or later versions of
  these applications, or use `standard_conforming_strings =
  on`.

  Client applications still support operations with servers
  having `standard_conforming_strings = off`,
  for compatibility with old servers. The server variable
  `escape_string_warning` has been removed as
  unnecessary.
* Disallow carriage returns and line feeds in database, role, and
  tablespace names (Mahendra Singh Thalor)
  [§](https://postgr.es/c/b380a56a3)

  [pg_upgrade](../../reference/reference-server/pgupgrade.md "pg_upgrade")
  will also disallow upgrading of clusters that use such names.
  This was changed to avoid security problems.
* Change the default index opclasses for [`inet`](../../the-sql-language/datatype/datatype-net-types.md "8.9. Network Address Types") and [`cidr`](../../the-sql-language/datatype/datatype-net-types.md "8.9. Network Address Types") data types
  from [btree_gist](../contrib/btree-gist.md "F.8. btree_gist — GiST operator classes with B-tree behavior") to [GiST](../../internals/indextypes/gist.md "65.2. GiST Indexes")
  (Tom Lane)
  [§](https://postgr.es/c/b3b0b4571)
  [§](https://postgr.es/c/b352d3d80)

  The [btree_gist](../contrib/btree-gist.md "F.8. btree_gist — GiST operator classes with B-tree behavior")
  `inet`/`cidr` opclasses are broken
  because they can exclude rows that should be returned. [pg_upgrade](../../reference/reference-server/pgupgrade.md "pg_upgrade")
  will disallow upgrading of clusters with [btree_gist](../contrib/btree-gist.md "F.8. btree_gist — GiST operator classes with B-tree behavior")
  `inet`/`cidr` indexes.
* Disallow system columns from being used in [`COPY FROM ... WHERE`](../../reference/sql-commands/sql-copy.md "COPY")
  (Tom Lane)
  [§](https://postgr.es/c/21c69dc73)

  The values of such columns were not well-defined.
* Change a [`json_array()`](../../the-sql-language/functions/functions-json.md "9.17. JSON Functions and Operators")
  call which returns no rows to return an empty JSON
  array (Richard Guo)
  [§](https://postgr.es/c/8d829f5a0)

  This previously returned `NULL`.
* Cause transactions to pass their `READ ONLY`
  and `DEFERRABLE` status to [postgres_fdw](../contrib/postgres-fdw.md "F.40. postgres_fdw — access data stored in external PostgreSQL servers") sessions (Etsuro Fujita)
  [§](https://postgr.es/c/de28140de)

  This means `READ ONLY` transactions can no longer
  modify rows processed by [postgres_fdw](../contrib/postgres-fdw.md "F.40. postgres_fdw — access data stored in external PostgreSQL servers") sessions.
* Change default of [`max_locks_per_transaction`](https://www.postgresql.org/docs/19/runtime-config-locks.html#GUC-MAX-LOCKS-PER-TRANSACTION)
  from 64 to 128 (Heikki Linnakangas)
  [§](https://postgr.es/c/79534f906)

  Lock size allocation has changed, so effectively settings must now
  be doubled to match their capacity in previous releases.
* Remove server variable `io_workers` (Thomas Munro)
  [§](https://postgr.es/c/d1c01b79d)

  This has been replaced by four new variables; see [Section E.1.3.1.2](https://www.postgresql.org/docs/19/release-19.html#RELEASE-19-PERFORMANCE "E.1.3.1.2. General Performance").
* Change [JIT](../../server-administration/jit/README.md "Chapter 30. Just-in-Time Compilation (JIT)") to be
  disabled by default (Jelte Fennema-Nio)
  [§](https://postgr.es/c/7f8c88c2b)

  Previously JIT was enabled by default,
  and activated based on optimizer costs, but this costing has
  been determined to be unreliable. This change requires sites
  that are doing many large analytical queries to manually enable
  JIT.
* Change [parallel vacuum](https://www.postgresql.org/docs/19/routine-vacuuming.html#PARALLEL-VACUUM "24.1.7. Parallel Vacuum")
  leaders and workers to share the cost-based vacuum delay limit
  (Bharath Rupireddy)
  [§](https://postgr.es/c/8628df889)

  Previously each worker process slept based only on
  the cost it incurred itself, so a parallel vacuum
  could consume several times the budget set by [`vacuum_cost_limit`](https://www.postgresql.org/docs/19/runtime-config-vacuum.html#GUC-VACUUM-COST-LIMIT).
  With this change, [`VACUUM`](../../reference/sql-commands/sql-vacuum.md "VACUUM") with parallel
  workers and cost-based delay enabled might run slower than in
  previous releases.
* Rename column `sync_error_count`
  to `sync_table_error_count`
  in system view [`pg_stat_subscription_stats`](https://www.postgresql.org/docs/19/monitoring-stats.html#PG-STAT-SUBSCRIPTION-STATS "Table 27.20. pg_stat_subscription_stats View")
  (Vignesh C)
  [§](https://postgr.es/c/3edaf29fa)

  This is necessary since sequence errors are now tracked separately.
* Rename wait event *type*
  `BUFFERPIN` to `BUFFER`
  and rename wait event `BufferPin` to
  `BufferCleanup` (Andres Freund)
  [§](https://postgr.es/c/6c5c393b7)
* Remove wait event `BufferContent` and add
  more precise wait events `BufferShared`,
  `BufferShareExclusive`, and
  `BufferExclusive` (Andres Freund)
  [§](https://postgr.es/c/fcb9c977a)
* Change index access method handlers to use a static [`IndexAmRoutines`](../../internals/indexam/README.md "Chapter 63. Index Access Method Interface Definition")
  structure, rather than dynamically allocated ones (Matthias van
  de Meent)
  [§](https://postgr.es/c/bc6374cd7)
* Remove optimizer hook get_relation_info_hook and add better-placed
  hook build_simple_rel_hook (Robert Haas)
  [§](https://postgr.es/c/91f33a2ae)
* Change [psql](../../reference/reference-client/app-psql.md "psql")'s
  `\crosstabview` command to honor the `\pset
  null` setting (Chao Li)
  [§](https://postgr.es/c/4df5fe383)
* Change [full text search](../../the-sql-language/textsearch/README.md "Chapter 12. Full Text Search") and
  [pg_trgm](../contrib/pgtrgm.md "F.37. pg_trgm — support for similarity of text using trigram matching") to use the
  database's locale provider for character classification when parsing
  text (Jeff Davis)
  [§](https://postgr.es/c/e113f9c102b)

  Previously, characters were classified using libc,
  regardless of the locale provider. In databases with a
  locale provider other than libc (e.g., `ICU`,
  `builtin`) and where the locale configured
  through that locale provider behaves differently from the
  `LC_CTYPE` setting configured for the database,
  particularly a LC_CTYPE of `C`, the output
  of some full text search and pg_trgm
  functions could change. When upgrading such databases using [pg_upgrade](../../reference/reference-server/pgupgrade.md "pg_upgrade"),
  it is recommended to reindex all indexes which use full text search
  and pg_trgm after the upgrade, and to
  recompute any stored `tsvector` values.
* Change how [fuzzystrmatch](../contrib/fuzzystrmatch.md "F.16. fuzzystrmatch — determine string similarities and distance") functions handle
  non-ASCII characters (Peter Eisentraut, Jeff
  Davis)
  [§](https://postgr.es/c/e39ece034)
  [§](https://postgr.es/c/b96a9fd76f3)

  `dmetaphone()` and
  `dmetaphone_alt()` now upper-case their input
  using the database's default collation rather than always using libc,
  and `soundex()`, `metaphone()`,
  and `difference()`
  now treat only ASCII
  letters as letters. When upgrading with [pg_upgrade](../../reference/reference-server/pgupgrade.md "pg_upgrade"),
  it is recommended to reindex any indexes that use these functions
  after the upgrade.
* Remove `MULE_INTERNAL` encoding (Thomas Munro)
  [§](https://postgr.es/c/77645d44e)

  This encoding was complex and rarely used. Databases using it will
  need to be dumped and restored with a different encoding.

<a id="RELEASE-19-CHANGES"></a>

### E.1.3. Changes [#](#e.1.3.-changes)

Below you will find a detailed account of the changes between
PostgreSQL 19 and the previous major
release.

<a id="RELEASE-19-SERVER"></a>

#### E.1.3.1. Server [#](#e.1.3.1.-server)

<a id="RELEASE-19-OPTIMIZER"></a>

##### E.1.3.1.1. Optimizer [#](https://www.postgresql.org/docs/19/release-19.html#RELEASE-19-OPTIMIZER)

* Allow `NOT IN` clauses to be converted to more
  efficient `ANTI JOIN`s when NULLs are not present
  (Richard Guo)
  [§](https://postgr.es/c/383eb21eb)
* Allow more `LEFT JOIN`s to be converted to
  `ANTI JOIN`s (Tender Wang, Richard Guo)
  [§](https://postgr.es/c/cf74558fe)
* Allow use of Memoize for `ANTI JOIN`s with unique
  inner sides (Richard Guo)
  [§](https://postgr.es/c/0da29e4cb)
* Allow some aggregate processing to be performed before joins
  (Richard Guo, Antonin Houska)
  [§](https://postgr.es/c/8e1185910)
  [§](https://postgr.es/c/bd94845e8)
  [§](https://postgr.es/c/3a08a2a8b)

  This can reduce the number of rows needed to be processed.
* Improve hash join's handling of tuples with `NULL`
  join keys (Tom Lane)
  [§](https://postgr.es/c/1811f1af9)
* Improve the planning of semijoins (Richard Guo)
  [§](https://postgr.es/c/24225ad9a)
* Allow Append and MergeAppend to consider explicit incremental sorts
  (Richard Guo)
  [§](https://postgr.es/c/55a780e94)
* Convert [`IS
  [NOT] DISTINCT FROM NULL`](https://www.postgresql.org/docs/19/functions-comparison.html#FUNCTIONS-COMPARISON-PRED-TABLE "Table 9.2. Comparison Predicates") to `IS [NOT]
  NULL` during constant folding (Richard Guo)
  [§](https://postgr.es/c/f41ab5157)

  The latter form is more easily optimized.
* Simplify [`IS [NOT]
  DISTINCT FROM`](https://www.postgresql.org/docs/19/functions-comparison.html#FUNCTIONS-COMPARISON-PRED-TABLE "Table 9.2. Comparison Predicates") to equality/inequality operators
  when inputs are proven non-nullable (Richard Guo)
  [§](https://postgr.es/c/0a3796125)
* Perform earlier constant folding of *`var`*
  `IS [NOT] NULL` in the optimizer (Richard Guo)
  [§](https://postgr.es/c/e2debb643)

  This allows for later optimizations.
* Simplify [`COALESCE()`](https://www.postgresql.org/docs/19/functions-conditional.html#FUNCTIONS-COALESCE-NVL-IFNULL "9.19.2. COALESCE")
  and `ROW(...) IS [NOT] NULL` to avoid evaluating
  unnecessary arguments (Richard Guo)
  [§](https://postgr.es/c/10c4fe074)
  [§](https://postgr.es/c/cb7b7ec7a)
* Simplify `IS [NOT] TRUE/FALSE/UNKNOWN` to
  plain boolean expressions when the input is proven non-nullable
  (Richard Guo)
  [§](https://postgr.es/c/0aaf0de7f)
* Speed up join selectivity computations for large optimizer
  statistics targets (Ilia Evdokimov, David Geier)
  [§](https://postgr.es/c/057012b20)
* Add proper optimizer statistics for functions returning boolean
  values (Tom Lane)
  [§](https://postgr.es/c/1eccb9315)
* Allow [extended
  statistics](../../reference/sql-commands/sql-createstatistics.md "CREATE STATISTICS") on virtual generated columns (Yugo Nagata)
  [§](https://postgr.es/c/f7f4052a4)
* Allow function [`pg_restore_extended_stats()`](https://www.postgresql.org/docs/19/functions-admin.html#FUNCTIONS-ADMIN-STATSMOD "Table 9.106. Database Object Statistics Manipulation Functions")
  to restore optimizer extended statistics (Corey Huinker, Michael
  Paquier, Chao Li)
  [§](https://postgr.es/c/0e80f3f88)
  [§](https://postgr.es/c/302879bd6)
  [§](https://postgr.es/c/efbebb4e8)
  [§](https://postgr.es/c/ba97bf9cb)
* Add function [`pg_clear_extended_stats()`](https://www.postgresql.org/docs/19/functions-admin.html#FUNCTIONS-ADMIN-STATSMOD "Table 9.106. Database Object Statistics Manipulation Functions")
  to remove extended statistics (Corey Huinker, Michael Paquier)
  [§](https://postgr.es/c/d756fa101)
* Adjust the optimizer to consider startup costs of partial paths
  (Robert Haas, Tomas Vondra)
  [§](https://postgr.es/c/8300d3ad4)
* Allow negative values of [`pg_aggregate`](../../internals/catalogs/catalog-pg-aggregate.md "52.2. pg_aggregate").[`aggtransspace`](../../internals/catalogs/catalog-pg-aggregate.md "52.2. pg_aggregate")
  to indicate unbounded memory usage (Richard Guo)
  [§](https://postgr.es/c/185e30426)

  This information is used by the optimizer in planning memory usage.

<a id="RELEASE-19-PERFORMANCE"></a>

##### E.1.3.1.2. General Performance [#](https://www.postgresql.org/docs/19/release-19.html#RELEASE-19-PERFORMANCE)

* Improve performance of foreign key constraint checks (Junwang Zhao,
  Amit Langote, Chao Li)
  [§](https://postgr.es/c/2da86c1ef)
  [§](https://postgr.es/c/e484b0eea)
* Improve [asynchronous I/O](https://www.postgresql.org/docs/19/runtime-config-resource.html#GUC-IO-METHOD)
  read-ahead scheduling for large requests (Andres Freund)
  [§](https://postgr.es/c/a9ee66881)
  [§](https://postgr.es/c/8ca147d58)
  [§](https://postgr.es/c/f63ca3379)
* Allow [`io_method`](https://www.postgresql.org/docs/19/runtime-config-resource.html#GUC-IO-METHOD)
  method `worker` to automatically control needed
  background workers (Thomas Munro)
  [§](https://postgr.es/c/d1c01b79d)

  The new server variables are [`io_min_workers`](https://www.postgresql.org/docs/19/runtime-config-resource.html#GUC-IO-MIN-WORKERS),
  [`io_max_workers`](https://www.postgresql.org/docs/19/runtime-config-resource.html#GUC-IO-MAX-WORKERS),
  [`io_worker_idle_timeout`](https://www.postgresql.org/docs/19/runtime-config-resource.html#GUC-IO-WORKER-IDLE-TIMEOUT),
  and [`io_worker_launch_interval`](https://www.postgresql.org/docs/19/runtime-config-resource.html#GUC-IO-WORKER-LAUNCH-INTERVAL).
* Allow query table scans to mark pages as all-visible in the
  [visibility map](https://www.postgresql.org/docs/19/routine-vacuuming.html#VACUUM-FOR-VISIBILITY-MAP "24.1.4. Updating the Visibility Map")
  (Melanie Plageman)
  [§](https://postgr.es/c/b46e1e54d)

  Previously only [`VACUUM`](../../reference/sql-commands/sql-vacuum.md "VACUUM") and [`COPY ... FREEZE`](../../reference/sql-commands/sql-copy.md "COPY")
  could do this.
* Allow [autovacuum](https://www.postgresql.org/docs/19/routine-vacuuming.html#AUTOVACUUM "24.1.6. The Autovacuum Daemon") to use [`parallel
  autovacuum workers`](https://www.postgresql.org/docs/19/sql-createtable.html#RELOPTION-AUTOVACUUM-PARALLEL-WORKERS) (Daniil Davydov)
  [§](https://postgr.es/c/1ff3180ca)
  [§](https://postgr.es/c/2a3d2f9f6)

  The maximum number of workers
  is controlled by server variable [`autovacuum_max_parallel_workers`](https://www.postgresql.org/docs/19/runtime-config-vacuum.html#GUC-AUTOVACUUM-MAX-PARALLEL-WORKERS)
  and per-table storage parameter
  `autovacuum_parallel_workers`.
* Allow [`TID`](../../the-sql-language/datatype/datatype-oid.md "8.19. Object Identifier Types") Range
  Scans to be parallelized (Cary Huang, David Rowley)
  [§](https://postgr.es/c/0ca3b1697)
* Improve [`COPY
  FROM`](../../reference/sql-commands/sql-copy.md "COPY") performance for text and
  CSV input using SIMD CPU
  instructions (Nazir Bilal Yavuz, Shinya Kato)
  [§](https://postgr.es/c/e0a3a3fd5)
* Improve [`NOTIFY`](../../reference/sql-commands/sql-notify.md "NOTIFY")
  to only wake up backends that are listening to specified
  notifications (Joel Jacobson)
  [§](https://postgr.es/c/282b1cde9)

  Previously most backends were woken by [`NOTIFY`](../../reference/sql-commands/sql-notify.md "NOTIFY").
* Change [`wal_compression`](https://www.postgresql.org/docs/19/runtime-config-wal.html#GUC-WAL-COMPRESSION)
  equals `on` to use the best WAL compression
  method available (wenhui qiu)
  [§](https://postgr.es/c/5838806ce)

  Previously this always used `pglz`.
* Change the default [TOAST](../../internals/storage/storage-toast.md "66.2. TOAST")
  compression method from `pglz` to the more
  efficient `lz4` (Euler Taveira)
  [§](https://postgr.es/c/34dfca293)

  This is done by changing the default for server variable [`default_toast_compression`](https://www.postgresql.org/docs/19/runtime-config-client.html#GUC-DEFAULT-TOAST-COMPRESSION).
* Improve performance of internal row deformation (David Rowley)
  [§](https://postgr.es/c/c456e3911)
* Improve performance of repeated UTF-8
  case-folding operations (Andreas Karlsson)
  [§](https://postgr.es/c/c4ff35f10)
* Improve performance of hash index bulk-deletion and [`GIN`](../../internals/indextypes/gin.md "65.4. GIN Indexes") index vacuuming using
  streaming reads (Xuneng Zhou)
  [§](https://postgr.es/c/bfa3c4f10)
  [§](https://postgr.es/c/6c228755a)
* Improve sort performance using radix sort (John Naylor)
  [§](https://postgr.es/c/ef3c3cf6d)
* Improve timing performance measurements (Lukas Fittl, Andres
  Freund, David Geier)
  [§](https://postgr.es/c/294520c44)
  [§](https://postgr.es/c/16fca4825)

  This benefits [`EXPLAIN
  (ANALYZE, TIMING)`](../../reference/sql-commands/sql-explain.md "EXPLAIN") and [pg_test_timing](../../reference/reference-server/pgtesttiming.md "pg_test_timing"),
  and is controlled via server variable [`timing_clock_source`](https://www.postgresql.org/docs/19/runtime-config-resource.html#GUC-TIMING-CLOCK-SOURCE).
* Optimize [plpgsql](../../server-programming/plpgsql/README.md "Chapter 41. PL/pgSQL — SQL Procedural Language")
  syntax `SELECT simple-expression INTO`
  *`var`* (Tom Lane)
  [§](https://postgr.es/c/ce8d5fe0e)

<a id="RELEASE-19-SYSTEM-VIEWS"></a>

##### E.1.3.1.3. System Views [#](https://www.postgresql.org/docs/19/release-19.html#RELEASE-19-SYSTEM-VIEWS)

* Add system view [`pg_stat_lock`](https://www.postgresql.org/docs/19/monitoring-stats.html#PG-STAT-LOCK-VIEW "Table 27.25. pg_stat_lock View")
  and function [`pg_stat_get_lock()`](https://www.postgresql.org/docs/19/monitoring-stats.html#MONITORING-PG-STAT-LOCK-VIEW "27.2.15. pg_stat_lock")
  to report per-lock-type statistics (Bertrand Drouvot)
  [§](https://postgr.es/c/4019f725f)
* Add system view [`pg_stat_recovery`](https://www.postgresql.org/docs/19/monitoring-stats.html#PG-STAT-RECOVERY-VIEW "Table 27.17. pg_stat_recovery View")
  to report recovery status (Xuneng Zhou, Shinya Kato)
  [§](https://postgr.es/c/01d485b14)
  [§](https://postgr.es/c/2d4ead6f4)
* Add system view [`pg_stat_progress_repack`](https://www.postgresql.org/docs/19/progress-reporting.html#PG-STAT-PROGRESS-REPACK-VIEW "Table 27.48. pg_stat_progress_repack View")
  to report the progress of `REPACK`,
  `CLUSTER`, and `VACUUM FULL`
  (Álvaro Herrera)
  [§](https://postgr.es/c/ac58465e0)
* Add system view [`pg_stat_autovacuum_scores`](https://www.postgresql.org/docs/19/monitoring-stats.html#PG-STAT-AUTOVACUUM-SCORES-VIEW "Table 27.32. pg_stat_autovacuum_scores View")
  to report per-table [autovacuum](https://www.postgresql.org/docs/19/routine-vacuuming.html#AUTOVACUUM "24.1.6. The Autovacuum Daemon")
  details (Sami Imseih)
  [§](https://postgr.es/c/87f61f0c8)
* Add vacuum initiation details to system view [`pg_stat_progress_vacuum`](https://www.postgresql.org/docs/19/progress-reporting.html#PG-STAT-PROGRESS-VACUUM-VIEW "Table 27.50. pg_stat_progress_vacuum View")
  (Shinya Kato)
  [§](https://postgr.es/c/0d7895206)

  The new `started_by` column reports
  the initiator of the vacuum, and `mode`
  indicates its aggressiveness.
* Add analyze initiation details to system view [`pg_stat_progress_analyze`](https://www.postgresql.org/docs/19/progress-reporting.html#PG-STAT-PROGRESS-ANALYZE-VIEW "Table 27.41. pg_stat_progress_analyze View")
  (Shinya Kato)
  [§](https://postgr.es/c/ab40db385)

  The new `started_by` column reports the
  initiator of the analyze.
* Add system view [`pg_dsm_registry_allocations`](../../internals/views/view-pg-dsm-registry-allocations.md "53.8. pg_dsm_registry_allocations")
  to report [dynamic
  shared memory](https://www.postgresql.org/docs/19/runtime-config-resource.html#GUC-DYNAMIC-SHARED-MEMORY-TYPE) details (Florents Tselai, Nathan Bossart)
  [§](https://postgr.es/c/167ed8082)
  [§](https://postgr.es/c/f894acb24)
* Add `mem_exceeded_count`
  column to system view [`pg_stat_replication_slots`](https://www.postgresql.org/docs/19/monitoring-stats.html#PG-STAT-REPLICATION-SLOTS-VIEW "Table 27.15. pg_stat_replication_slots View")
  (Bertrand Drouvot)
  [§](https://postgr.es/c/d3b6183dd)

  This reports the number of times that [`logical_decoding_work_mem`](https://www.postgresql.org/docs/19/runtime-config-resource.html#GUC-LOGICAL-DECODING-WORK-MEM)
  was exceeded.
* Add slot synchronization skip information to [`pg_stat_replication_slots`](https://www.postgresql.org/docs/19/monitoring-stats.html#PG-STAT-REPLICATION-SLOTS-VIEW "Table 27.15. pg_stat_replication_slots View")
  and [`pg_replication_slots`](../../internals/views/view-pg-replication-slots.md "53.22. pg_replication_slots")
  (Shlok Kyal)
  [§](https://postgr.es/c/76b78721c)
  [§](https://postgr.es/c/e68b6adad)
  [§](https://postgr.es/c/5db6a344a)

  The new columns are `slotsync_skip_count`,
  `slotsync_last_skip`, and
  `slotsync_skip_reason`.
* Add `update_deleted`
  column to system view [`pg_stat_subscription_stats`](https://www.postgresql.org/docs/19/monitoring-stats.html#MONITORING-PG-STAT-SUBSCRIPTION-STATS "27.2.10. pg_stat_subscription_stats")
  (Zhijie Hou)
  [§](https://postgr.es/c/fd5a1a0c3)

  This reports the number of rows where updates were ignored
  due to concurrent deletes. This requires the subscriber have
  `retain_dead_tuples` enabled.
* Add `sync_seq_error_count`
  column to system view [`pg_stat_subscription_stats`](https://www.postgresql.org/docs/19/monitoring-stats.html#PG-STAT-SUBSCRIPTION-STATS "Table 27.20. pg_stat_subscription_stats View")
  to report sequence synchronization errors (Vignesh C)
  [§](https://postgr.es/c/f6a4c498d)
  [§](https://postgr.es/c/3edaf29fa)
* Add `stats_reset`
  column to system views [`pg_stat_all_tables`](https://www.postgresql.org/docs/19/monitoring-stats.html#PG-STAT-ALL-TABLES-VIEW "Table 27.31. pg_stat_all_tables View"),
  [`pg_stat_all_indexes`](https://www.postgresql.org/docs/19/monitoring-stats.html#PG-STAT-ALL-INDEXES-VIEW "Table 27.33. pg_stat_all_indexes View"),
  and [`pg_statio_all_sequences`](https://www.postgresql.org/docs/19/monitoring-stats.html#PG-STATIO-ALL-SEQUENCES-VIEW "Table 27.36. pg_statio_all_sequences View")
  (Bertrand Drouvot, Sami Imseih, Shihao Zhong)
  [§](https://postgr.es/c/a5b543258)

  It also appears in the `sys` and
  `user` view variants.
* Add `stats_reset`
  column to system views [`pg_stat_user_functions`](https://www.postgresql.org/docs/19/monitoring-stats.html#PG-STAT-USER-FUNCTIONS-VIEW "Table 27.37. pg_stat_user_functions View")
  and [`pg_stat_database_conflicts`](https://www.postgresql.org/docs/19/monitoring-stats.html#PG-STAT-DATABASE-CONFLICTS-VIEW "Table 27.30. pg_stat_database_conflicts View")
  (Bertrand Drouvot, Shihao Zhong)
  [§](https://postgr.es/c/b71bae41a)
  [§](https://postgr.es/c/8fe315f18)
* Add `location`
  column to system views [`pg_available_extensions`](../../internals/views/view-pg-available-extensions.md "53.3. pg_available_extensions")
  and [`pg_available_extension_versions`](../../internals/views/view-pg-available-extension-versions.md "53.4. pg_available_extension_versions")
  to report the file system directory of extensions (Matheus
  Alcantara)
  [§](https://postgr.es/c/f3c9e341c)
* Add `backup_type`
  column to system view [`pg_stat_progress_basebackup`](https://www.postgresql.org/docs/19/progress-reporting.html#PG-STAT-PROGRESS-BASEBACKUP-VIEW "Table 27.52. pg_stat_progress_basebackup View")
  to report the type of backup (Shinya Kato)
  [§](https://postgr.es/c/deb674454)

  Possible values are `full` or
  `incremental`.
* Add `connecting` value to system view column [`pg_stat_wal_receiver`](https://www.postgresql.org/docs/19/monitoring-stats.html#PG-STAT-WAL-RECEIVER-VIEW "Table 27.16. pg_stat_wal_receiver View").[`status`](https://www.postgresql.org/docs/19/monitoring-stats.html#PG-STAT-WAL-RECEIVER-VIEW "Table 27.16. pg_stat_wal_receiver View")
  (Xuneng Zhou)
  [§](https://postgr.es/c/a36164e74)
* Add reporting of the bytes written to WAL
  for full page images (Shinya Kato)
  [§](https://postgr.es/c/f9a09aa29)

  This is accessible via system view [`pg_stat_wal`](https://www.postgresql.org/docs/19/monitoring-stats.html#PG-STAT-WAL-VIEW "Table 27.28. pg_stat_wal View")
  and function [`pg_stat_get_backend_wal()`](https://www.postgresql.org/docs/19/monitoring-stats.html#PG-STAT-GET-BACKEND-WAL).
* Add columns to system views [`pg_stats`](../../internals/views/view-pg-stats.md "53.31. pg_stats"),
  [`pg_stats_ext`](../../internals/views/view-pg-stats-ext.md "53.32. pg_stats_ext"),
  and [`pg_stats_ext_exprs`](../../internals/views/view-pg-stats-ext-exprs.md "53.33. pg_stats_ext_exprs")
  (Corey Huinker)
  [§](https://postgr.es/c/3b88e50d6)

  Adds table `OID` and attribute number columns to [`pg_stats`](../../internals/views/view-pg-stats.md "53.31. pg_stats"),
  and table `OID` and statistics object `OID`
  columns to the other two.
* Add information about range type [extended
  statistics](../../reference/sql-commands/sql-createstatistics.md "CREATE STATISTICS") to system view [`pg_stats_ext_exprs`](../../internals/views/view-pg-stats-ext-exprs.md "53.33. pg_stats_ext_exprs")
  (Corey Huinker, Michael Paquier)
  [§](https://postgr.es/c/307447e6d)

<a id="RELEASE-19-MONITORING"></a>

##### E.1.3.1.4. Monitoring [#](https://www.postgresql.org/docs/19/release-19.html#RELEASE-19-MONITORING)

* Allow [`log_min_messages`](https://www.postgresql.org/docs/19/runtime-config-logging.html#GUC-LOG-MIN-MESSAGES)
  log levels to be specified by process type (Euler Taveira)
  [§](https://postgr.es/c/38e0190ce)

  The new format is
  *`type`*:*`level`*.
  A value without a colon controls all process types, allowing
  backward compatibility.
* Add server variable [`log_autoanalyze_min_duration`](https://www.postgresql.org/docs/19/runtime-config-logging.html#GUC-LOG-AUTOANALYZE-MIN-DURATION)
  to log long-running analyze operations by [autovacuum](https://www.postgresql.org/docs/19/routine-vacuuming.html#AUTOVACUUM "24.1.6. The Autovacuum Daemon") operations (Shinya Kato)
  [§](https://postgr.es/c/dd3ae3783)

  Server variable [`log_autovacuum_min_duration`](https://www.postgresql.org/docs/19/runtime-config-logging.html#GUC-LOG-AUTOVACUUM-MIN-DURATION)
  now only controls logging of vacuum operations by autovacuum.
* Enable server variable [`log_lock_waits`](https://www.postgresql.org/docs/19/runtime-config-logging.html#GUC-LOG-LOCK-WAITS)
  by default (Laurenz Albe)
  [§](https://postgr.es/c/2aac62be8)
* Add server variable [`debug_print_raw_parse`](https://www.postgresql.org/docs/19/runtime-config-logging.html#GUC-DEBUG-PRINT-RAW-PARSE)
  to log raw parse trees (Chao Li)
  [§](https://postgr.es/c/06473f5a3)

  This is also enabled when the server is started with debug level
  three and higher.
* Make messages coming from remote servers appear in the server
  logs in the same format as local server messages (Vignesh C)
  [§](https://postgr.es/c/112faf137)

  These include replication, [postgres_fdw](../contrib/postgres-fdw.md "F.40. postgres_fdw — access data stored in external PostgreSQL servers"), and
  [dblink](../contrib/dblink.md "F.11. dblink — connect to other PostgreSQL databases") servers.
* Add reporting of WAL [full-page write](https://www.postgresql.org/docs/19/runtime-config-wal.html#GUC-FULL-PAGE-WRITES) bytes to
  [`VACUUM`](../../reference/sql-commands/sql-vacuum.md "VACUUM") and
  [`ANALYZE`](../../reference/sql-commands/sql-analyze.md "ANALYZE")
  logging (Shinya Kato)
  [§](https://postgr.es/c/ad25744f4)
* Add IO wait events for [`COPY
  FROM/TO`](../../reference/sql-commands/sql-copy.md "COPY") on a pipe, file, or program (Nikolay
  Samokhvalov)
  [§](https://postgr.es/c/e05a24c2d)
* Add wait events for [commit_delay](https://www.postgresql.org/docs/19/runtime-config-wal.html#GUC-COMMIT-DELAY)
  and for WAL write and flush [LSN](../../server-administration/wal/wal-internals.md "28.6. WAL Internals")s (Xuneng Zhou)
  [§](https://postgr.es/c/7a39f43d8)
  [§](https://postgr.es/c/3cb5808bd)
* Have [`pg_get_sequence_data()`](https://www.postgresql.org/docs/19/functions-sequence.html#FUNC-PG-GET-SEQUENCE-DATA)
  return the sequence page [LSN](../../server-administration/wal/wal-internals.md "28.6. WAL Internals") (Vignesh C)
  [§](https://postgr.es/c/b93172ca5)
* Add function [`pg_get_multixact_stats()`](https://www.postgresql.org/docs/19/functions-info.html#FUNCTIONS-INFO-SNAPSHOT "9.28.8. Transaction ID and Snapshot Information Functions")
  to report [multixact](https://www.postgresql.org/docs/19/routine-vacuuming.html#VACUUM-FOR-MULTIXACT-WRAPAROUND "24.1.5.1. Multixacts and Wraparound") activity
  (Naga Appani)
  [§](https://postgr.es/c/97b101776)
* Issue warnings when the [wraparound](https://www.postgresql.org/docs/19/routine-vacuuming.html#VACUUM-FOR-WRAPAROUND "24.1.5. Preventing Transaction ID Wraparound Failures") of transaction
  IDs or multixacts is less than 100 million away (Nathan Bossart)
  [§](https://postgr.es/c/48f11bfa0)

  The previous warning was 40 million. Warnings are issued to
  clients and in the server log.

<a id="RELEASE-19-SERVER-CONFIG"></a>

##### E.1.3.1.5. Server Configuration [#](https://www.postgresql.org/docs/19/release-19.html#RELEASE-19-SERVER-CONFIG)

* Add scoring system to control the order that tables are processed
  by [autovacuum](https://www.postgresql.org/docs/19/routine-vacuuming.html#AUTOVACUUM "24.1.6. The Autovacuum Daemon") (Nathan Bossart)
  [§](https://postgr.es/c/d7965d65f)

  The new server variables are [`autovacuum_freeze_score_weight`](https://www.postgresql.org/docs/19/runtime-config-vacuum.html#GUC-AUTOVACUUM-FREEZE-SCORE-WEIGHT),
  [`autovacuum_multixact_freeze_score_weight`](https://www.postgresql.org/docs/19/runtime-config-vacuum.html#GUC-AUTOVACUUM-MULTIXACT-FREEZE-SCORE-WEIGHT),
  [`autovacuum_vacuum_score_weight`](https://www.postgresql.org/docs/19/runtime-config-vacuum.html#GUC-AUTOVACUUM-VACUUM-SCORE-WEIGHT),
  [`autovacuum_vacuum_insert_score_weight`](https://www.postgresql.org/docs/19/runtime-config-vacuum.html#GUC-AUTOVACUUM-VACUUM-INSERT-SCORE-WEIGHT),
  and [`autovacuum_analyze_score_weight`](https://www.postgresql.org/docs/19/runtime-config-vacuum.html#GUC-AUTOVACUUM-ANALYZE-SCORE-WEIGHT).
* Add server-side support for [SNI](https://www.postgresql.org/docs/19/ssl-tcp.html#SSL-SNI "18.9.6. SNI Configuration") (Server Name
  Indication) (Daniel Gustafsson, Jacob Champion)
  [§](https://postgr.es/c/4f433025f)

  New configuration file [`PGDATA/pg_hosts.conf`](https://www.postgresql.org/docs/19/runtime-config-file-locations.html#GUC-HOSTS-FILE)
  specifies hostname/key pairs.
* Allow OAuth validators to register custom [`pg_hba.conf`](../../server-administration/client-authentication/auth-pg-hba-conf.md "20.1. The pg_hba.conf File")
  authentication options (Jacob Champion, Zsolt Parragi)
  [§](https://postgr.es/c/b977bd308)
* Allow roles [`pg_read_all_data`](https://www.postgresql.org/docs/19/predefined-roles.html#PREDEFINED-ROLE-PG-READ-ALL-DATA)
  and [`pg_write_all_data`](https://www.postgresql.org/docs/19/predefined-roles.html#PREDEFINED-ROLE-PG-READ-ALL-DATA)
  to read/write large objects (Nitin Motiani, Nathan Bossart)
  [§](https://postgr.es/c/d98197602)

  These roles are designed to allow non-super users to run [pg_dump](../../reference/reference-client/app-pgdump.md "pg_dump").
* Allow background workers to be configured to terminate before
  database-level operations (Aya Iwata)
  [§](https://postgr.es/c/f1e251be8)

  This allows database-level operations to complete more quickly
  since blocking background workers can now be terminated.
* Allow [server variables](../../server-administration/runtime-config/config-setting.md "19.1. Setting Parameters")
  that represent lists to be emptied by setting the value to
  `NULL` (Tom Lane)
  [§](https://postgr.es/c/ff4597acd)
* Update [GB18030
  encoding](https://www.postgresql.org/docs/19/multibyte.html#MULTIBYTE-CHARSET-SUPPORTED "23.3.1. Supported Character Sets") from version 2000 to 2022 (Chao Li, Zheng Tao)
  [§](https://postgr.es/c/5334620ee)

  See the commit message for compatibility details.

<a id="RELEASE-19-REPLICATION"></a>

##### E.1.3.1.6. [Streaming Replication and Recovery](https://www.postgresql.org/docs/19/warm-standby.html#STREAMING-REPLICATION "26.2.5. Streaming Replication") [#](https://www.postgresql.org/docs/19/release-19.html#RELEASE-19-REPLICATION)

* Add [`WAIT`](../../reference/sql-commands/sql-wait.md "WAIT")
  command to allow standbys to wait for [LSN](../../server-administration/wal/wal-internals.md "28.6. WAL Internals") values to be
  written, flushed, or replayed (Kartyshov Ivan, Alexander Korotkov,
  Xuneng Zhou)
  [§](https://postgr.es/c/447aae13b)
  [§](https://postgr.es/c/49a181b5d)
* Improve function [`pg_sync_replication_slots()`](https://www.postgresql.org/docs/19/functions-admin.html#PG-SYNC-REPLICATION-SLOTS)
  to wait for replication synchronization completion (Ajin Cherian,
  Zhijie Hou)
  [§](https://postgr.es/c/0d2d4a0ec)

  Previously, certain synchronization failures would not be reported.
* Add server variable [`wal_sender_shutdown_timeout`](https://www.postgresql.org/docs/19/runtime-config-replication.html#GUC-WAL-SENDER-SHUTDOWN-TIMEOUT)
  to limit replica synchronization waits during shutdown (Andrey
  Silitskiy, Hayato Kuroda)
  [§](https://postgr.es/c/a8f45dee9)

  By default, senders still wait forever for synchronization.

<a id="RELEASE-19-LOGICAL"></a>

##### E.1.3.1.7. [Logical Replication](../../server-administration/logical-replication/README.md "Chapter 29. Logical Replication") [#](https://www.postgresql.org/docs/19/release-19.html#RELEASE-19-LOGICAL)

* Allow sequence values stored in subscribers to match the publisher
  (Vignesh C)
  [§](https://postgr.es/c/f0b3573c3)
  [§](https://postgr.es/c/5509055d6)
  [§](https://postgr.es/c/55cefadde)

  This occurs during [`ALTER
  SUBSCRIPTION ... [ADD|SET|REFRESH|DROP]
  PUBLICATION`](../../reference/sql-commands/sql-altersubscription.md "ALTER SUBSCRIPTION"). Function [`pg_get_sequence_data()`](https://www.postgresql.org/docs/19/functions-sequence.html#FUNC-PG-GET-SEQUENCE-DATA)
  allows inspection of sequence synchronization.
* Allow [`CREATE`](../../reference/sql-commands/sql-createpublication.md "CREATE PUBLICATION")/[`ALTER
  PUBLICATION`](../../reference/sql-commands/sql-alterpublication.md "ALTER PUBLICATION") to publish all sequences (Vignesh C,
  Tomas Vondra)
  [§](https://postgr.es/c/96b378497)

  This is enabled with the `ALL SEQUENCES` clause.
* Allow [`ALTER
  SUBSCRIPTION`](../../reference/sql-commands/sql-altersubscription.md "ALTER SUBSCRIPTION") on publications to synchronize
  the existence of sequences on subscribers to match the publisher
  (Vignesh C)
  [§](https://postgr.es/c/f0b3573c3)

  This is enabled with the `REFRESH SEQUENCES`
  clause.
* Allow [`CREATE`](../../reference/sql-commands/sql-createpublication.md "CREATE PUBLICATION")/[`ALTER
  PUBLICATION`](../../reference/sql-commands/sql-alterpublication.md "ALTER PUBLICATION") to exclude some tables (Vignesh C,
  Shlok Kyal)
  [§](https://postgr.es/c/493f8c643)
  [§](https://postgr.es/c/6b0550c45)
  [§](https://postgr.es/c/fd366065e)
  [§](https://postgr.es/c/5984ea868)

  This is controlled with the `EXCEPT` clause,
  and is useful when specifying `ALL TABLES`.
* Add [`CREATE`](../../reference/sql-commands/sql-createsubscription.md "CREATE SUBSCRIPTION")/[`ALTER
  SUBSCRIPTION`](../../reference/sql-commands/sql-altersubscription.md "ALTER SUBSCRIPTION") setting [`retain_dead_tuples`](https://www.postgresql.org/docs/19/sql-createsubscription.html#SQL-CREATESUBSCRIPTION-PARAMS-WITH-RETAIN-DEAD-TUPLES)
  to retain information needed for conflict detection (Zhijie Hou)
  [§](https://postgr.es/c/228c37086)
  [§](https://postgr.es/c/0d48d393d)
  [§](https://postgr.es/c/a850be2fe)

  Also add setting [`max_retention_duration`](https://www.postgresql.org/docs/19/sql-createsubscription.html#SQL-CREATESUBSCRIPTION-PARAMS-WITH-MAX-RETENTION-DURATION)
  to limit `retain_dead_tuples` retention.
* Allow [`CREATE
  SUBSCRIPTION`](../../reference/sql-commands/sql-createsubscription.md "CREATE SUBSCRIPTION") to use [postgres_fdw](../contrib/postgres-fdw.md "F.40. postgres_fdw — access data stored in external PostgreSQL servers")
  foreign data wrapper connection parameters (Jeff Davis)
  [§](https://postgr.es/c/8185bb534)

  The connection parameters are referenced via [`CREATE SUBSCRIPTION
  ... SERVER`](../../reference/sql-commands/sql-createsubscription.md "CREATE SUBSCRIPTION").
* When server variable [`wal_level`](https://www.postgresql.org/docs/19/runtime-config-wal.html#GUC-WAL-LEVEL)
  is `replica`, allow automatic enablement of
  logical replication when needed (Masahiko Sawada)
  [§](https://postgr.es/c/67c20979c)

  New server variable [`effective_wal_level`](https://www.postgresql.org/docs/19/runtime-config-preset.html#GUC-EFFECTIVE-WAL-LEVEL),
  application [pg_controldata](../../reference/reference-server/app-pgcontroldata.md "pg_controldata"),
  and function [`pg_control_checkpoint()`](https://www.postgresql.org/docs/19/functions-info.html#FUNCTIONS-PG-CONTROL-CHECKPOINT "Table 9.90. pg_control_checkpoint Output Columns")
  report the effective WAL level.
* Allow [`wal_receiver_timeout`](https://www.postgresql.org/docs/19/runtime-config-replication.html#GUC-WAL-RECEIVER-TIMEOUT)
  to be set per-subscription and user (Fujii Masao)
  [§](https://postgr.es/c/8a6af3ad0)
  [§](https://postgr.es/c/fb80f388f)

  This allows subscribers to use different [`wal_receiver_timeout`](https://www.postgresql.org/docs/19/runtime-config-replication.html#GUC-WAL-RECEIVER-TIMEOUT)
  values.
* Add optional pid parameter to [`pg_replication_origin_session_setup()`](https://www.postgresql.org/docs/19/functions-admin.html#PG-REPLICATION-ORIGIN-SESSION-SETUP)
  to allow parallelization of SQL-level
  replication solutions (Doruk Yilmaz, Hayato Kuroda)
  [§](https://postgr.es/c/5b148706c)

<a id="RELEASE-19-QUERY"></a>

#### E.1.3.2. Query Commands [#](#e.1.3.2.-query-commands)

* Allow `GROUP BY` to process target list subqueries
  that have expressions referencing non-subquery columns (Tom Lane)
  [§](https://postgr.es/c/415100aa6)

  Also fix a bug in how [`GROUPING()`](https://www.postgresql.org/docs/19/functions-aggregate.html#FUNCTIONS-GROUPING-TABLE "Table 9.67. Grouping Operations")
  handles target list subquery aliases.
* Allow [window
  functions](../../the-sql-language/functions/functions-window.md "9.23. Window Functions") to ignore NULLs with the `IGNORE
  NULLS`/`RESPECT NULLS` clause (Oliver
  Ford, Tatsuo Ishii)
  [§](https://postgr.es/c/25a30bbd4)

  Supported window functions are `lead()`,
  `lag()`, `first_value()`,
  `last_value()`, and
  `nth_value()`.
* Add support for [`INSERT ... ON
  CONFLICT DO SELECT ... RETURNING`](../../reference/sql-commands/sql-insert.md "INSERT") (Andreas Karlsson,
  Marko Tiikkaja, Viktor Holmberg)
  [§](https://postgr.es/c/88327092f)

  This allows conflicting rows to be returned, and optionally locked
  with `FOR UPDATE`/`SHARE`.

<a id="RELEASE-19-UTILITY"></a>

#### E.1.3.3. Utility Commands [#](#e.1.3.3.-utility-commands)

* Add [`REPACK`](../../reference/sql-commands/sql-repack.md "REPACK")
  command which replaces [`VACUUM FULL`](../../reference/sql-commands/sql-vacuum.md "VACUUM") and
  [`CLUSTER`](../../reference/sql-commands/sql-cluster.md "CLUSTER")
  (Antonin Houska)
  [§](https://postgr.es/c/ac58465e0)

  The two former commands did similar things,
  but with confusing names, so unify them as [`REPACK`](../../reference/sql-commands/sql-repack.md "REPACK"). The old
  commands have been retained for compatibility.
* Allow [`REPACK`](../../reference/sql-commands/sql-repack.md "REPACK")
  to rebuild tables without access-exclusive locking (Antonin Houska,
  Mihail Nikalayeu, Álvaro Herrera)
  [§](https://postgr.es/c/28d534e2a)
  [§](https://postgr.es/c/8fb95a8ab)
  [§](https://postgr.es/c/e76d8c749)

  This is enabled via the
  `CONCURRENTLY` option. Server variable [`max_repack_replication_slots`](https://www.postgresql.org/docs/19/runtime-config-replication.html#GUC-MAX-REPACK-REPLICATION-SLOTS)
  was also added.
* Allow [`GRANT`](../../reference/sql-commands/sql-grant.md "GRANT")/[`REVOKE`](../../reference/sql-commands/sql-revoke.md "REVOKE") to specify
  the effective role performing the privileges adjustment (Nathan
  Bossart, Tom Lane)
  [§](https://postgr.es/c/dd1398f13)

  The `GRANTED BY` clause controls this.
* Support forward references in `FOREIGN
  KEY` constraint clauses within [`CREATE SCHEMA`](../../reference/sql-commands/sql-createschema.md "CREATE SCHEMA")
  (Jian He, Tom Lane)
  [§](https://postgr.es/c/404db8f9e)
* Allow [`CHECKPOINT`](../../reference/sql-commands/sql-checkpoint.md "CHECKPOINT")
  to accept a list of options (Christoph Berg)
  [§](https://postgr.es/c/a4f126516)
  [§](https://postgr.es/c/2f698d7f4)
  [§](https://postgr.es/c/8d33fbacb)

  Supported options are `MODE` and
  `FLUSH_UNLOGGED`.
* Add `CONNECTION` clause to [`CREATE FOREIGN DATA
  WRAPPER`](../../reference/sql-commands/sql-createforeigndatawrapper.md "CREATE FOREIGN DATA WRAPPER") to specify a function to be called for
  subscription connection parameters (Jeff Davis, Noriyoshi Shinoda)
  [§](https://postgr.es/c/8185bb534)
  [§](https://postgr.es/c/90630ec42)
* Add `SUPPORT` clause to [`CREATE
  AGGREGATE`](../../reference/sql-commands/sql-createaggregate.md "CREATE AGGREGATE") so extensions can specify support
  functions to optimize aggregate calls (Tom Lane)
  [§](https://postgr.es/c/165aa5040)
* Add memory usage and parallelism reporting to [`VACUUM (VERBOSE)`](../../reference/sql-commands/sql-vacuum.md "VACUUM")
  and [autovacuum](https://www.postgresql.org/docs/19/routine-vacuuming.html#AUTOVACUUM "24.1.6. The Autovacuum Daemon") logs (Tatsuya
  Kawata, Daniil Davydov)
  [§](https://postgr.es/c/736f754ee)
  [§](https://postgr.es/c/adcdbe938)

<a id="RELEASE-19-CONSTRAINTS"></a>

##### E.1.3.3.1. [Constraints](../../the-sql-language/ddl/ddl-constraints.md "5.5. Constraints") [#](https://www.postgresql.org/docs/19/release-19.html#RELEASE-19-CONSTRAINTS)

* Allow [`ALTER TABLE
  ALTER CONSTRAINT ... [NOT] ENFORCED`](../../reference/sql-commands/sql-altertable.md "ALTER TABLE") for
  `CHECK` constraints (Jian He)
  [§](https://postgr.es/c/342051d73)

  Previously enforcement changes were only supported for foreign
  key constraints.
* Allow [`ALTER TABLE
  ... COLUMN SET EXPRESSION`](../../reference/sql-commands/sql-altertable.md "ALTER TABLE") to succeed on virtual
  columns with `CHECK` constraints (Jian He)
  [§](https://postgr.es/c/f80bedd52)

  This was previously prohibited.

<a id="RELEASE-19-COPY"></a>

##### E.1.3.3.2. [COPY](../../reference/sql-commands/sql-copy.md "COPY") [#](https://www.postgresql.org/docs/19/release-19.html#RELEASE-19-COPY)

* Allow multiple headers lines to be skipped by [`COPY FROM`](../../reference/sql-commands/sql-copy.md "COPY") (Shinya
  Kato, Fujii Masao)
  [§](https://postgr.es/c/bc2f348e8)

  Previously only a single header line could be skipped.
* Allow [`COPY FROM`](../../reference/sql-commands/sql-copy.md "COPY")
  to set invalid input values to `NULL` (Jian He,
  Kirill Reshke)
  [§](https://postgr.es/c/2a525cc97)

  This is done using the [`COPY`](../../reference/sql-commands/sql-copy.md "COPY") option
  `ON_ERROR SET_NULL`.
* Allow [`COPY TO`](../../reference/sql-commands/sql-copy.md "COPY")
  to output JSON format (Joe Conway, Jian He,
  Andrew Dunstan)
  [§](https://postgr.es/c/7dadd38cd)
  [§](https://postgr.es/c/4c0390ac5)

  JSON output can also be a
  single JSON array using the [`COPY`](../../reference/sql-commands/sql-copy.md "COPY") option
  `FORCE_ARRAY`.
* Allow [`COPY TO`](../../reference/sql-commands/sql-copy.md "COPY")
  to process partitioned tables (Jian He, Ajin Cherian)
  [§](https://postgr.es/c/4bea91f21)
  [§](https://postgr.es/c/266543a62)

  Previously [`COPY (SELECT
  ...)`](../../reference/sql-commands/sql-copy.md "COPY") had to be used to output partitioned tables.
  This also improves logical replication table synchronization.

<a id="RELEASE-19-EXPLAIN"></a>

##### E.1.3.3.3. [EXPLAIN](../../reference/sql-commands/sql-explain.md "EXPLAIN") [#](https://www.postgresql.org/docs/19/release-19.html#RELEASE-19-EXPLAIN)

* Add [`EXPLAIN
  ANALYZE`](../../reference/sql-commands/sql-explain.md "EXPLAIN") option `IO` to report
  asynchronous IO activity (Tomas Vondra)
  [§](https://postgr.es/c/681daed93)
  [§](https://postgr.es/c/3b1117d6e)
  [§](https://postgr.es/c/e157fe6f7)
* Add reporting of WAL [full-page write](https://www.postgresql.org/docs/19/runtime-config-wal.html#GUC-FULL-PAGE-WRITES) bytes
  to [`EXPLAIN (ANALYZE,
  WAL)`](../../reference/sql-commands/sql-explain.md "EXPLAIN") output (Shinya Kato)
  [§](https://postgr.es/c/5ab0b6a24)
* Add Memoize cache and lookup estimates to [`EXPLAIN`](../../reference/sql-commands/sql-explain.md "EXPLAIN") output
  (Ilia Evdokimov, Lukas Fittl)
  [§](https://postgr.es/c/4bc62b868)

  This can show why Memoize was chosen.

<a id="RELEASE-19-DATATYPES"></a>

#### E.1.3.4. Data Types [#](#e.1.3.4.-data-types)

* Add the 64-bit unsigned data type [`oid8`](../../the-sql-language/datatype/datatype-oid.md "8.19. Object Identifier Types") (Michael Paquier)
  [§](https://postgr.es/c/b139bd3b6)
* Add more [`jsonpath`](https://www.postgresql.org/docs/19/datatype-json.html#DATATYPE-JSONPATH "8.14.7. jsonpath Type") string
  methods (Florents Tselai, David E. Wheeler)
  [§](https://postgr.es/c/bd4f879a9)

  They are [`ltrim()`](https://www.postgresql.org/docs/19/functions-json.html#FUNCTIONS-SQLJSON-PATH-OPERATORS "9.17.2.3. SQL/JSON Path Operators and Methods"),
  [`rtrim()`](https://www.postgresql.org/docs/19/functions-json.html#FUNCTIONS-SQLJSON-PATH-OPERATORS "9.17.2.3. SQL/JSON Path Operators and Methods"),
  [`btrim()`](https://www.postgresql.org/docs/19/functions-json.html#FUNCTIONS-SQLJSON-PATH-OPERATORS "9.17.2.3. SQL/JSON Path Operators and Methods"),
  [`lower()`](https://www.postgresql.org/docs/19/functions-json.html#FUNCTIONS-SQLJSON-PATH-OPERATORS "9.17.2.3. SQL/JSON Path Operators and Methods"),
  [`upper()`](https://www.postgresql.org/docs/19/functions-json.html#FUNCTIONS-SQLJSON-PATH-OPERATORS "9.17.2.3. SQL/JSON Path Operators and Methods"),
  [`initcap()`](https://www.postgresql.org/docs/19/functions-json.html#FUNCTIONS-SQLJSON-PATH-OPERATORS "9.17.2.3. SQL/JSON Path Operators and Methods"),
  [`replace()`](https://www.postgresql.org/docs/19/functions-json.html#FUNCTIONS-SQLJSON-PATH-OPERATORS "9.17.2.3. SQL/JSON Path Operators and Methods"),
  and [`split_part()`](https://www.postgresql.org/docs/19/functions-json.html#FUNCTIONS-SQLJSON-PATH-OPERATORS "9.17.2.3. SQL/JSON Path Operators and Methods").
  These are immutable like their non-JSON
  string variants.
* Allow casts between [`bytea`](../../the-sql-language/datatype/datatype-binary.md "8.4. Binary Data Types") and [`uuid`](../../the-sql-language/datatype/datatype-uuid.md "8.12. UUID Type") data types
  (Dagfinn Ilmari Mannsåker, Aleksander Alekseev)
  [§](https://postgr.es/c/ba21f5bf8)
* Add ability to cast between database names and [`oid`](../../the-sql-language/datatype/datatype-oid.md "8.19. Object Identifier Types")s using [`regdatabase`](../../the-sql-language/datatype/datatype-oid.md "8.19. Object Identifier Types") (Ian
  Lawrence Barwick)
  [§](https://postgr.es/c/bd09f024a)
* Add functions [`tid_block()`](../../the-sql-language/functions/functions-tid.md "9.14. TID Functions")
  and [`tid_offset()`](../../the-sql-language/functions/functions-tid.md "9.14. TID Functions")
  to extract block numbers and offsets from [`tid`](../../the-sql-language/datatype/datatype-oid.md "8.19. Object Identifier Types") values (Ayush Tiwari)
  [§](https://postgr.es/c/df6949ccf)

<a id="RELEASE-19-FUNCTIONS"></a>

#### E.1.3.5. Functions [#](#e.1.3.5.-functions)

* Add [`date`](../../the-sql-language/datatype/datatype-datetime.md "8.5. Date/Time Types"),
  [`timestamp`](../../the-sql-language/datatype/datatype-datetime.md "8.5. Date/Time Types"), and
  [`timestamptz`](../../the-sql-language/datatype/datatype-datetime.md "8.5. Date/Time Types")
  versions of [`random(min,
  max)`](https://www.postgresql.org/docs/19/functions-math.html#FUNCTIONS-MATH-RANDOM-TABLE "Table 9.6. Random Functions") (Damien Clochard, Dean Rasheed)
  [§](https://postgr.es/c/faf071b55)
  [§](https://postgr.es/c/9c24111c4)
* Allow [`encode()`](https://www.postgresql.org/docs/19/functions-binarystring.html#FUNCTIONS-BINARYSTRING-CONVERSIONS "Table 9.13. Text/Binary String Conversion Functions")
  and [`decode()`](https://www.postgresql.org/docs/19/functions-binarystring.html#FUNCTIONS-BINARYSTRING-CONVERSIONS "Table 9.13. Text/Binary String Conversion Functions")
  to process data in `base64url` and
  `base32hex` formats (Andrey Borodin, Aleksander
  Alekseev, Florents Tselai)
  [§](https://postgr.es/c/497c1170c)
  [§](https://postgr.es/c/e752a2ccc)
  [§](https://postgr.es/c/e1d917182)

  This format retains ordering, unlike `base32`.
* Add functions to return a set of ranges resulting from range
  subtraction (Paul A. Jungwirth)
  [§](https://postgr.es/c/5eed8ce50)

  The functions are [`range_minus_multi()`](https://www.postgresql.org/docs/19/functions-range.html#RANGE-FUNCTIONS-TABLE "Table 9.61. Range Functions")
  and [`multirange_minus_multi()`](https://www.postgresql.org/docs/19/functions-range.html#MULTIRANGE-FUNCTIONS-TABLE "Table 9.62. Multirange Functions").
  This is useful to represent range subtraction results with gaps.
* Add function [`error_on_null()`](https://www.postgresql.org/docs/19/functions-comparison.html#FUNCTIONS-COMPARISON-FUNC-TABLE "Table 9.3. Comparison Functions")
  to return the supplied parameter, or error on
  `NULL` input (Joel Jacobson)
  [§](https://postgr.es/c/2b75c38b7)
* Allow [`IS
  JSON`](https://www.postgresql.org/docs/19/functions-json.html#FUNCTIONS-SQLJSON-MISC "Table 9.51. SQL/JSON Testing Functions") to work on domains defined over supported
  base types (Jian He)
  [§](https://postgr.es/c/3b4c2b9db)

  The supported base types are [`TEXT`](../../the-sql-language/datatype/datatype-character.md "8.3. Character Types"),
  [`JSON`](../../the-sql-language/datatype/datatype-json.md "8.14. JSON Types"), [`JSONB`](../../the-sql-language/datatype/datatype-json.md "8.14. JSON Types"), and [`BYTEA`](../../the-sql-language/datatype/datatype-binary.md "8.4. Binary Data Types").
* Add [full text
  stemmers](https://www.postgresql.org/docs/19/textsearch-dictionaries.html#TEXTSEARCH-SNOWBALL-DICTIONARY "12.6.6. Snowball Dictionary") for Polish and Esperanto (Tom Lane)
  [§](https://postgr.es/c/7dc95cc3b)

  The Dutch stemmer now uses a different algorithm, which changes the
  stems of many words; the previous algorithm is available via [`dutch_porter`](https://www.postgresql.org/docs/19/textsearch-dictionaries.html#TEXTSEARCH-SNOWBALL-DICTIONARY "12.6.6. Snowball Dictionary").

  The English, French, German, Lithuanian, Norwegian, Spanish,
  Swedish, and Turkish stemmers have also been updated and produce
  different stems for some words.
* Allow event triggers to be written using [PL/Python](../../server-programming/plpython/README.md "Chapter 44. PL/Python — Python Procedural Language")
  (Euler Taveira, Dimitri Fontaine)
  [§](https://postgr.es/c/53eff471c)

<a id="RELEASE-19-LIBPQ"></a>

#### E.1.3.6. [Libpq](../../client-interfaces/libpq/README.md "Chapter 32. libpq — C Library") [#](#e.1.3.6.-libpq)

* Add special libpq protocol parameters for compatibility testing
  (Jelte Fennema-Nio, Jacob Champion)
  [§](https://postgr.es/c/d8d7c5dc8)

  Otherwise known as [protocol
  grease](https://wiki.postgresql.org/wiki/Grease), which was active during the 19
  beta period. These will no longer be sent as of the
  PostgreSQL 19 official release, but the
  parameter reservations will remain for potential use in the future.
* Add libpq connection parameter [`oauth_ca_file`](https://www.postgresql.org/docs/19/libpq-connect.html#LIBPQ-CONNECT-OAUTH-CA-FILE)
  to specify an alternate certificate authority when communicating
  with OAuth providers (Jonathan Gonzalez V., Jacob Champion)
  [§](https://postgr.es/c/993368113)

  This can also be set via the [`PGOAUTHCAFILE`](../../client-interfaces/libpq/libpq-envars.md "32.15. Environment Variables")
  environment variable. The default is to use
  curl's built-in certificates.
* Allow libpq environment variable [`PGOAUTHDEBUG`](../../client-interfaces/libpq/libpq-envars.md "32.15. Environment Variables") to
  specify particular debug options (Zsolt Parragi, Jacob Champion)
  [§](https://postgr.es/c/6d00fb904)

  The `UNSAFE` option still generates all debugging
  output.
* Improve custom OAuth client flows (Jacob Champion)
  [§](https://postgr.es/c/e982331b5)
  [§](https://postgr.es/c/0af4d402c)

  Previously, libpq reported only a generic error
  message during custom flow failures, and each flow
  implementation was required to calculate the issuer
  identifier independently. Add a new authdata hook type [`PQAUTHDATA_OAUTH_BEARER_TOKEN_V2`](https://www.postgresql.org/docs/19/libpq-oauth.html#LIBPQ-OAUTH-AUTHDATA-OAUTH-BEARER-TOKEN-V2)
  that precomputes the issuer ID and lets hooks provide error details.
* Add libpq function [`PQgetThreadLock()`](../../client-interfaces/libpq/libpq-threading.md "32.21. Behavior in Threaded Programs")
  to retrieve the current locking callback (Jacob Champion)
  [§](https://postgr.es/c/b8d768583)

<a id="RELEASE-19-PSQL"></a>

#### E.1.3.7. [psql](../../reference/reference-client/app-psql.md "psql") [#](#e.1.3.7.-psql)

* Allow the search path to appear in the [psql](../../reference/reference-client/app-psql.md "psql") prompt via
  [`%S`](https://www.postgresql.org/docs/19/app-psql.html#APP-PSQL-PROMPTING-S)
  (Florents Tselai)
  [§](https://postgr.es/c/b3ce55f41)

  This works when [psql](../../reference/reference-client/app-psql.md "psql") is
  connected to PostgreSQL 18 or later.
* Allow the hot standby status to appear in the [psql](../../reference/reference-client/app-psql.md "psql") prompt via
  [`%i`](https://www.postgresql.org/docs/19/app-psql.html#APP-PSQL-PROMPTING-I)
  (Jim Jones)
  [§](https://postgr.es/c/dddbbc253)
* Modify [psql](../../reference/reference-client/app-psql.md "psql") backslash
  commands to show comments for publications, subscriptions, and
  extended statistics (Fujii Masao, Jim Jones)
  [§](https://postgr.es/c/aecc55866)

  The modified commands are [`\dRp+`](https://www.postgresql.org/docs/19/app-psql.html#APP-PSQL-META-COMMAND-DRP),
  [`\dRs+`](https://www.postgresql.org/docs/19/app-psql.html#APP-PSQL-META-COMMAND-DRS),
  and [`\dX+`](https://www.postgresql.org/docs/19/app-psql.html#APP-PSQL-META-COMMAND-DX-UC).
* Allow control over how booleans are displayed in [psql](../../reference/reference-client/app-psql.md "psql") (David
  G. Johnston)
  [§](https://postgr.es/c/645cb44c5)

  The \pset variables are [`display_true`](https://www.postgresql.org/docs/19/app-psql.html#APP-PSQL-META-COMMAND-PSET-DISPLAY-TRUE)
  and [`display_false`](https://www.postgresql.org/docs/19/app-psql.html#APP-PSQL-META-COMMAND-PSET-DISPLAY-FALSE).
* Allow [psql](../../reference/reference-client/app-psql.md "psql")
  to more accurately determine if the [pager](https://www.postgresql.org/docs/19/app-psql.html#APP-PSQL-META-COMMAND-PSET-PAGER) is needed
  (Erik Wienhold)
  [§](https://postgr.es/c/27da1a796)
* Add or improve [psql](../../reference/reference-client/app-psql.md "psql") tab
  completion (Yamaguchi Atsuo, Yugo Nagata, Haruna Miwa, Xuneng Zhou,
  Dagfinn Ilmari Mannsåker, Fujii Masao, Álvaro Herrera, Jian He,
  Tatsuya Kawata, Ian Lawrence Barwick, Vasuki M)
  [§](https://postgr.es/c/5fa7837d9)
  [§](https://postgr.es/c/c6a7d3bab)
  [§](https://postgr.es/c/81966c545)
  [§](https://postgr.es/c/a1f7f91be)
  [§](https://postgr.es/c/6d2ff1de4)
  [§](https://postgr.es/c/02fd47dbf)
  [§](https://postgr.es/c/14ee8e640)
  [§](https://postgr.es/c/ff0bcb248)
  [§](https://postgr.es/c/86c539c5a)
  [§](https://postgr.es/c/a604affad)
  [§](https://postgr.es/c/a4c10de92)
  [§](https://postgr.es/c/28c4b8a05)
  [§](https://postgr.es/c/0bf7d4ca9)
  [§](https://postgr.es/c/344b572e3)

<a id="RELEASE-19-SERVER-APPS"></a>

#### E.1.3.8. Server Applications [#](#e.1.3.8.-server-applications)

* Allow [pg_dump](../../reference/reference-client/app-pgdump.md "pg_dump")
  to include restorable extended statistics (Corey Huinker)
  [§](https://postgr.es/c/c32fb29e9)
* Change [vacuumdb](../../reference/reference-client/app-vacuumdb.md "vacuumdb")'s
  `--analyze-only` and
  `--analyze-in-stages` options to analyze partitioned
  tables when no targets are specified (Laurenz Albe, Mircea Cadariu,
  Chao Li)
  [§](https://postgr.es/c/6429e5b77)
  [§](https://postgr.es/c/95b6ec52e)

  Previously it skipped partitioned tables.
  This now matches the behavior of [`ANALYZE`](../../reference/sql-commands/sql-analyze.md "ANALYZE").
* Allow [vacuumdb](../../reference/reference-client/app-vacuumdb.md "vacuumdb")
  to report its commands without running them using option
  `--dry-run` (Corey Huinker)
  [§](https://postgr.es/c/d107176d2)
* Allow [pg_verifybackup](../../reference/reference-client/app-pgverifybackup.md "pg_verifybackup")
  to read WAL files stored in
  tar archives (Amul Sul)
  [§](https://postgr.es/c/b3cf461b3)

  Add option `--wal-path` as an alias for the existing
  and deprecated `--wal-directory` option.
* Allow [pg_waldump](../../reference/reference-server/pgwaldump.md "pg_waldump")
  to read WAL files stored in
  tar archives (Amul Sul)
  [§](https://postgr.es/c/b15c15139)
* Improve performance of [pg_upgrade](../../reference/reference-server/pgupgrade.md "pg_upgrade")
  copying large object metadata (Nathan Bossart)
  [§](https://postgr.es/c/3bcfcd815)
  [§](https://postgr.es/c/158408fef)
  [§](https://postgr.es/c/161a3e8b6)
  [§](https://postgr.es/c/b33f75361)

  Various methods are used, depending on the
  PostgreSQL version of the old cluster.
* Allow [pg_upgrade](../../reference/reference-server/pgupgrade.md "pg_upgrade") to
  process non-default tablespaces stored in the `PGDATA`
  directory (Nathan Bossart)
  [§](https://postgr.es/c/412036c22)

  Previously such tablespaces generated an error.
* Add [pgbench](../../reference/reference-client/pgbench.md "pgbench")
  option `--continue-on-error` to continue after
  SQL errors (Rintaro Ikeda, Yugo Nagata,
  Fujii Masao)
  [§](https://postgr.es/c/0ab208fa5)
* Improve the usability of [pg_test_timing](../../reference/reference-server/pgtesttiming.md "pg_test_timing")
  (Hannu Krosing, Tom Lane)
  [§](https://postgr.es/c/0b096e379)
  [§](https://postgr.es/c/9dcc76414)

  Report nanoseconds instead of microseconds. In addition to
  histogram output, output a second table that reports exact timings,
  with an optional cutoff set by `--cutoff`.

<a id="RELEASE-19-PG-CREATESUBSCRIBER"></a>

##### E.1.3.8.1. [pg_createsubscriber](../../reference/reference-server/app-pgcreatesubscriber.md "pg_createsubscriber") [#](https://www.postgresql.org/docs/19/release-19.html#RELEASE-19-PG-CREATESUBSCRIBER)

* Allow [pg_createsubscriber](../../reference/reference-server/app-pgcreatesubscriber.md "pg_createsubscriber")
  to ignore specified publications that already exist (Shubham
  Khanna)
  [§](https://postgr.es/c/85ddcc2f4)

  Previously this generated an error.
* Change the way [pg_createsubscriber](../../reference/reference-server/app-pgcreatesubscriber.md "pg_createsubscriber")
  stores recovery parameters (Alyona Vinter)
  [§](https://postgr.es/c/639352d90)

  Changes are stored in optionally-included
  `pg_createsubscriber.conf` rather than directly
  in `postgresql.auto.conf`.
* Add [pg_createsubscriber](../../reference/reference-server/app-pgcreatesubscriber.md "pg_createsubscriber")
  option `-l`/`--logdir` to redirect
  output to files (Gyan Sreejith, Hayato Kuroda)
  [§](https://postgr.es/c/6b5b7eae3)

<a id="RELEASE-19-SOURCE-CODE"></a>

#### E.1.3.9. Source Code [#](#e.1.3.9.-source-code)

* Restore support for [AIX](https://www.postgresql.org/docs/19/installation-platform-notes.html#INSTALLATION-NOTES-AIX "17.7.1. AIX") (Aditya Kamath, Srirama
  Kucherlapati, Peter Eisentraut)
  [§](https://postgr.es/c/ecae09725)
  [§](https://postgr.es/c/4a1b05caa)

  This uses gcc and only supports 64-bit
  builds.
* Change [Solaris](https://www.postgresql.org/docs/19/installation-platform-notes.html#INSTALLATION-NOTES-SOLARIS "17.7.5. Solaris") to use unnamed
  POSIX semaphores (Tom Lane)
  [§](https://postgr.es/c/0123ce131)

  Previously it used System V semaphores.
* Require [Visual
  Studio 2019](https://www.postgresql.org/docs/19/installation-platform-notes.html#INSTALLATION-NOTES-VISUAL-STUDIO "17.7.6. Visual Studio") or later (Peter Eisentraut)
  [§](https://postgr.es/c/8fd9bb1d9)
* Allow [MSVC](https://www.postgresql.org/docs/19/installation-platform-notes.html#INSTALLATION-NOTES-VISUAL-STUDIO "17.7.6. Visual Studio")
  to create [PL/Python](../../server-programming/plpython/README.md "Chapter 44. PL/Python — Python Procedural Language")
  using the Python Limited API (Bryan Green)
  [§](https://postgr.es/c/2bc60f862)
* Allow building on AArch64 using [MSVC](https://www.postgresql.org/docs/19/installation-platform-notes.html#INSTALLATION-NOTES-VISUAL-STUDIO "17.7.6. Visual Studio")
  (Niyas Sait, Greg Burd, Dave Cramer)
  [§](https://postgr.es/c/a516b3f00)
* Allow execution stack backtraces on [Windows](https://www.postgresql.org/docs/19/installation-platform-notes.html#INSTALLATION-NOTES-VISUAL-STUDIO "17.7.6. Visual Studio")
  using `DbgHelp` (Bryan Green)
  [§](https://postgr.es/c/65707ed9a)
* Change the supported C language version to C11 (Peter Eisentraut)
  [§](https://postgr.es/c/f5e0186f8)
  [§](https://postgr.es/c/4fbe01514)

  Previously C99 was used.
* Use standard C23 and C++ attributes if available (Peter Eisentraut)
  [§](https://postgr.es/c/76f4b92ba)
* Use AVX2 CPU instructions
  for calculating [page checksums](../../server-administration/wal/checksums.md "28.2. Data Checksums")
  (Matthew Sterrett, Andrew Kim)
  [§](https://postgr.es/c/5e13b0f24)
* Use ARM Crypto Extension to Compute
  CRC32C (John Naylor)
  [§](https://postgr.es/c/fbc57f2bc)
* Change [`hex_encode()`](../../the-sql-language/functions/functions-binarystring.md "9.5. Binary String Functions and Operators")
  and [`hex_decode()`](../../the-sql-language/functions/functions-binarystring.md "9.5. Binary String Functions and Operators")
  to use SIMD CPU instructions
  (Nathan Bossart, Chiranmoy Bhattacharya)
  [§](https://postgr.es/c/ec8719ccb)
* Require [Meson](../../server-administration/installation/install-meson.md "17.4. Building and Installation with Meson")
  version 0.57.2 or later (Peter Eisentraut)
  [§](https://postgr.es/c/f039c2244)
* Add Meson option to build both shared
  and static libraries, or only shared (Peter Eisentraut)
  [§](https://postgr.es/c/78727dcba)
* Update [Unicode](https://www.postgresql.org/docs/19/collation.html#COLLATION-MANAGING-STANDARD "23.2.2.1. Standard Collations")
  data to version 17.0.0 (Peter Eisentraut)
  [§](https://postgr.es/c/57ee39795)
* Add hooks `planner_setup_hook`,
  `planner_shutdown_hook`,
  `joinrel_setup_hook`, and
  `join_path_setup_hook` (Robert Haas)
  [§](https://postgr.es/c/94f3ad396)
  [§](https://postgr.es/c/4020b370f)
* Allow extensions to replace [set-returning
  functions](https://www.postgresql.org/docs/19/xfunc-sql.html#XFUNC-SQL-FUNCTIONS-RETURNING-SET "36.5.9. SQL Functions Returning Sets") in the `FROM` clause with
  SQL queries (Paul A. Jungwirth)
  [§](https://postgr.es/c/b140c8d7a)
* Make [multixact
  members](https://www.postgresql.org/docs/19/functions-info.html#FUNCTIONS-INFO-SNAPSHOT "9.28.8. Transaction ID and Snapshot Information Functions") 64-bit (Maxim Orlov)
  [§](https://postgr.es/c/bd8d9c9bd)
* Change function prototypes to use `uint*` instead
  of `bit*` typedefs (Nathan Bossart)
  [§](https://postgr.es/c/bab2f27ea)
* Allow OAuth validators to supply failure details (Jacob Champion)
  [§](https://postgr.es/c/d438a3659)

  This is done by setting the [`ValidatorModuleResult`](https://www.postgresql.org/docs/19/oauth-validator-callbacks.html#OAUTH-VALIDATOR-CALLBACK-VALIDATE "50.3.2. Validate Callback")
  structure member error_detail.
* Add simplified and improved
  shared memory registration function [`ShmemRequestStruct()`](https://www.postgresql.org/docs/19/xfunc-c.html#XFUNC-SHARED-ADDIN-AT-STARTUP "36.10.11.1. Requesting Shared Memory at Startup")
  (Heikki Linnakangas, Ashutosh Bapat)
  [§](https://postgr.es/c/283e823f9)

  Functions [`ShmemInitStruct()`](https://www.postgresql.org/docs/19/xfunc-c.html#XFUNC-SHARED-ADDIN-AT-STARTUP "36.10.11.1. Requesting Shared Memory at Startup")
  and [`ShmemInitHash()`](https://www.postgresql.org/docs/19/xfunc-c.html#XFUNC-SHARED-ADDIN-AT-STARTUP "36.10.11.1. Requesting Shared Memory at Startup")
  remain for backward compatibility.
* Add server variable [`debug_exec_backend`](https://www.postgresql.org/docs/19/runtime-config-preset.html#GUC-DEBUG-EXEC-BACKEND)
  to report how parameters are passed to new backends (Daniel
  Gustafsson)
  [§](https://postgr.es/c/b3fe098d3)
* Add documentation section about [temporal tables](../../the-sql-language/ddl/ddl-temporal-tables.md "5.7. Temporal Tables") (Paul
  A. Jungwirth)
  [§](https://postgr.es/c/e4d8a2af0)
* Document the environment variables that control the [regression tests](https://www.postgresql.org/docs/19/regress-run.html#REGRESS-RUN-PATH-SUBSTITUTION "31.1.6. Path Substitution")
  (Michael Paquier)
  [§](https://postgr.es/c/02976b0a1)
* Update documented [systemd
  example](../../server-administration/runtime/server-start.md "18.3. Starting the Database Server") to include a restart setting (Andrew Jackson)
  [§](https://postgr.es/c/b30656ce0)

<a id="RELEASE-19-MODULES"></a>

#### E.1.3.10. Additional Modules [#](#e.1.3.10.-additional-modules)

* Add [pg_plan_advice](../contrib/pgplanadvice.md "F.30. pg_plan_advice — help the planner get the right plan") module to stabilize and control
  planner decisions (Robert Haas)
  [§](https://postgr.es/c/5883ff30b)
  [§](https://postgr.es/c/6455e55b0)
* Add extension [pg_stash_advice](../contrib/pgstashadvice.md "F.33. pg_stash_advice — store and automatically apply plan advice") to allow per-query-id
  advice to be specified (Robert Haas, Lukas Fittl)
  [§](https://postgr.es/c/e8ec19aa3)
  [§](https://postgr.es/c/c10edb102)
* Show sizes of [`FETCH`](../../reference/sql-commands/sql-fetch.md "FETCH") queries as
  constants in [pg_stat_statements](../contrib/pgstatstatements.md "F.34. pg_stat_statements — track statistics of SQL planning and execution") (Sami Imseih)
  [§](https://postgr.es/c/bee23ea4d)

  Fetches of different sizes will now be grouped together in [pg_stat_statements](../contrib/pgstatstatements.md "F.34. pg_stat_statements — track statistics of SQL planning and execution") output.
* Add [generic and custom plan](../../reference/sql-commands/sql-prepare.md "PREPARE")
  counts to [pg_stat_statements](../contrib/pgstatstatements.md "F.34. pg_stat_statements — track statistics of SQL planning and execution") (Sami Imseih)
  [§](https://postgr.es/c/3357471cf)
* Refactor [pg_buffercache](../contrib/pgbuffercache.md "F.25. pg_buffercache — inspect PostgreSQL buffer cache state") reporting of shared memory
  mapping (Bertrand Drouvot)
  [§](https://postgr.es/c/4b203d499)

  New function `pg_buffercache_os_pages()` and
  system view `pg_buffercache_os_pages`
  allow reporting of shared memory mapping; the function
  optionally includes NUMA details. Function
  `pg_buffercache_numa_pages()` remains for
  backward compatibility.
* Add functions to [pg_buffercache](../contrib/pgbuffercache.md "F.25. pg_buffercache — inspect PostgreSQL buffer cache state") to mark buffers
  as dirty (Nazir Bilal Yavuz)
  [§](https://postgr.es/c/9ccc049df)

  The functions are `pg_buffercache_mark_dirty()`,
  `pg_buffercache_mark_dirty_relation()`, and
  `pg_buffercache_mark_dirty_all()`.
* Allow pushdown of array comparisons in [prepared statements](../../reference/sql-commands/sql-prepare.md "PREPARE") to [postgres_fdw](../contrib/postgres-fdw.md "F.40. postgres_fdw — access data stored in external PostgreSQL servers") foreign servers (Alexander Pyhalov)
  [§](https://postgr.es/c/62c3b4cd9)
* Allow the retrieval of statistics from [foreign data wrapper
  servers](../../reference/sql-commands/sql-createforeigndatawrapper.md "CREATE FOREIGN DATA WRAPPER") (Corey Huinker, Etsuro Fujita)
  [§](https://postgr.es/c/28972b6fc)
  [§](https://postgr.es/c/48965e146)

  This is enabled for [postgres_fdw](../contrib/postgres-fdw.md "F.40. postgres_fdw — access data stored in external PostgreSQL servers") by using the
  option `import_stats`. The default is for [`ANALYZE`](../../reference/sql-commands/sql-analyze.md "ANALYZE") to retrieve
  rows from the remote server to locally generate statistics.
* Allow [file_fdw](../contrib/file-fdw.md "F.15. file_fdw — access data files in the server's file system") to read files or program output
  that uses multi-line headers (Shinya Kato)
  [§](https://postgr.es/c/26cb14aea)
* Add server variable `auto_explain.log_io`
  to add IO reporting to [auto_explain](../contrib/auto-explain.md "F.3. auto_explain — log execution plans of slow queries")
  (Tomas Vondra)
  [§](https://postgr.es/c/61c36a34a)
* Allow [auto_explain](../contrib/auto-explain.md "F.3. auto_explain — log execution plans of slow queries")
  to add extension-specific [`EXPLAIN`](../../reference/sql-commands/sql-explain.md "EXPLAIN")
  options via server variable
  `auto_explain.log_extension_options` (Robert Haas)
  [§](https://postgr.es/c/e972dff6c)
* Change [btree_gin](../contrib/btree-gin.md "F.7. btree_gin — GIN operator classes with B-tree behavior") to support all btree-supported
  cross-type comparisons (Tom Lane)
  [§](https://postgr.es/c/e2b64fcef)
  [§](https://postgr.es/c/fc896821c)
* Improve performance of [bloom](../contrib/bloom.md "F.6. bloom — bloom filter index access method") indexes by using
  streaming reads (Xuneng Zhou)
  [§](https://postgr.es/c/4c910f3bb)
  [§](https://postgr.es/c/d841ca2d1)
* Improve performance of [pgstattuple](../contrib/pgstattuple.md "F.35. pgstattuple — obtain tuple-level statistics") by using
  streaming reads (Xuneng Zhou)
  [§](https://postgr.es/c/213f0079b)
  [§](https://postgr.es/c/ae58189a4)
* Modify [oid2name](../contrib-prog/oid2name.md "oid2name")
  `--extended` to report the relation file path
  (David Bidoc)
  [§](https://postgr.es/c/3c5ec35de)

<a id="RELEASE-19-ACKNOWLEDGEMENTS"></a>

### E.1.4. Acknowledgments [#](#e.1.4.-acknowledgments)

The following individuals (in alphabetical order) have contributed
to this release as patch authors, committers, reviewers, testers,
or reporters of issues.

<table border="0" class="simplelist" summary="Simple list"><tr><td>Adam Lee</td></tr><tr><td>Adam Pickering</td></tr><tr><td>Adam Warland</td></tr><tr><td>Aditya Gollamudi</td></tr><tr><td>Aditya Kamath</td></tr><tr><td>Afrah Razzak</td></tr><tr><td>Aidar Imamov</td></tr><tr><td>Ajay Pal</td></tr><tr><td>Ajin Cherian</td></tr><tr><td>Akshay Joshi</td></tr><tr><td>Alberto Piai</td></tr><tr><td>Aleksander Alekseev</td></tr><tr><td>Aleksey Solovev</td></tr><tr><td>Alex Guo</td></tr><tr><td>Alex Shapalov</td></tr><tr><td>Alex Young</td></tr><tr><td>Alexander Borisov</td></tr><tr><td>Alexander Kjäll</td></tr><tr><td>Alexander Korotkov</td></tr><tr><td>Alexander Kozhemyakin</td></tr><tr><td>Alexander Kukushkin</td></tr><tr><td>Alexander Kuzmenkov</td></tr><tr><td>Alexander Kuznetsov</td></tr><tr><td>Alexander Lakhin</td></tr><tr><td>Alexander Pyhalov</td></tr><tr><td>Alexandra Wang</td></tr><tr><td>Alexandre Felipe</td></tr><tr><td>Alexey Makhmutov</td></tr><tr><td>Alexey Shishkin</td></tr><tr><td>Ali Akbar</td></tr><tr><td>Altan Birler</td></tr><tr><td>Álvaro Herrera</td></tr><tr><td>Alyona Vinter</td></tr><tr><td>Amit Kapila</td></tr><tr><td>Amit Langote</td></tr><tr><td>Amjad Shahzad</td></tr><tr><td>Amul Sul</td></tr><tr><td>Amy Burnett</td></tr><tr><td>Andreas Karlsson</td></tr><tr><td>Andreas Lind</td></tr><tr><td>Andrei Klychkov</td></tr><tr><td>Andrei Lepikhov</td></tr><tr><td>Andrei Varashen</td></tr><tr><td>Andres Freund</td></tr><tr><td>Andrew Bille</td></tr><tr><td>Andrew Dunstan</td></tr><tr><td>Andrew Gierth</td></tr><tr><td>Andrew Jackson</td></tr><tr><td>Andrew Kim</td></tr><tr><td>Andrew Krylosov</td></tr><tr><td>Andrew Watkins</td></tr><tr><td>Andrey Borodin</td></tr><tr><td>Andrey Chernyy</td></tr><tr><td>Andrey Rachitskiy</td></tr><tr><td>Andrey Rudometov</td></tr><tr><td>Andrey Silitskiy</td></tr><tr><td>Andrzej Doros</td></tr><tr><td>Andy Fan</td></tr><tr><td>Anh Khoa</td></tr><tr><td>Ante Kresic</td></tr><tr><td>Anthonin Bonnefoy</td></tr><tr><td>Antoine Violin</td></tr><tr><td>Anton Voloshin</td></tr><tr><td>Antonin Houska</td></tr><tr><td>Ants Aasma</td></tr><tr><td>Arne Roland</td></tr><tr><td>Arseniy Mukhin</td></tr><tr><td>Artem Gavrilov</td></tr><tr><td>Arthur Nascimento</td></tr><tr><td>Artur Zakirov</td></tr><tr><td>Ashutosh Bapat</td></tr><tr><td>Ashutosh Sharma</td></tr><tr><td>Atsuo Yamaguchi</td></tr><tr><td>Atsushi Torikoshi</td></tr><tr><td>Aya Iwata</td></tr><tr><td>Ayoub Kazar</td></tr><tr><td>Ayush Tiwari</td></tr><tr><td>Ayush Vatsa</td></tr><tr><td>Baji Shaik</td></tr><tr><td>Ben Morris</td></tr><tr><td>Benoit Lobréau</td></tr><tr><td>Bernd Helmle</td></tr><tr><td>Bernd Reiß</td></tr><tr><td>Bernice Southey</td></tr><tr><td>Bertrand Drouvot</td></tr><tr><td>Bharath Rupireddy</td></tr><tr><td>Bihua Wang</td></tr><tr><td>Bill Kim</td></tr><tr><td>Bing Tian</td></tr><tr><td>Bing’e Jin</td></tr><tr><td>Bob Kline</td></tr><tr><td>Bowen Shi</td></tr><tr><td>Brian Carpenter</td></tr><tr><td>Bruce Dang</td></tr><tr><td>Bruce Momjian</td></tr><tr><td>Bryan Fox</td></tr><tr><td>Bryan Green</td></tr><tr><td>Bykov Ivan</td></tr><tr><td>Cai Mengjuan</td></tr><tr><td>Cándido Antonio Martínez Descalzo</td></tr><tr><td>Cary Huang</td></tr><tr><td>Casey Shobe</td></tr><tr><td>Chaitanya Choudhary</td></tr><tr><td>ChangAo Chen</td></tr><tr><td>Changhong Fei</td></tr><tr><td>Chao Li</td></tr><tr><td>Charles Samborski</td></tr><tr><td>Chee Wooson</td></tr><tr><td>Chengpeng Yan</td></tr><tr><td>Chengxi Sun</td></tr><tr><td>Chi Zhang</td></tr><tr><td>Chiranmoy Bhattacharya</td></tr><tr><td>Chong Peng</td></tr><tr><td>Christian Ullrich</td></tr><tr><td>Christoph Berg</td></tr><tr><td>Christophe Pettus</td></tr><tr><td>Chuanwen Hu</td></tr><tr><td>Corey Huinker</td></tr><tr><td>DaeMyung Kang</td></tr><tr><td>Dagfinn Ilmari Mannsåker</td></tr><tr><td>Daisuke Higuchi</td></tr><tr><td>Damien Clochard</td></tr><tr><td>Dan Stefura</td></tr><tr><td>Daniel Bakker</td></tr><tr><td>Daniel Bauman</td></tr><tr><td>Daniel Farkaš</td></tr><tr><td>Daniel Firer</td></tr><tr><td>Daniel Gustafsson</td></tr><tr><td>Daniel Vérité</td></tr><tr><td>Daniel Woelfel</td></tr><tr><td>Daniele Varrazzo</td></tr><tr><td>Daniil Davydov</td></tr><tr><td>Dapeng Wang</td></tr><tr><td>Daria Shanina</td></tr><tr><td>Dave Cramer</td></tr><tr><td>David Bidoc</td></tr><tr><td>David Christensen</td></tr><tr><td>David Fetter</td></tr><tr><td>David G. Johnston</td></tr><tr><td>David Geier</td></tr><tr><td>David Rowley</td></tr><tr><td>David Steele</td></tr><tr><td>David Wheeler</td></tr><tr><td>Davin Shearer</td></tr><tr><td>Dean Rasheed</td></tr><tr><td>Dennis Björklund</td></tr><tr><td>Devanga Susmitha</td></tr><tr><td>Devrim Gündüz</td></tr><tr><td>Dewei Dai</td></tr><tr><td>Dharin Shah</td></tr><tr><td>Dhruv Chauhan</td></tr><tr><td>Dian Fay</td></tr><tr><td>Diego Frias</td></tr><tr><td>Dilip Kumar</td></tr><tr><td>Dimitre Radoulov</td></tr><tr><td>Dimitri Fontaine</td></tr><tr><td>Dimitrios Apostolou</td></tr><tr><td>Dipesh Dhameliya</td></tr><tr><td>Dmitriy Kuzmin</td></tr><tr><td>Dmitry Astapov</td></tr><tr><td>Dmitry Dolgov</td></tr><tr><td>Dmitry Fomin</td></tr><tr><td>Dmitry Igrishin</td></tr><tr><td>Dmitry Koval</td></tr><tr><td>Dmitry Kovalenko</td></tr><tr><td>Dmitry Mityugov</td></tr><tr><td>Dmitry Yurichev</td></tr><tr><td>Domenico Sgarbossa</td></tr><tr><td>Dominique Devienne</td></tr><tr><td>Donghang Lin</td></tr><tr><td>Doruk Yilmaz</td></tr><tr><td>Egor Chindyaskin</td></tr><tr><td>Ekaterina Sokolova</td></tr><tr><td>Emmanuel Sibi</td></tr><tr><td>Emmanuel Touzery</td></tr><tr><td>Eric Ridge</td></tr><tr><td>Erik Nordström</td></tr><tr><td>Erik Rijkers</td></tr><tr><td>Erik Wienhold</td></tr><tr><td>Ethan Mertz</td></tr><tr><td>Etsuro Fujita</td></tr><tr><td>Eugene Morgunov</td></tr><tr><td>Euler Taveira</td></tr><tr><td>Evan Montgomery-Recht</td></tr><tr><td>Evan Si</td></tr><tr><td>Evgeniy Gorbanev</td></tr><tr><td>Evgeny Voropaev</td></tr><tr><td>Ewan Young</td></tr><tr><td>Fabrice Chapuis</td></tr><tr><td>Fabrízio de Royes Mello</td></tr><tr><td>Feilong Meng</td></tr><tr><td>Feng Wu</td></tr><tr><td>Filip Janus</td></tr><tr><td>Florents Tselai</td></tr><tr><td>Florin Irion</td></tr><tr><td>Francesco Verardi</td></tr><tr><td>François Jehl</td></tr><tr><td>Frédéric Yhuel</td></tr><tr><td>Fredrik Widlert</td></tr><tr><td>Gabriel Gibson</td></tr><tr><td>Gaurav Singh</td></tr><tr><td>Gavin Panella</td></tr><tr><td>George Tarasov</td></tr><tr><td>Gilles Darold</td></tr><tr><td>Gilles Parc</td></tr><tr><td>Giovanni Fabris</td></tr><tr><td>Glauber Batista</td></tr><tr><td>Gleb Kashkin</td></tr><tr><td>Greg Burd</td></tr><tr><td>Greg Sabino Mullane</td></tr><tr><td>Gregory Smith</td></tr><tr><td>Grem Snoort</td></tr><tr><td>Grigorev Jurij</td></tr><tr><td>Grigory Smolkin</td></tr><tr><td>Guillaume Lelarge</td></tr><tr><td>Gunnar Morling</td></tr><tr><td>Guoqing Yang</td></tr><tr><td>Gurjeet Singh</td></tr><tr><td>Gyan Sreejith</td></tr><tr><td>Haibo Yan</td></tr><tr><td>Haiyang Li</td></tr><tr><td>Hang Ammmkilo</td></tr><tr><td>Hannu Krosing</td></tr><tr><td>Hans Buschmann</td></tr><tr><td>Haowu Ge</td></tr><tr><td>Haoyan Wang</td></tr><tr><td>Haruka Takatsuka</td></tr><tr><td>Haruna Miwa</td></tr><tr><td>Hayato Kuroda</td></tr><tr><td>Heewon Song</td></tr><tr><td>Heikki Linnakangas</td></tr><tr><td>Henrik TJ</td></tr><tr><td>Henson Choi</td></tr><tr><td>Hillai Ben Sasson</td></tr><tr><td>Holger Hoffstätte</td></tr><tr><td>Hubert Lubaczewski</td></tr><tr><td>Hugo Dubois</td></tr><tr><td>Hüseyin Demir</td></tr><tr><td>Ian Barwick</td></tr><tr><td>Ignat Remizov</td></tr><tr><td>Igor Stepansky</td></tr><tr><td>Ilia Evdokimov</td></tr><tr><td>Ilia Kashintsev</td></tr><tr><td>Ilya Cherdakov</td></tr><tr><td>Ilya Portnov</td></tr><tr><td>Ilya Staroverov</td></tr><tr><td>Ilyasov Ian</td></tr><tr><td>Imran Zaheer</td></tr><tr><td>Ivan Kush</td></tr><tr><td>Izumi Igi</td></tr><tr><td>Jack Bonatakis</td></tr><tr><td>Jacob Brazeal</td></tr><tr><td>Jacob Champion</td></tr><tr><td>Jacques Combrink</td></tr><tr><td>Jakob Egger</td></tr><tr><td>Jakub Wartak</td></tr><tr><td>Jan Nidzwetzki</td></tr><tr><td>Japin Li</td></tr><tr><td>Jasper Smit</td></tr><tr><td>Javier Maestro</td></tr><tr><td>Jeevan Chalke</td></tr><tr><td>Jeff Davis</td></tr><tr><td>Jeff Janes</td></tr><tr><td>Jehan-Guillaume de Rorthais</td></tr><tr><td>Jelte Fennema-Nio</td></tr><tr><td>Jérémie Hodnik</td></tr><tr><td>Jeroen Gui</td></tr><tr><td>Ji Xu</td></tr><tr><td>Jian He</td></tr><tr><td>Jianghua Yang</td></tr><tr><td>Jiao Shuntian</td></tr><tr><td>Jie Wang</td></tr><tr><td>Jihe Wang</td></tr><tr><td>Jim Jones</td></tr><tr><td>Jim Nasby</td></tr><tr><td>Jingtang Zhang</td></tr><tr><td>Jingzhou Fu</td></tr><tr><td>Jinhui Lai</td></tr><tr><td>Jinyang Liu</td></tr><tr><td>João Costa</td></tr><tr><td>Jochen Bandhauer</td></tr><tr><td>Joe Conway</td></tr><tr><td>Joel Jacobson</td></tr><tr><td>John Hsu</td></tr><tr><td>John Naylor</td></tr><tr><td>Jonas Boberg</td></tr><tr><td>Jonathan Gonzalez V.</td></tr><tr><td>Jonathan S. Katz</td></tr><tr><td>Jorge Solórzano</td></tr><tr><td>Josef Šimánek</td></tr><tr><td>Joseph Koshakow</td></tr><tr><td>Joshua Shanks</td></tr><tr><td>Julien Rouhaud</td></tr><tr><td>Julien Tachoires</td></tr><tr><td>Junwang Zhao</td></tr><tr><td>Junwen An</td></tr><tr><td>Justin Kwan</td></tr><tr><td>Justin Pryzby</td></tr><tr><td>Kamil Monicz</td></tr><tr><td>Karavaev Alexey</td></tr><tr><td>Karina Litskevich</td></tr><tr><td>Karthik S</td></tr><tr><td>Kartyshov Ivan</td></tr><tr><td>Ke Lan</td></tr><tr><td>Keisuke Kuroda</td></tr><tr><td>Keith Paskett</td></tr><tr><td>Kenny Chen</td></tr><tr><td>Kentaro Sato</td></tr><tr><td>Kevin K Biju</td></tr><tr><td>Kevin Oommen Anish</td></tr><tr><td>Kiran Kaki</td></tr><tr><td>Kirill Reshke</td></tr><tr><td>Konstantin Knizhnik</td></tr><tr><td>Krasiyan Andreev</td></tr><tr><td>Kristian Lejao</td></tr><tr><td>Kuan-Ting Kuo</td></tr><tr><td>Kunpeng Yi</td></tr><tr><td>Kuntal Ghosh</td></tr><tr><td>Kyotaro Horiguchi</td></tr><tr><td>Lakshmi G</td></tr><tr><td>Lakshmi N</td></tr><tr><td>Lars Kanis</td></tr><tr><td>Laurenz Albe</td></tr><tr><td>Lauri Siltanen</td></tr><tr><td>Lev Nikolaev</td></tr><tr><td>Lihui Zhang</td></tr><tr><td>Lori Corbani</td></tr><tr><td>Lu Feng</td></tr><tr><td>Lucas Velgus</td></tr><tr><td>Lucio Chiessi</td></tr><tr><td>Lukas Eder</td></tr><tr><td>Lukas Fittl</td></tr><tr><td>Maciek Sakrejda</td></tr><tr><td>Madhukar Prasad</td></tr><tr><td>Magnus Hagander</td></tr><tr><td>Mahendra Singh Thalor</td></tr><tr><td>Maksim Logvinenko</td></tr><tr><td>Maksim Melnikov</td></tr><tr><td>Maksim Milyutin</td></tr><tr><td>Man Zeng</td></tr><tr><td>Manni Wood</td></tr><tr><td>Manuel Reyes Bravo</td></tr><tr><td>Marco Nenciarini</td></tr><tr><td>Marcos Pegoraro</td></tr><tr><td>Marcus Gartner</td></tr><tr><td>Marian Muller Rebeyrol</td></tr><tr><td>Mario González</td></tr><tr><td>Mark Callaghan</td></tr><tr><td>Mark Dilger</td></tr><tr><td>Mark Frost</td></tr><tr><td>Mark Wong</td></tr><tr><td>Marko Grujic</td></tr><tr><td>Marko Tiikkaja</td></tr><tr><td>Martin Heistermann</td></tr><tr><td>Martin Rakhmanov</td></tr><tr><td>Masahiko Sawada</td></tr><tr><td>Masahiro Ikeda</td></tr><tr><td>Masao Fujii</td></tr><tr><td>Masashi Kamura</td></tr><tr><td>Matheus Alcantara</td></tr><tr><td>Mats Kindahl</td></tr><tr><td>Matt Long</td></tr><tr><td>Matthew Sterrett</td></tr><tr><td>Matthias van de Meent</td></tr><tr><td>Matthieu Denais</td></tr><tr><td>Matthijs van der Vleuten</td></tr><tr><td>Maxim Boguk</td></tr><tr><td>Maxim Orlov</td></tr><tr><td>Maxime Schoemans</td></tr><tr><td>Mehmet D. Ince</td></tr><tr><td>Melanie Plageman</td></tr><tr><td>Melih Mutlu</td></tr><tr><td>Meng Zhang</td></tr><tr><td>Merlin Moncure</td></tr><tr><td>Mert Alev</td></tr><tr><td>Michael Banck</td></tr><tr><td>Michael Malis</td></tr><tr><td>Michael Paquier</td></tr><tr><td>Michael Schönitzer</td></tr><tr><td>Mikael Gustavsson</td></tr><tr><td>Mikhail Gribkov</td></tr><tr><td>Mikhail Kot</td></tr><tr><td>Mikhail Litsarev</td></tr><tr><td>Mikhail Nikalayeu</td></tr><tr><td>Milosz Bieniek</td></tr><tr><td>Mingyang Zhen</td></tr><tr><td>Mircea Cadariu</td></tr><tr><td>Mohamed Ali</td></tr><tr><td>Moritz Sanft</td></tr><tr><td>Muhammad Taha Naveed</td></tr><tr><td>Mutaamba Maasha</td></tr><tr><td>Naga Appani</td></tr><tr><td>Natalya Aksman</td></tr><tr><td>Nathan Bossart</td></tr><tr><td>Nazir Bilal Yavuz</td></tr><tr><td>Neil Chen</td></tr><tr><td>Neil Conway</td></tr><tr><td>Niall Newman</td></tr><tr><td>Niccolò Fei</td></tr><tr><td>Nick Ivanov</td></tr><tr><td>Nicolas Adenis-Lamarre</td></tr><tr><td>Nikhil Kumar Veldanda</td></tr><tr><td>Nikhil Sontakke</td></tr><tr><td>Nikita Kalinin</td></tr><tr><td>Nikolay Samokhvalov</td></tr><tr><td>Nikolay Shaplov</td></tr><tr><td>Ning Sun</td></tr><tr><td>Ning Wu</td></tr><tr><td>Nisha Moond</td></tr><tr><td>Nishant Sharma</td></tr><tr><td>Nitin Jadhav</td></tr><tr><td>Nitin Motiani</td></tr><tr><td>Niyas Sait</td></tr><tr><td>Noah Misch</td></tr><tr><td>Noboru Saito</td></tr><tr><td>Noriyoshi Shinoda</td></tr><tr><td>Oleg Ivanov</td></tr><tr><td>Oleg Samoylov</td></tr><tr><td>Oleg Sibiryakov</td></tr><tr><td>Oleg Tkachenko</td></tr><tr><td>Oleg Tselebrovskiy</td></tr><tr><td>Oli Sennhauser</td></tr><tr><td>Oliver Ford</td></tr><tr><td>Oreo Yang</td></tr><tr><td>Orestis Markou</td></tr><tr><td>Osama Abdul Qader</td></tr><tr><td>Palak Chaturvedi</td></tr><tr><td>Palayret Jacques</td></tr><tr><td>Patrick Reynolds</td></tr><tr><td>Patrick Stählin</td></tr><tr><td>Paul Bunn</td></tr><tr><td>Paul Gerste</td></tr><tr><td>Paul Jungwirth</td></tr><tr><td>Paul Kim</td></tr><tr><td>Paul Ramsey</td></tr><tr><td>Pavel Borisov</td></tr><tr><td>Pavel Kohout</td></tr><tr><td>Pavel Kopylov</td></tr><tr><td>Pavel Luzanov</td></tr><tr><td>Pavel Seleznev</td></tr><tr><td>Pavel Stehule</td></tr><tr><td>Pavel Tyslacki</td></tr><tr><td>Pavlo Golub</td></tr><tr><td>Pedro Brantes</td></tr><tr><td>Peng Wang</td></tr><tr><td>Peter Eisentraut</td></tr><tr><td>Peter Geoghegen</td></tr><tr><td>Peter Mitteregger</td></tr><tr><td>Peter Smith</td></tr><tr><td>Pierre Ducroquet</td></tr><tr><td>Pierre Forstmann</td></tr><tr><td>Pierre Senellart</td></tr><tr><td>Pierrick Chovelon</td></tr><tr><td>Potapov Alexander</td></tr><tr><td>Pradeep Kumar</td></tr><tr><td>Przemyslaw Sztoch</td></tr><tr><td>Qifan Liu</td></tr><tr><td>Qing Zhang</td></tr><tr><td>Quan Zongliang</td></tr><tr><td>Radim Marek</td></tr><tr><td>Rafia Sabih</td></tr><tr><td>Rahila Syed</td></tr><tr><td>Rambabu V</td></tr><tr><td>Ran Benita</td></tr><tr><td>Ranier Vilela</td></tr><tr><td>Renan Davanzo</td></tr><tr><td>Renli Zou</td></tr><tr><td>Renzo Dani</td></tr><tr><td>Richard Guo</td></tr><tr><td>Richard Neill</td></tr><tr><td>Rick de Jager</td></tr><tr><td>Rintaro Ikeda</td></tr><tr><td>Rithvika Devisetti</td></tr><tr><td>Robert Haas</td></tr><tr><td>Robert Pang</td></tr><tr><td>Robert Treat</td></tr><tr><td>Rogers Wang</td></tr><tr><td>Rohit Prasad</td></tr><tr><td>Roman Khapov</td></tr><tr><td>Ronan Dunklau</td></tr><tr><td>Ruben Ruiz</td></tr><tr><td>Rui Zhao</td></tr><tr><td>Ruikai Peng</td></tr><tr><td>Runyuan He</td></tr><tr><td>Ruohang Feng</td></tr><tr><td>Rustam Allakov</td></tr><tr><td>Rustam Khamidullin</td></tr><tr><td>Ryan Bird</td></tr><tr><td>Ryo Kanbayashi</td></tr><tr><td>Ryo Matsumura</td></tr><tr><td>Sadhuprasad Patro</td></tr><tr><td>Sahitya Chandra</td></tr><tr><td>Sajeeb Lohani</td></tr><tr><td>Sami Imseih</td></tr><tr><td>Samuel Thibault</td></tr><tr><td>Sandeep Thakkar</td></tr><tr><td>Sandro Santilli</td></tr><tr><td>Sanjaya Waruna</td></tr><tr><td>Sarath Kumar</td></tr><tr><td>Satya Narlapuram</td></tr><tr><td>Satyanarayana Narlapuram</td></tr><tr><td>Sehrope Sarkuni</td></tr><tr><td>Semih Dogan</td></tr><tr><td>Sergei Glukhov</td></tr><tr><td>Sergei Kornilov</td></tr><tr><td>Sergei Patiakin</td></tr><tr><td>Sergey Fukanchik</td></tr><tr><td>Sergey Koposov</td></tr><tr><td>Sergey Prokhorenko</td></tr><tr><td>Sergey Shinderuk</td></tr><tr><td>Sergey Soloviev</td></tr><tr><td>Sergey Tatarintsev</td></tr><tr><td>Sergey Zhuravlev</td></tr><tr><td>Shengbin Zhao</td></tr><tr><td>Shenhao Wang</td></tr><tr><td>Shihao Zhong</td></tr><tr><td>Shinya Kato</td></tr><tr><td>Shinya Sugamoto</td></tr><tr><td>Shishir Sharma</td></tr><tr><td>Shixin Wang</td></tr><tr><td>Shiyu Qin</td></tr><tr><td>Shlok Kyal</td></tr><tr><td>Shruthi Gowda</td></tr><tr><td>Shubham Khanna</td></tr><tr><td>Shveta Malik</td></tr><tr><td>Siddharth Kothari</td></tr><tr><td>Sirisha Chamarthi</td></tr><tr><td>Solaimurugan V</td></tr><tr><td>Songjin Zhou</td></tr><tr><td>Sophie Alpert</td></tr><tr><td>Soumya S Murali</td></tr><tr><td>Srinath Reddy Sadipiralla</td></tr><tr><td>Srirama Kucherlapati</td></tr><tr><td>Stepan Neretin</td></tr><tr><td>Stephan Springl</td></tr><tr><td>Stéphane Schildknecht</td></tr><tr><td>Stephane Tachoires</td></tr><tr><td>Stephen Frost</td></tr><tr><td>Steve Baldwin</td></tr><tr><td>Steve Lau</td></tr><tr><td>Steven Niu</td></tr><tr><td>Stolpovskikh Danil</td></tr><tr><td>Sungwoo Chang</td></tr><tr><td>Sunil S</td></tr><tr><td>Surya Poondla</td></tr><tr><td>Suyang Zhong</td></tr><tr><td>Sven Klemm</td></tr><tr><td>Swirl Smog Dowry</td></tr><tr><td>Sylvie Mayer</td></tr><tr><td>Taiki Koshino</td></tr><tr><td>Takamichi Osumi</td></tr><tr><td>Tan Yang</td></tr><tr><td>Tan Zhen</td></tr><tr><td>Tatsuhito Kasahara</td></tr><tr><td>Tatsuo Ishii</td></tr><tr><td>Tatsuro Yamada</td></tr><tr><td>Tatsuya Kawata</td></tr><tr><td>Temuri Doghonadze</td></tr><tr><td>Tender Wang</td></tr><tr><td>Tenglong Gu</td></tr><tr><td>Thom Brown</td></tr><tr><td>Thomas Gabriel de Medeiros Silva</td></tr><tr><td>Thomas Kellerer</td></tr><tr><td>Thomas Munro</td></tr><tr><td>Tianchen Zhang</td></tr><tr><td>Tiancheng Ge</td></tr><tr><td>Tim Wood</td></tr><tr><td>Timur Magomedov</td></tr><tr><td>Tingchuan Sun</td></tr><tr><td>Tobias Bussmann</td></tr><tr><td>Todd Lang</td></tr><tr><td>Todd Liebenschutz-Jones</td></tr><tr><td>Tom Lane</td></tr><tr><td>Tomas Vondra</td></tr><tr><td>Tomer Fichman</td></tr><tr><td>Torsten Förtsch</td></tr><tr><td>Torsten Rupp</td></tr><tr><td>Tristan Partin</td></tr><tr><td>Tushar Ahuja</td></tr><tr><td>Tyler Smart</td></tr><tr><td>Ulisses de Mello dos Santos</td></tr><tr><td>Vaibhav Dalvi</td></tr><tr><td>Vaibhav Jain</td></tr><tr><td>Vaibhave Sekar</td></tr><tr><td>Valery Gubanov</td></tr><tr><td>Varik Matevosyan</td></tr><tr><td>Vasuki M</td></tr><tr><td>Victor Yegorov</td></tr><tr><td>Vignesh C</td></tr><tr><td>Vik Fearing</td></tr><tr><td>Viktor Holmberg</td></tr><tr><td>Viktor Leis</td></tr><tr><td>Vinod Sridharan</td></tr><tr><td>Vishal Prasanna</td></tr><tr><td>Vismay Tiwari</td></tr><tr><td>Vitaly Davydov</td></tr><tr><td>Vlad Lesin</td></tr><tr><td>Vladimir Tokarev</td></tr><tr><td>Walid Ibrahim</td></tr><tr><td>Wenhui Qiu</td></tr><tr><td>Xiangyu Liang</td></tr><tr><td>Xiaohui Liu</td></tr><tr><td>Xiaopeng Wang</td></tr><tr><td>Xing Guo</td></tr><tr><td>Xingbin She</td></tr><tr><td>Xingwang Xiang</td></tr><tr><td>Xueyu Gao</td></tr><tr><td>Xuneng Zhou</td></tr><tr><td>Xunqi Hu</td></tr><tr><td>Yang Zhu</td></tr><tr><td>Yanjie Zhao</td></tr><tr><td>Yanliang Lei</td></tr><tr><td>Yaroslav Saburov</td></tr><tr><td>Yaroslav Syrytsia</td></tr><tr><td>Yasuo Honda</td></tr><tr><td>Yi Ding</td></tr><tr><td>Yilin Zhang</td></tr><tr><td>Yingying Chen</td></tr><tr><td>Yiyang Liu</td></tr><tr><td>Yonghao Lee</td></tr><tr><td>Yonghwa Lee</td></tr><tr><td>Yu Wang</td></tr><tr><td>Yuan Li</td></tr><tr><td>Yuanchao Zhang</td></tr><tr><td>Yuanzhou Yang</td></tr><tr><td>Yuchen Li</td></tr><tr><td>Yuefei Shi</td></tr><tr><td>Yuelin Wang</td></tr><tr><td>Yugo Nagata</td></tr><tr><td>Yuhang Qiu</td></tr><tr><td>Yuhang Wu</td></tr><tr><td>Yura Sokolov</td></tr><tr><td>Yuri Zamyatin</td></tr><tr><td>Yuxiao Guo</td></tr><tr><td>Zane Duffield</td></tr><tr><td>Zechman, Derek S</td></tr><tr><td>Zengqi Gao</td></tr><tr><td>Zepeng Zhang</td></tr><tr><td>Zexin Li</td></tr><tr><td>Zhang Hu</td></tr><tr><td>Zhang Mingli</td></tr><tr><td>Zheng Tao</td></tr><tr><td>Zheng Wang</td></tr><tr><td>Zheng Yu</td></tr><tr><td>Zhenpeng Lin</td></tr><tr><td>Zhenwei Shang</td></tr><tr><td>Zhibai Song</td></tr><tr><td>Zhibin Wang</td></tr><tr><td>Zhihong Yu</td></tr><tr><td>Zhijie Hou</td></tr><tr><td>Zhiyuan Su</td></tr><tr><td>Zhou Digoal</td></tr><tr><td>Zizhen Qiao</td></tr><tr><td>Zizhuan Liu</td></tr><tr><td>Zsolt Parragi</td></tr></table>

---

原文：[PostgreSQL 19.0 Documentation](https://www.postgresql.org/docs/19/release-19.html)（英文原文，待翻譯；擷取日期：2026-12-01）
