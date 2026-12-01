# I/O 計時參數

[返回累計查詢與索引統計資訊](runtime-config-statistics.md#runtime-config-cumulative-statistics)。

<a id="GUC-TRACK-IO-TIMING"></a>

## `track_io_timing` (`boolean`) <a id="id-1.6.6.12.2.3.5.1.3"></a> [#](#guc-track-io-timing) <a href="#guc-track-io-timing" id="guc-track-io-timing"></a>

啟用資料庫 I/O 等待的計時。此參數預設為
關閉，因為它會反覆向作業系統查詢
目前時間，在某些平台上可能造成顯著額外負擔。
你可以使用 [pg_test_timing](../../reference/reference-server/pgtesttiming.md) 工具
來測量你的系統上計時功能的額外負擔。
I/O 計時資訊會顯示在
[`pg_stat_database`](../monitoring/monitoring-stats/monitoring-pg-stat-database-view.md#monitoring-pg-stat-database-view)、
[`pg_stat_io`](../monitoring/monitoring-stats.md#monitoring-pg-stat-io-view)（若 `object`
不是 `wal`）、在使用
[`pg_stat_get_backend_io()`](../monitoring/monitoring-stats.md#PG-STAT-GET-BACKEND-IO) 函式的輸出中（若
`object` 不是 `wal`）、在使用 `BUFFERS`
選項時 [EXPLAIN](../../reference/sql-commands/sql-explain.md) 的輸出中、在使用
`VERBOSE` 選項時 [VACUUM](../../reference/sql-commands/sql-vacuum.md) 的輸出中、
在設定 [log_autovacuum_min_duration](runtime-config-logging.md#GUC-LOG-AUTOVACUUM-MIN-DURATION)
時由 autovacuum 針對自動 vacuum 與自動 analyze 輸出，
以及在 [pg_stat_statements](../../appendixes/contrib/pgstatstatements.md) 中。
只有超級使用者以及具備相應 `SET`
權限的使用者可以變更此設定。

<a id="GUC-TRACK-WAL-IO-TIMING"></a>

## `track_wal_io_timing` (`boolean`) <a id="id-1.6.6.12.2.3.6.1.3"></a> [#](#guc-track-wal-io-timing) <a href="#guc-track-wal-io-timing" id="guc-track-wal-io-timing"></a>

啟用 WAL I/O 等待的計時。此參數預設為關閉，
因為它會反覆向作業系統查詢目前時間，
在某些平台上可能造成顯著額外負擔。
你可以使用 pg_test_timing 工具
來測量你的系統上計時功能的額外負擔。
I/O 計時資訊會顯示在
`object` 為 `wal` 的
[`pg_stat_io`](../monitoring/monitoring-stats.md#monitoring-pg-stat-io-view) 中，以及
`object` 為 `wal` 時
[`pg_stat_get_backend_io()`](../monitoring/monitoring-stats.md#PG-STAT-GET-BACKEND-IO) 函式的輸出中。
只有超級使用者以及具備相應 `SET`
權限的使用者可以變更此設定。

---

原文：[PostgreSQL 18.6 Documentation](https://www.postgresql.org/docs/18/runtime-config-statistics.html)（原文版本：18.6；核對日期：2026-09-22）
