<a id="RELEASE-19"></a>

# E.1. 19 版 [#](#e.1.-release-19) <a href="#e.1.-release-19" id="e.1.-release-19"></a>

<dl class="toc"><dt><span class="sect2"><a href="#e.1.1.-overview">E.1.1. 概覽</a></span></dt><dt><span class="sect2"><a href="#e.1.2.-migration-to-version-19">E.1.2. 遷移至 19 版</a></span></dt><dt><span class="sect2"><a href="#e.1.3.-changes">E.1.3. 變更內容</a></span></dt><dt><span class="sect2"><a href="#e.1.4.-acknowledgments">E.1.4. 致謝</a></span></dt></dl>

**發佈日期：** 2026-11-19

<a id="RELEASE-19-HIGHLIGHTS"></a>

### E.1.1. 概覽 [#](#e.1.1.-overview) <a href="#e.1.1.-overview" id="e.1.1.-overview"></a>

PostgreSQL 19 包含許多新功能與改進，包括：

* 新的 [REPACK](../../reference/sql-commands/sql-repack.md "REPACK") 指令，可以回收磁碟空間並重新組織資料表內容，進而提升查詢效能。`REPACK (CONCURRENTLY)` 可以在不阻擋資料表讀寫的情況下進行重新整理。
* 用於控制查詢規劃器決策的 [pg_plan_advice](../contrib/pgplanadvice.md "F.30. pg_plan_advice — help the planner get the right plan") 擴充功能，以及依查詢自動套用計畫建議的 [pg_stash_advice](../contrib/pgstashadvice.md "F.33. pg_stash_advice — store and automatically apply plan advice") 擴充功能。
* 多方面的效能提升，包括自動調整 I/O 工作程序的數量、更快的外鍵檢查，以及更多規劃與執行上的最佳化。
* 當 [wal_level](https://www.postgresql.org/docs/19/runtime-config-wal.html#GUC-WAL-LEVEL) 設為 `replica` 時，現在不必重新啟動伺服器即可啟用邏輯複寫。
* [序列值](../../server-administration/logical-replication/logical-replication-sequences.md "29.7. Replicating Sequences")的邏輯複寫。
* 透過新的 [WAIT](../../reference/sql-commands/sql-wait.md "WAIT") 指令，在待命伺服器上支援「讀取自身寫入」（read-your-writes）一致性。
* [資料表索引的平行自動清理](https://www.postgresql.org/docs/19/runtime-config-vacuum.html#GUC-AUTOVACUUM-MAX-PARALLEL-WORKERS)，以及透過新評分系統進行的[自動清理優先排序](https://www.postgresql.org/docs/19/routine-vacuuming.html#AUTOVACUUM-PRIORITY "24.1.6.1. Autovacuum Prioritization")。

上述項目以及 PostgreSQL 19 的其他新功能，在以下各節中有更詳細的說明。

<a id="RELEASE-19-MIGRATION"></a>

### E.1.2. 遷移至 19 版 [#](#e.1.2.-migration-to-version-19) <a href="#e.1.2.-migration-to-version-19" id="e.1.2.-migration-to-version-19"></a>

想從任何先前版本遷移資料的使用者，必須使用 [pg_dumpall](../../reference/reference-client/app-pg-dumpall.md "pg_dumpall") 進行傾印／還原，或使用 [pg_upgrade](../../reference/reference-server/pgupgrade.md "pg_upgrade")，或使用邏輯複寫。關於遷移至新主要版本的一般資訊，請參閱[第 18.6 節](../../server-administration/runtime/upgrading.md "18.6. Upgrading a PostgreSQL Cluster")。

19 版包含一些可能影響與先前版本相容性的變更。請注意以下不相容之處：

* 新增伺服器變數 [`password_expiration_warning_threshold`](https://www.postgresql.org/docs/19/runtime-config-connection.html#GUC-PASSWORD-EXPIRATION-WARNING-THRESHOLD)，用於警告密碼即將到期 (Gilles Darold, Nathan Bossart) [§](https://postgr.es/c/1d92e0c2c)

  預設的警告期間為七天。
* 在 MD5 密碼認證成功後發出警告 (Nathan Bossart) [§](https://postgr.es/c/bc60ee860)

  可以透過伺服器變數 [`md5_password_warnings`](https://www.postgresql.org/docs/19/runtime-config-connection.html#GUC-MD5-PASSWORD-WARNINGS) 停用此警告。MD5 密碼已在 PostgreSQL 18 中標示為棄用。
* 移除 RADIUS 支援 (Thomas Munro) [§](https://postgr.es/c/a1643d40b)

  PostgreSQL 只支援透過 UDP 使用 RADIUS，而這種方式有無法修正的安全問題。
* 強制資料庫伺服器中的 [`standard_conforming_strings`](https://www.postgresql.org/docs/19/runtime-config-compatible.html#GUC-STANDARD-CONFORMING-STRINGS) 一律為 `on` (Tom Lane) [§](https://postgr.es/c/457620845)

  使用 PostgreSQL 19 之前版本的 [pg_dump](../../reference/reference-client/app-pgdump.md "pg_dump") 或 [pg_dumpall](../../reference/reference-client/app-pg-dumpall.md "pg_dumpall")、並在 `standard_conforming_strings = off` 下建立的傾印，將無法正確載入 PostgreSQL 19 及之後版本的伺服器。使用者應使用 PostgreSQL 19 或之後版本的這些應用程式建立傾印，或使用 `standard_conforming_strings = on`。

  為了與舊伺服器相容，用戶端應用程式仍支援與 `standard_conforming_strings = off` 的伺服器搭配運作。伺服器變數 `escape_string_warning` 因不再需要而已移除。
* 不允許資料庫、角色及資料表空間名稱中包含歸位字元與換行字元 (Mahendra Singh Thalor) [§](https://postgr.es/c/b380a56a3)

  [pg_upgrade](../../reference/reference-server/pgupgrade.md "pg_upgrade") 也會拒絕升級使用這類名稱的叢集。此變更是為了避免安全問題。
* 將 [`inet`](../../the-sql-language/datatype/datatype-net-types.md "8.9. Network Address Types") 與 [`cidr`](../../the-sql-language/datatype/datatype-net-types.md "8.9. Network Address Types") 資料型別的預設索引運算子類別從 [btree_gist](../contrib/btree-gist.md "F.8. btree_gist — GiST operator classes with B-tree behavior") 改為 [GiST](../../internals/indextypes/gist.md "65.2. GiST Indexes") (Tom Lane) [§](https://postgr.es/c/b3b0b4571) [§](https://postgr.es/c/b352d3d80)

  [btree_gist](../contrib/btree-gist.md "F.8. btree_gist — GiST operator classes with B-tree behavior") 的 `inet`／`cidr` 運算子類別有缺陷，因為它們可能會排除應該回傳的資料列。[pg_upgrade](../../reference/reference-server/pgupgrade.md "pg_upgrade") 會拒絕升級含有 [btree_gist](../contrib/btree-gist.md "F.8. btree_gist — GiST operator classes with B-tree behavior") `inet`／`cidr` 索引的叢集。
* 不允許在 [`COPY FROM ... WHERE`](../../reference/sql-commands/sql-copy.md "COPY") 中使用系統欄位 (Tom Lane) [§](https://postgr.es/c/21c69dc73)

  這類欄位的值沒有明確的定義。
* 變更未回傳任何資料列的 [`json_array()`](../../the-sql-language/functions/functions-json.md "9.17. JSON Functions and Operators") 呼叫，使其回傳空的 JSON 陣列 (Richard Guo) [§](https://postgr.es/c/8d829f5a0)

  先前會回傳 `NULL`。
* 讓交易將其 `READ ONLY` 與 `DEFERRABLE` 狀態傳遞給 [postgres_fdw](../contrib/postgres-fdw.md "F.40. postgres_fdw — access data stored in external PostgreSQL servers") 工作階段 (Etsuro Fujita) [§](https://postgr.es/c/de28140de)

  這表示 `READ ONLY` 交易不能再修改由 [postgres_fdw](../contrib/postgres-fdw.md "F.40. postgres_fdw — access data stored in external PostgreSQL servers") 工作階段處理的資料列。
* 將 [`max_locks_per_transaction`](https://www.postgresql.org/docs/19/runtime-config-locks.html#GUC-MAX-LOCKS-PER-TRANSACTION) 的預設值從 64 改為 128 (Heikki Linnakangas) [§](https://postgr.es/c/79534f906)

  鎖的大小配置方式已經改變，因此實際上設定值現在必須加倍，才能與先前版本的容量相符。
* 移除伺服器變數 `io_workers` (Thomas Munro) [§](https://postgr.es/c/d1c01b79d)

  它已由四個新變數取代；請參閱[第 E.1.3.1.2 節](https://www.postgresql.org/docs/19/release-19.html#RELEASE-19-PERFORMANCE "E.1.3.1.2. General Performance")。
* 將 [JIT](../../server-administration/jit/README.md "Chapter 30. Just-in-Time Compilation (JIT)") 改為預設停用 (Jelte Fennema-Nio) [§](https://postgr.es/c/7f8c88c2b)

  先前 JIT 預設為啟用，並依最佳化器的成本決定是否啟動，但這種成本計算已被認定不可靠。此變更使得執行大量大型分析查詢的站台，需要手動啟用 JIT。
* 讓[平行清理](https://www.postgresql.org/docs/19/routine-vacuuming.html#PARALLEL-VACUUM "24.1.7. Parallel Vacuum")的領導程序與工作程序共用以成本為基礎的清理延遲上限 (Bharath Rupireddy) [§](https://postgr.es/c/8628df889)

  先前每個工作程序只依自身產生的成本休眠，因此平行清理可能消耗 [`vacuum_cost_limit`](https://www.postgresql.org/docs/19/runtime-config-vacuum.html#GUC-VACUUM-COST-LIMIT) 所設預算的數倍。此變更之後，啟用平行工作程序與以成本為基礎之延遲的 [`VACUUM`](../../reference/sql-commands/sql-vacuum.md "VACUUM")，可能會比先前版本執行得慢。
* 將系統檢視表 [`pg_stat_subscription_stats`](https://www.postgresql.org/docs/19/monitoring-stats.html#PG-STAT-SUBSCRIPTION-STATS "Table 27.20. pg_stat_subscription_stats View") 中的欄位 `sync_error_count` 改名為 `sync_table_error_count` (Vignesh C) [§](https://postgr.es/c/3edaf29fa)

  由於序列錯誤現在會分開追蹤，因此必須進行此變更。
* 將等待事件*類型* `BUFFERPIN` 改名為 `BUFFER`，並將等待事件 `BufferPin` 改名為 `BufferCleanup` (Andres Freund) [§](https://postgr.es/c/6c5c393b7)
* 移除等待事件 `BufferContent`，並新增更精確的等待事件 `BufferShared`、`BufferShareExclusive` 及 `BufferExclusive` (Andres Freund) [§](https://postgr.es/c/fcb9c977a)
* 變更索引存取方法處理函式，改用靜態的 [`IndexAmRoutines`](../../internals/indexam/README.md "Chapter 63. Index Access Method Interface Definition") 結構，而非動態配置的結構 (Matthias van de Meent) [§](https://postgr.es/c/bc6374cd7)
* 移除最佳化器掛鉤 get_relation_info_hook，並新增位置更恰當的掛鉤 build_simple_rel_hook (Robert Haas) [§](https://postgr.es/c/91f33a2ae)
* 變更 [psql](../../reference/reference-client/app-psql.md "psql") 的 `\crosstabview` 指令，使其遵循 `\pset null` 設定 (Chao Li) [§](https://postgr.es/c/4df5fe383)
* 變更[全文檢索](../../the-sql-language/textsearch/README.md "Chapter 12. Full Text Search")與 [pg_trgm](../contrib/pgtrgm.md "F.37. pg_trgm — support for similarity of text using trigram matching")，在剖析文字時使用資料庫的語系提供者進行字元分類 (Jeff Davis) [§](https://postgr.es/c/e113f9c102b)

  先前不論語系提供者為何，都使用 libc 分類字元。在語系提供者不是 libc（例如 `ICU`、`builtin`）的資料庫中，若透過該語系提供者設定的語系行為與資料庫設定的 `LC_CTYPE` 不同，特別是 LC_CTYPE 為 `C` 時，某些全文檢索與 pg_trgm 函式的輸出可能會改變。使用 [pg_upgrade](../../reference/reference-server/pgupgrade.md "pg_upgrade") 升級這類資料庫時，建議在升級後重建所有使用全文檢索與 pg_trgm 的索引，並重新計算所有已儲存的 `tsvector` 值。
* 變更 [fuzzystrmatch](../contrib/fuzzystrmatch.md "F.16. fuzzystrmatch — determine string similarities and distance") 函式處理非 ASCII 字元的方式 (Peter Eisentraut, Jeff Davis) [§](https://postgr.es/c/e39ece034) [§](https://postgr.es/c/b96a9fd76f3)

  `dmetaphone()` 與 `dmetaphone_alt()` 現在會使用資料庫的預設定序將輸入轉為大寫，而不是一律使用 libc；`soundex()`、`metaphone()` 與 `difference()` 現在只將 ASCII 字母視為字母。使用 [pg_upgrade](../../reference/reference-server/pgupgrade.md "pg_upgrade") 升級時，建議在升級後重建所有使用這些函式的索引。
* 移除 `MULE_INTERNAL` 編碼 (Thomas Munro) [§](https://postgr.es/c/77645d44e)

  這種編碼很複雜且很少使用。使用此編碼的資料庫，需要以不同的編碼進行傾印與還原。

<a id="RELEASE-19-CHANGES"></a>

### E.1.3. 變更內容 [#](#e.1.3.-changes) <a href="#e.1.3.-changes" id="e.1.3.-changes"></a>

以下詳細說明 PostgreSQL 19 與前一個主要版本之間的變更。

<a id="RELEASE-19-SERVER"></a>

#### E.1.3.1. 伺服器 [#](#e.1.3.1.-server) <a href="#e.1.3.1.-server" id="e.1.3.1.-server"></a>

<a id="RELEASE-19-OPTIMIZER"></a>

##### E.1.3.1.1. 最佳化器 [#](https://www.postgresql.org/docs/19/release-19.html#RELEASE-19-OPTIMIZER)

* 允許在沒有 NULL 時，將 `NOT IN` 子句轉換為更有效率的 `ANTI JOIN` (Richard Guo) [§](https://postgr.es/c/383eb21eb)
* 允許將更多 `LEFT JOIN` 轉換為 `ANTI JOIN` (Tender Wang, Richard Guo) [§](https://postgr.es/c/cf74558fe)
* 允許對內側唯一的 `ANTI JOIN` 使用 Memoize (Richard Guo) [§](https://postgr.es/c/0da29e4cb)
* 允許部分彙總處理在聯結之前執行 (Richard Guo, Antonin Houska) [§](https://postgr.es/c/8e1185910) [§](https://postgr.es/c/bd94845e8) [§](https://postgr.es/c/3a08a2a8b)

  這可以減少需要處理的資料列數。
* 改善雜湊聯結對聯結鍵為 `NULL` 之元組的處理 (Tom Lane) [§](https://postgr.es/c/1811f1af9)
* 改善半聯結的規劃 (Richard Guo) [§](https://postgr.es/c/24225ad9a)
* 允許 Append 與 MergeAppend 考慮明確的增量排序 (Richard Guo) [§](https://postgr.es/c/55a780e94)
* 在常數摺疊期間將 [`IS [NOT] DISTINCT FROM NULL`](https://www.postgresql.org/docs/19/functions-comparison.html#FUNCTIONS-COMPARISON-PRED-TABLE "Table 9.2. Comparison Predicates") 轉換為 `IS [NOT] NULL` (Richard Guo) [§](https://postgr.es/c/f41ab5157)

  後者的形式比較容易最佳化。
* 當輸入經證明不可能為 null 時，將 [`IS [NOT] DISTINCT FROM`](https://www.postgresql.org/docs/19/functions-comparison.html#FUNCTIONS-COMPARISON-PRED-TABLE "Table 9.2. Comparison Predicates") 簡化為相等／不相等運算子 (Richard Guo) [§](https://postgr.es/c/0a3796125)
* 在最佳化器中提早對 *`var`* `IS [NOT] NULL` 進行常數摺疊 (Richard Guo) [§](https://postgr.es/c/e2debb643)

  這讓後續的最佳化成為可能。
* 簡化 [`COALESCE()`](https://www.postgresql.org/docs/19/functions-conditional.html#FUNCTIONS-COALESCE-NVL-IFNULL "9.19.2. COALESCE") 與 `ROW(...) IS [NOT] NULL`，以避免對不必要的引數求值 (Richard Guo) [§](https://postgr.es/c/10c4fe074) [§](https://postgr.es/c/cb7b7ec7a)
* 當輸入經證明不可能為 null 時，將 `IS [NOT] TRUE/FALSE/UNKNOWN` 簡化為一般的布林運算式 (Richard Guo) [§](https://postgr.es/c/0aaf0de7f)
* 加快最佳化器統計目標較大時的聯結選擇度計算 (Ilia Evdokimov, David Geier) [§](https://postgr.es/c/057012b20)
* 為回傳布林值的函式加入適當的最佳化器統計資訊 (Tom Lane) [§](https://postgr.es/c/1eccb9315)
* 允許對虛擬產生欄位建立[延伸統計資訊](../../reference/sql-commands/sql-createstatistics.md "CREATE STATISTICS") (Yugo Nagata) [§](https://postgr.es/c/f7f4052a4)
* 允許函式 [`pg_restore_extended_stats()`](https://www.postgresql.org/docs/19/functions-admin.html#FUNCTIONS-ADMIN-STATSMOD "Table 9.106. Database Object Statistics Manipulation Functions") 還原最佳化器的延伸統計資訊 (Corey Huinker, Michael Paquier, Chao Li) [§](https://postgr.es/c/0e80f3f88) [§](https://postgr.es/c/302879bd6) [§](https://postgr.es/c/efbebb4e8) [§](https://postgr.es/c/ba97bf9cb)
* 新增函式 [`pg_clear_extended_stats()`](https://www.postgresql.org/docs/19/functions-admin.html#FUNCTIONS-ADMIN-STATSMOD "Table 9.106. Database Object Statistics Manipulation Functions")，用於移除延伸統計資訊 (Corey Huinker, Michael Paquier) [§](https://postgr.es/c/d756fa101)
* 調整最佳化器，使其考慮部分路徑的啟動成本 (Robert Haas, Tomas Vondra) [§](https://postgr.es/c/8300d3ad4)
* 允許 [`pg_aggregate`](../../internals/catalogs/catalog-pg-aggregate.md "52.2. pg_aggregate").[`aggtransspace`](../../internals/catalogs/catalog-pg-aggregate.md "52.2. pg_aggregate") 使用負值表示記憶體用量沒有上限 (Richard Guo) [§](https://postgr.es/c/185e30426)

  最佳化器在規劃記憶體用量時會使用此資訊。

<a id="RELEASE-19-PERFORMANCE"></a>

##### E.1.3.1.2. 一般效能 [#](https://www.postgresql.org/docs/19/release-19.html#RELEASE-19-PERFORMANCE)

* 改善外鍵限制條件檢查的效能 (Junwang Zhao, Amit Langote, Chao Li) [§](https://postgr.es/c/2da86c1ef) [§](https://postgr.es/c/e484b0eea)
* 改善[非同步 I/O](https://www.postgresql.org/docs/19/runtime-config-resource.html#GUC-IO-METHOD) 對大型請求的預讀排程 (Andres Freund) [§](https://postgr.es/c/a9ee66881) [§](https://postgr.es/c/8ca147d58) [§](https://postgr.es/c/f63ca3379)
* 允許 [`io_method`](https://www.postgresql.org/docs/19/runtime-config-resource.html#GUC-IO-METHOD) 的 `worker` 方法自動控制所需的背景工作程序 (Thomas Munro) [§](https://postgr.es/c/d1c01b79d)

  新的伺服器變數為 [`io_min_workers`](https://www.postgresql.org/docs/19/runtime-config-resource.html#GUC-IO-MIN-WORKERS)、[`io_max_workers`](https://www.postgresql.org/docs/19/runtime-config-resource.html#GUC-IO-MAX-WORKERS)、[`io_worker_idle_timeout`](https://www.postgresql.org/docs/19/runtime-config-resource.html#GUC-IO-WORKER-IDLE-TIMEOUT) 及 [`io_worker_launch_interval`](https://www.postgresql.org/docs/19/runtime-config-resource.html#GUC-IO-WORKER-LAUNCH-INTERVAL)。
* 允許查詢的資料表掃描在[可見性對應表](https://www.postgresql.org/docs/19/routine-vacuuming.html#VACUUM-FOR-VISIBILITY-MAP "24.1.4. Updating the Visibility Map")中將頁面標示為全部可見 (Melanie Plageman) [§](https://postgr.es/c/b46e1e54d)

  先前只有 [`VACUUM`](../../reference/sql-commands/sql-vacuum.md "VACUUM") 與 [`COPY ... FREEZE`](../../reference/sql-commands/sql-copy.md "COPY") 能做到這一點。
* 允許[自動清理](https://www.postgresql.org/docs/19/routine-vacuuming.html#AUTOVACUUM "24.1.6. The Autovacuum Daemon")使用 [`parallel autovacuum workers`](https://www.postgresql.org/docs/19/sql-createtable.html#RELOPTION-AUTOVACUUM-PARALLEL-WORKERS)（平行自動清理工作程序） (Daniil Davydov) [§](https://postgr.es/c/1ff3180ca) [§](https://postgr.es/c/2a3d2f9f6)

  工作程序的最大數量由伺服器變數 [`autovacuum_max_parallel_workers`](https://www.postgresql.org/docs/19/runtime-config-vacuum.html#GUC-AUTOVACUUM-MAX-PARALLEL-WORKERS) 及個別資料表的儲存參數 `autovacuum_parallel_workers` 控制。
* 允許 [`TID`](../../the-sql-language/datatype/datatype-oid.md "8.19. Object Identifier Types") 範圍掃描平行化 (Cary Huang, David Rowley) [§](https://postgr.es/c/0ca3b1697)
* 使用 SIMD CPU 指令改善文字與 CSV 輸入的 [`COPY FROM`](../../reference/sql-commands/sql-copy.md "COPY") 效能 (Nazir Bilal Yavuz, Shinya Kato) [§](https://postgr.es/c/e0a3a3fd5)
* 改善 [`NOTIFY`](../../reference/sql-commands/sql-notify.md "NOTIFY")，只喚醒正在監聽指定通知的後端程序 (Joel Jacobson) [§](https://postgr.es/c/282b1cde9)

  先前大多數後端程序都會被 [`NOTIFY`](../../reference/sql-commands/sql-notify.md "NOTIFY") 喚醒。
* 讓 [`wal_compression`](https://www.postgresql.org/docs/19/runtime-config-wal.html#GUC-WAL-COMPRESSION) 等於 `on` 時使用可用的最佳 WAL 壓縮方法 (wenhui qiu) [§](https://postgr.es/c/5838806ce)

  先前一律使用 `pglz`。
* 將預設的 [TOAST](../../internals/storage/storage-toast.md "66.2. TOAST") 壓縮方法從 `pglz` 改為效率更高的 `lz4` (Euler Taveira) [§](https://postgr.es/c/34dfca293)

  這是透過變更伺服器變數 [`default_toast_compression`](https://www.postgresql.org/docs/19/runtime-config-client.html#GUC-DEFAULT-TOAST-COMPRESSION) 的預設值來達成。
* 改善內部資料列拆解（deformation）的效能 (David Rowley) [§](https://postgr.es/c/c456e3911)
* 改善重複 UTF-8 大小寫摺疊操作的效能 (Andreas Karlsson) [§](https://postgr.es/c/c4ff35f10)
* 使用串流讀取，改善雜湊索引批次刪除與 [`GIN`](../../internals/indextypes/gin.md "65.4. GIN Indexes") 索引清理的效能 (Xuneng Zhou) [§](https://postgr.es/c/bfa3c4f10) [§](https://postgr.es/c/6c228755a)
* 使用基數排序改善排序效能 (John Naylor) [§](https://postgr.es/c/ef3c3cf6d)
* 改善計時量測的效能 (Lukas Fittl, Andres Freund, David Geier) [§](https://postgr.es/c/294520c44) [§](https://postgr.es/c/16fca4825)

  這對 [`EXPLAIN (ANALYZE, TIMING)`](../../reference/sql-commands/sql-explain.md "EXPLAIN") 與 [pg_test_timing](../../reference/reference-server/pgtesttiming.md "pg_test_timing") 有益，並由伺服器變數 [`timing_clock_source`](https://www.postgresql.org/docs/19/runtime-config-resource.html#GUC-TIMING-CLOCK-SOURCE) 控制。
* 最佳化 [plpgsql](../../server-programming/plpgsql/README.md "Chapter 41. PL/pgSQL — SQL Procedural Language") 的 `SELECT simple-expression INTO` *`var`* 語法 (Tom Lane) [§](https://postgr.es/c/ce8d5fe0e)

<a id="RELEASE-19-SYSTEM-VIEWS"></a>

##### E.1.3.1.3. 系統檢視表 [#](https://www.postgresql.org/docs/19/release-19.html#RELEASE-19-SYSTEM-VIEWS)

* 新增系統檢視表 [`pg_stat_lock`](https://www.postgresql.org/docs/19/monitoring-stats.html#PG-STAT-LOCK-VIEW "Table 27.25. pg_stat_lock View") 及函式 [`pg_stat_get_lock()`](https://www.postgresql.org/docs/19/monitoring-stats.html#MONITORING-PG-STAT-LOCK-VIEW "27.2.15. pg_stat_lock")，用於回報各鎖類型的統計資訊 (Bertrand Drouvot) [§](https://postgr.es/c/4019f725f)
* 新增系統檢視表 [`pg_stat_recovery`](https://www.postgresql.org/docs/19/monitoring-stats.html#PG-STAT-RECOVERY-VIEW "Table 27.17. pg_stat_recovery View")，用於回報復原狀態 (Xuneng Zhou, Shinya Kato) [§](https://postgr.es/c/01d485b14) [§](https://postgr.es/c/2d4ead6f4)
* 新增系統檢視表 [`pg_stat_progress_repack`](https://www.postgresql.org/docs/19/progress-reporting.html#PG-STAT-PROGRESS-REPACK-VIEW "Table 27.48. pg_stat_progress_repack View")，用於回報 `REPACK`、`CLUSTER` 及 `VACUUM FULL` 的進度 (Álvaro Herrera) [§](https://postgr.es/c/ac58465e0)
* 新增系統檢視表 [`pg_stat_autovacuum_scores`](https://www.postgresql.org/docs/19/monitoring-stats.html#PG-STAT-AUTOVACUUM-SCORES-VIEW "Table 27.32. pg_stat_autovacuum_scores View")，用於回報各資料表的[自動清理](https://www.postgresql.org/docs/19/routine-vacuuming.html#AUTOVACUUM "24.1.6. The Autovacuum Daemon")詳細資訊 (Sami Imseih) [§](https://postgr.es/c/87f61f0c8)
* 在系統檢視表 [`pg_stat_progress_vacuum`](https://www.postgresql.org/docs/19/progress-reporting.html#PG-STAT-PROGRESS-VACUUM-VIEW "Table 27.50. pg_stat_progress_vacuum View") 中加入清理的啟動資訊 (Shinya Kato) [§](https://postgr.es/c/0d7895206)

  新的 `started_by` 欄位回報啟動該次清理的來源，`mode` 則表示其積極程度。
* 在系統檢視表 [`pg_stat_progress_analyze`](https://www.postgresql.org/docs/19/progress-reporting.html#PG-STAT-PROGRESS-ANALYZE-VIEW "Table 27.41. pg_stat_progress_analyze View") 中加入分析的啟動資訊 (Shinya Kato) [§](https://postgr.es/c/ab40db385)

  新的 `started_by` 欄位回報啟動該次分析的來源。
* 新增系統檢視表 [`pg_dsm_registry_allocations`](../../internals/views/view-pg-dsm-registry-allocations.md "53.8. pg_dsm_registry_allocations")，用於回報[動態共享記憶體](https://www.postgresql.org/docs/19/runtime-config-resource.html#GUC-DYNAMIC-SHARED-MEMORY-TYPE)的詳細資訊 (Florents Tselai, Nathan Bossart) [§](https://postgr.es/c/167ed8082) [§](https://postgr.es/c/f894acb24)
* 在系統檢視表 [`pg_stat_replication_slots`](https://www.postgresql.org/docs/19/monitoring-stats.html#PG-STAT-REPLICATION-SLOTS-VIEW "Table 27.15. pg_stat_replication_slots View") 中新增 `mem_exceeded_count` 欄位 (Bertrand Drouvot) [§](https://postgr.es/c/d3b6183dd)

  此欄位回報超過 [`logical_decoding_work_mem`](https://www.postgresql.org/docs/19/runtime-config-resource.html#GUC-LOGICAL-DECODING-WORK-MEM) 的次數。
* 在 [`pg_stat_replication_slots`](https://www.postgresql.org/docs/19/monitoring-stats.html#PG-STAT-REPLICATION-SLOTS-VIEW "Table 27.15. pg_stat_replication_slots View") 與 [`pg_replication_slots`](../../internals/views/view-pg-replication-slots.md "53.22. pg_replication_slots") 中加入插槽同步略過的資訊 (Shlok Kyal) [§](https://postgr.es/c/76b78721c) [§](https://postgr.es/c/e68b6adad) [§](https://postgr.es/c/5db6a344a)

  新的欄位為 `slotsync_skip_count`、`slotsync_last_skip` 及 `slotsync_skip_reason`。
* 在系統檢視表 [`pg_stat_subscription_stats`](https://www.postgresql.org/docs/19/monitoring-stats.html#MONITORING-PG-STAT-SUBSCRIPTION-STATS "27.2.10. pg_stat_subscription_stats") 中新增 `update_deleted` 欄位 (Zhijie Hou) [§](https://postgr.es/c/fd5a1a0c3)

  此欄位回報因並行刪除而忽略更新的資料列數。這需要訂閱者啟用 `retain_dead_tuples`。
* 在系統檢視表 [`pg_stat_subscription_stats`](https://www.postgresql.org/docs/19/monitoring-stats.html#PG-STAT-SUBSCRIPTION-STATS "Table 27.20. pg_stat_subscription_stats View") 中新增 `sync_seq_error_count` 欄位，用於回報序列同步錯誤 (Vignesh C) [§](https://postgr.es/c/f6a4c498d) [§](https://postgr.es/c/3edaf29fa)
* 在系統檢視表 [`pg_stat_all_tables`](https://www.postgresql.org/docs/19/monitoring-stats.html#PG-STAT-ALL-TABLES-VIEW "Table 27.31. pg_stat_all_tables View")、[`pg_stat_all_indexes`](https://www.postgresql.org/docs/19/monitoring-stats.html#PG-STAT-ALL-INDEXES-VIEW "Table 27.33. pg_stat_all_indexes View") 及 [`pg_statio_all_sequences`](https://www.postgresql.org/docs/19/monitoring-stats.html#PG-STATIO-ALL-SEQUENCES-VIEW "Table 27.36. pg_statio_all_sequences View") 中新增 `stats_reset` 欄位 (Bertrand Drouvot, Sami Imseih, Shihao Zhong) [§](https://postgr.es/c/a5b543258)

  此欄位也會出現在 `sys` 與 `user` 檢視表變體中。
* 在系統檢視表 [`pg_stat_user_functions`](https://www.postgresql.org/docs/19/monitoring-stats.html#PG-STAT-USER-FUNCTIONS-VIEW "Table 27.37. pg_stat_user_functions View") 與 [`pg_stat_database_conflicts`](https://www.postgresql.org/docs/19/monitoring-stats.html#PG-STAT-DATABASE-CONFLICTS-VIEW "Table 27.30. pg_stat_database_conflicts View") 中新增 `stats_reset` 欄位 (Bertrand Drouvot, Shihao Zhong) [§](https://postgr.es/c/b71bae41a) [§](https://postgr.es/c/8fe315f18)
* 在系統檢視表 [`pg_available_extensions`](../../internals/views/view-pg-available-extensions.md "53.3. pg_available_extensions") 與 [`pg_available_extension_versions`](../../internals/views/view-pg-available-extension-versions.md "53.4. pg_available_extension_versions") 中新增 `location` 欄位，用於回報擴充功能所在的檔案系統目錄 (Matheus Alcantara) [§](https://postgr.es/c/f3c9e341c)
* 在系統檢視表 [`pg_stat_progress_basebackup`](https://www.postgresql.org/docs/19/progress-reporting.html#PG-STAT-PROGRESS-BASEBACKUP-VIEW "Table 27.52. pg_stat_progress_basebackup View") 中新增 `backup_type` 欄位，用於回報備份類型 (Shinya Kato) [§](https://postgr.es/c/deb674454)

  可能的值為 `full` 或 `incremental`。
* 在系統檢視表欄位 [`pg_stat_wal_receiver`](https://www.postgresql.org/docs/19/monitoring-stats.html#PG-STAT-WAL-RECEIVER-VIEW "Table 27.16. pg_stat_wal_receiver View").[`status`](https://www.postgresql.org/docs/19/monitoring-stats.html#PG-STAT-WAL-RECEIVER-VIEW "Table 27.16. pg_stat_wal_receiver View") 中新增 `connecting` 值 (Xuneng Zhou) [§](https://postgr.es/c/a36164e74)
* 新增全頁映像寫入 WAL 的位元組數回報 (Shinya Kato) [§](https://postgr.es/c/f9a09aa29)

  可透過系統檢視表 [`pg_stat_wal`](https://www.postgresql.org/docs/19/monitoring-stats.html#PG-STAT-WAL-VIEW "Table 27.28. pg_stat_wal View") 及函式 [`pg_stat_get_backend_wal()`](https://www.postgresql.org/docs/19/monitoring-stats.html#PG-STAT-GET-BACKEND-WAL) 取得。
* 在系統檢視表 [`pg_stats`](../../internals/views/view-pg-stats.md "53.31. pg_stats")、[`pg_stats_ext`](../../internals/views/view-pg-stats-ext.md "53.32. pg_stats_ext") 及 [`pg_stats_ext_exprs`](../../internals/views/view-pg-stats-ext-exprs.md "53.33. pg_stats_ext_exprs") 中新增欄位 (Corey Huinker) [§](https://postgr.es/c/3b88e50d6)

  在 [`pg_stats`](../../internals/views/view-pg-stats.md "53.31. pg_stats") 中加入資料表 `OID` 與屬性編號欄位，並在另外兩個檢視表中加入資料表 `OID` 與統計物件 `OID` 欄位。
* 在系統檢視表 [`pg_stats_ext_exprs`](../../internals/views/view-pg-stats-ext-exprs.md "53.33. pg_stats_ext_exprs") 中加入範圍型別[延伸統計資訊](../../reference/sql-commands/sql-createstatistics.md "CREATE STATISTICS")的相關資訊 (Corey Huinker, Michael Paquier) [§](https://postgr.es/c/307447e6d)

<a id="RELEASE-19-MONITORING"></a>

##### E.1.3.1.4. 監控 [#](https://www.postgresql.org/docs/19/release-19.html#RELEASE-19-MONITORING)

* 允許依程序類型指定 [`log_min_messages`](https://www.postgresql.org/docs/19/runtime-config-logging.html#GUC-LOG-MIN-MESSAGES) 的日誌等級 (Euler Taveira) [§](https://postgr.es/c/38e0190ce)

  新的格式為 *`type`*:*`level`*。不含冒號的值會控制所有程序類型，以維持向下相容。
* 新增伺服器變數 [`log_autoanalyze_min_duration`](https://www.postgresql.org/docs/19/runtime-config-logging.html#GUC-LOG-AUTOANALYZE-MIN-DURATION)，用於記錄[自動清理](https://www.postgresql.org/docs/19/routine-vacuuming.html#AUTOVACUUM "24.1.6. The Autovacuum Daemon")所執行之長時間分析操作 (Shinya Kato) [§](https://postgr.es/c/dd3ae3783)

  伺服器變數 [`log_autovacuum_min_duration`](https://www.postgresql.org/docs/19/runtime-config-logging.html#GUC-LOG-AUTOVACUUM-MIN-DURATION) 現在只控制自動清理所執行之清理操作的日誌記錄。
* 預設啟用伺服器變數 [`log_lock_waits`](https://www.postgresql.org/docs/19/runtime-config-logging.html#GUC-LOG-LOCK-WAITS) (Laurenz Albe) [§](https://postgr.es/c/2aac62be8)
* 新增伺服器變數 [`debug_print_raw_parse`](https://www.postgresql.org/docs/19/runtime-config-logging.html#GUC-DEBUG-PRINT-RAW-PARSE)，用於記錄原始剖析樹 (Chao Li) [§](https://postgr.es/c/06473f5a3)

  以除錯等級三或更高等級啟動伺服器時，也會啟用此功能。
* 讓來自遠端伺服器的訊息在伺服器日誌中以與本地伺服器訊息相同的格式呈現 (Vignesh C) [§](https://postgr.es/c/112faf137)

  這包括複寫、[postgres_fdw](../contrib/postgres-fdw.md "F.40. postgres_fdw — access data stored in external PostgreSQL servers") 及 [dblink](../contrib/dblink.md "F.11. dblink — connect to other PostgreSQL databases") 伺服器。
* 在 [`VACUUM`](../../reference/sql-commands/sql-vacuum.md "VACUUM") 與 [`ANALYZE`](../../reference/sql-commands/sql-analyze.md "ANALYZE") 的日誌中加入 WAL [全頁寫入](https://www.postgresql.org/docs/19/runtime-config-wal.html#GUC-FULL-PAGE-WRITES)位元組數的回報 (Shinya Kato) [§](https://postgr.es/c/ad25744f4)
* 為透過管道、檔案或程式進行的 [`COPY FROM/TO`](../../reference/sql-commands/sql-copy.md "COPY") 新增 IO 等待事件 (Nikolay Samokhvalov) [§](https://postgr.es/c/e05a24c2d)
* 為 [commit_delay](https://www.postgresql.org/docs/19/runtime-config-wal.html#GUC-COMMIT-DELAY) 以及 WAL 寫入與刷寫的 [LSN](../../server-administration/wal/wal-internals.md "28.6. WAL Internals") 新增等待事件 (Xuneng Zhou) [§](https://postgr.es/c/7a39f43d8) [§](https://postgr.es/c/3cb5808bd)
* 讓 [`pg_get_sequence_data()`](https://www.postgresql.org/docs/19/functions-sequence.html#FUNC-PG-GET-SEQUENCE-DATA) 回傳序列頁面的 [LSN](../../server-administration/wal/wal-internals.md "28.6. WAL Internals") (Vignesh C) [§](https://postgr.es/c/b93172ca5)
* 新增函式 [`pg_get_multixact_stats()`](https://www.postgresql.org/docs/19/functions-info.html#FUNCTIONS-INFO-SNAPSHOT "9.28.8. Transaction ID and Snapshot Information Functions")，用於回報 [multixact](https://www.postgresql.org/docs/19/routine-vacuuming.html#VACUUM-FOR-MULTIXACT-WRAPAROUND "24.1.5.1. Multixacts and Wraparound") 活動 (Naga Appani) [§](https://postgr.es/c/97b101776)
* 當交易 ID 或 multixact 距離[回捲](https://www.postgresql.org/docs/19/routine-vacuuming.html#VACUUM-FOR-WRAPAROUND "24.1.5. Preventing Transaction ID Wraparound Failures")少於 1 億時發出警告 (Nathan Bossart) [§](https://postgr.es/c/48f11bfa0)

  先前的警告門檻為 4 千萬。警告會發送給用戶端並記錄在伺服器日誌中。

<a id="RELEASE-19-SERVER-CONFIG"></a>

##### E.1.3.1.5. 伺服器設定 [#](https://www.postgresql.org/docs/19/release-19.html#RELEASE-19-SERVER-CONFIG)

* 新增評分系統，用於控制[自動清理](https://www.postgresql.org/docs/19/routine-vacuuming.html#AUTOVACUUM "24.1.6. The Autovacuum Daemon")處理資料表的順序 (Nathan Bossart) [§](https://postgr.es/c/d7965d65f)

  新的伺服器變數為 [`autovacuum_freeze_score_weight`](https://www.postgresql.org/docs/19/runtime-config-vacuum.html#GUC-AUTOVACUUM-FREEZE-SCORE-WEIGHT)、[`autovacuum_multixact_freeze_score_weight`](https://www.postgresql.org/docs/19/runtime-config-vacuum.html#GUC-AUTOVACUUM-MULTIXACT-FREEZE-SCORE-WEIGHT)、[`autovacuum_vacuum_score_weight`](https://www.postgresql.org/docs/19/runtime-config-vacuum.html#GUC-AUTOVACUUM-VACUUM-SCORE-WEIGHT)、[`autovacuum_vacuum_insert_score_weight`](https://www.postgresql.org/docs/19/runtime-config-vacuum.html#GUC-AUTOVACUUM-VACUUM-INSERT-SCORE-WEIGHT) 及 [`autovacuum_analyze_score_weight`](https://www.postgresql.org/docs/19/runtime-config-vacuum.html#GUC-AUTOVACUUM-ANALYZE-SCORE-WEIGHT)。
* 新增伺服器端的 [SNI](https://www.postgresql.org/docs/19/ssl-tcp.html#SSL-SNI "18.9.6. SNI Configuration")（Server Name Indication）支援 (Daniel Gustafsson, Jacob Champion) [§](https://postgr.es/c/4f433025f)

  新的設定檔 [`PGDATA/pg_hosts.conf`](https://www.postgresql.org/docs/19/runtime-config-file-locations.html#GUC-HOSTS-FILE) 用於指定主機名稱與金鑰的配對。
* 允許 OAuth 驗證器註冊自訂的 [`pg_hba.conf`](../../server-administration/client-authentication/auth-pg-hba-conf.md "20.1. The pg_hba.conf File") 認證選項 (Jacob Champion, Zsolt Parragi) [§](https://postgr.es/c/b977bd308)
* 允許角色 [`pg_read_all_data`](https://www.postgresql.org/docs/19/predefined-roles.html#PREDEFINED-ROLE-PG-READ-ALL-DATA) 與 [`pg_write_all_data`](https://www.postgresql.org/docs/19/predefined-roles.html#PREDEFINED-ROLE-PG-READ-ALL-DATA) 讀寫大型物件 (Nitin Motiani, Nathan Bossart) [§](https://postgr.es/c/d98197602)

  這些角色的設計目的，是讓非超級使用者能夠執行 [pg_dump](../../reference/reference-client/app-pgdump.md "pg_dump")。
* 允許將背景工作程序設定為在資料庫層級操作之前終止 (Aya Iwata) [§](https://postgr.es/c/f1e251be8)

  由於現在可以終止造成阻擋的背景工作程序，資料庫層級的操作能更快完成。
* 允許將表示清單的[伺服器變數](../../server-administration/runtime-config/config-setting.md "19.1. Setting Parameters")設為 `NULL` 來清空 (Tom Lane) [§](https://postgr.es/c/ff4597acd)
* 將 [GB18030 編碼](https://www.postgresql.org/docs/19/multibyte.html#MULTIBYTE-CHARSET-SUPPORTED "23.3.1. Supported Character Sets")從 2000 版更新為 2022 版 (Chao Li, Zheng Tao) [§](https://postgr.es/c/5334620ee)

  相容性細節請參閱提交訊息。

<a id="RELEASE-19-REPLICATION"></a>

##### E.1.3.1.6. [串流複寫與復原](https://www.postgresql.org/docs/19/warm-standby.html#STREAMING-REPLICATION "26.2.5. Streaming Replication") [#](https://www.postgresql.org/docs/19/release-19.html#RELEASE-19-REPLICATION)

* 新增 [`WAIT`](../../reference/sql-commands/sql-wait.md "WAIT") 指令，讓待命伺服器可以等待 [LSN](../../server-administration/wal/wal-internals.md "28.6. WAL Internals") 值被寫入、刷寫或重播 (Kartyshov Ivan, Alexander Korotkov, Xuneng Zhou) [§](https://postgr.es/c/447aae13b) [§](https://postgr.es/c/49a181b5d)
* 改善函式 [`pg_sync_replication_slots()`](https://www.postgresql.org/docs/19/functions-admin.html#PG-SYNC-REPLICATION-SLOTS)，使其等待複寫同步完成 (Ajin Cherian, Zhijie Hou) [§](https://postgr.es/c/0d2d4a0ec)

  先前某些同步失敗不會被回報。
* 新增伺服器變數 [`wal_sender_shutdown_timeout`](https://www.postgresql.org/docs/19/runtime-config-replication.html#GUC-WAL-SENDER-SHUTDOWN-TIMEOUT)，用於限制關閉期間等待副本同步的時間 (Andrey Silitskiy, Hayato Kuroda) [§](https://postgr.es/c/a8f45dee9)

  預設情況下，傳送端仍會無限期等待同步。

<a id="RELEASE-19-LOGICAL"></a>

##### E.1.3.1.7. [邏輯複寫](../../server-administration/logical-replication/README.md "Chapter 29. Logical Replication") [#](https://www.postgresql.org/docs/19/release-19.html#RELEASE-19-LOGICAL)

* 允許訂閱者中儲存的序列值與發佈者一致 (Vignesh C) [§](https://postgr.es/c/f0b3573c3) [§](https://postgr.es/c/5509055d6) [§](https://postgr.es/c/55cefadde)

  這會在 [`ALTER SUBSCRIPTION ... [ADD|SET|REFRESH|DROP] PUBLICATION`](../../reference/sql-commands/sql-altersubscription.md "ALTER SUBSCRIPTION") 期間進行。函式 [`pg_get_sequence_data()`](https://www.postgresql.org/docs/19/functions-sequence.html#FUNC-PG-GET-SEQUENCE-DATA) 可用於檢查序列同步的狀況。
* 允許 [`CREATE`](../../reference/sql-commands/sql-createpublication.md "CREATE PUBLICATION")／[`ALTER PUBLICATION`](../../reference/sql-commands/sql-alterpublication.md "ALTER PUBLICATION") 發佈所有序列 (Vignesh C, Tomas Vondra) [§](https://postgr.es/c/96b378497)

  這可透過 `ALL SEQUENCES` 子句啟用。
* 允許對發佈執行 [`ALTER SUBSCRIPTION`](../../reference/sql-commands/sql-altersubscription.md "ALTER SUBSCRIPTION")，讓訂閱者上序列的存在情況與發佈者同步 (Vignesh C) [§](https://postgr.es/c/f0b3573c3)

  這可透過 `REFRESH SEQUENCES` 子句啟用。
* 允許 [`CREATE`](../../reference/sql-commands/sql-createpublication.md "CREATE PUBLICATION")／[`ALTER PUBLICATION`](../../reference/sql-commands/sql-alterpublication.md "ALTER PUBLICATION") 排除部分資料表 (Vignesh C, Shlok Kyal) [§](https://postgr.es/c/493f8c643) [§](https://postgr.es/c/6b0550c45) [§](https://postgr.es/c/fd366065e) [§](https://postgr.es/c/5984ea868)

  這由 `EXCEPT` 子句控制，在指定 `ALL TABLES` 時很有用。
* 新增 [`CREATE`](../../reference/sql-commands/sql-createsubscription.md "CREATE SUBSCRIPTION")／[`ALTER SUBSCRIPTION`](../../reference/sql-commands/sql-altersubscription.md "ALTER SUBSCRIPTION") 設定 [`retain_dead_tuples`](https://www.postgresql.org/docs/19/sql-createsubscription.html#SQL-CREATESUBSCRIPTION-PARAMS-WITH-RETAIN-DEAD-TUPLES)，用於保留衝突偵測所需的資訊 (Zhijie Hou) [§](https://postgr.es/c/228c37086) [§](https://postgr.es/c/0d48d393d) [§](https://postgr.es/c/a850be2fe)

  同時新增設定 [`max_retention_duration`](https://www.postgresql.org/docs/19/sql-createsubscription.html#SQL-CREATESUBSCRIPTION-PARAMS-WITH-MAX-RETENTION-DURATION)，用於限制 `retain_dead_tuples` 的保留期間。
* 允許 [`CREATE SUBSCRIPTION`](../../reference/sql-commands/sql-createsubscription.md "CREATE SUBSCRIPTION") 使用 [postgres_fdw](../contrib/postgres-fdw.md "F.40. postgres_fdw — access data stored in external PostgreSQL servers") 外部資料包裝器的連線參數 (Jeff Davis) [§](https://postgr.es/c/8185bb534)

  這些連線參數透過 [`CREATE SUBSCRIPTION ... SERVER`](../../reference/sql-commands/sql-createsubscription.md "CREATE SUBSCRIPTION") 參照。
* 當伺服器變數 [`wal_level`](https://www.postgresql.org/docs/19/runtime-config-wal.html#GUC-WAL-LEVEL) 為 `replica` 時，允許在需要時自動啟用邏輯複寫 (Masahiko Sawada) [§](https://postgr.es/c/67c20979c)

  新的伺服器變數 [`effective_wal_level`](https://www.postgresql.org/docs/19/runtime-config-preset.html#GUC-EFFECTIVE-WAL-LEVEL)、應用程式 [pg_controldata](../../reference/reference-server/app-pgcontroldata.md "pg_controldata") 及函式 [`pg_control_checkpoint()`](https://www.postgresql.org/docs/19/functions-info.html#FUNCTIONS-PG-CONTROL-CHECKPOINT "Table 9.90. pg_control_checkpoint Output Columns") 會回報實際生效的 WAL 等級。
* 允許針對個別訂閱與使用者設定 [`wal_receiver_timeout`](https://www.postgresql.org/docs/19/runtime-config-replication.html#GUC-WAL-RECEIVER-TIMEOUT) (Fujii Masao) [§](https://postgr.es/c/8a6af3ad0) [§](https://postgr.es/c/fb80f388f)

  這讓各訂閱者可以使用不同的 [`wal_receiver_timeout`](https://www.postgresql.org/docs/19/runtime-config-replication.html#GUC-WAL-RECEIVER-TIMEOUT) 值。
* 為 [`pg_replication_origin_session_setup()`](https://www.postgresql.org/docs/19/functions-admin.html#PG-REPLICATION-ORIGIN-SESSION-SETUP) 新增選用的 pid 參數，讓 SQL 層級的複寫方案能夠平行化 (Doruk Yilmaz, Hayato Kuroda) [§](https://postgr.es/c/5b148706c)

<a id="RELEASE-19-QUERY"></a>

#### E.1.3.2. 查詢命令 [#](#e.1.3.2.-query-commands) <a href="#e.1.3.2.-query-commands" id="e.1.3.2.-query-commands"></a>

* 允許 `GROUP BY` 處理目標清單中含有參照非子查詢欄位之運算式的子查詢 (Tom Lane) [§](https://postgr.es/c/415100aa6)

  同時修正 [`GROUPING()`](https://www.postgresql.org/docs/19/functions-aggregate.html#FUNCTIONS-GROUPING-TABLE "Table 9.67. Grouping Operations") 處理目標清單子查詢別名的錯誤。
* 允許[視窗函式](../../the-sql-language/functions/functions-window.md "9.23. Window Functions")透過 `IGNORE NULLS`／`RESPECT NULLS` 子句忽略 NULL (Oliver Ford, Tatsuo Ishii) [§](https://postgr.es/c/25a30bbd4)

  支援的視窗函式為 `lead()`、`lag()`、`first_value()`、`last_value()` 及 `nth_value()`。
* 新增對 [`INSERT ... ON CONFLICT DO SELECT ... RETURNING`](../../reference/sql-commands/sql-insert.md "INSERT") 的支援 (Andreas Karlsson, Marko Tiikkaja, Viktor Holmberg) [§](https://postgr.es/c/88327092f)

  這讓衝突的資料列可以被回傳，並可選擇以 `FOR UPDATE`／`SHARE` 鎖定。

<a id="RELEASE-19-UTILITY"></a>

#### E.1.3.3. 公用程式命令 [#](#e.1.3.3.-utility-commands) <a href="#e.1.3.3.-utility-commands" id="e.1.3.3.-utility-commands"></a>

* 新增 [`REPACK`](../../reference/sql-commands/sql-repack.md "REPACK") 指令，取代 [`VACUUM FULL`](../../reference/sql-commands/sql-vacuum.md "VACUUM") 與 [`CLUSTER`](../../reference/sql-commands/sql-cluster.md "CLUSTER") (Antonin Houska) [§](https://postgr.es/c/ac58465e0)

  先前這兩個指令做的事情類似，但名稱容易混淆，因此統一為 [`REPACK`](../../reference/sql-commands/sql-repack.md "REPACK")。為了相容性，舊指令仍予保留。
* 允許 [`REPACK`](../../reference/sql-commands/sql-repack.md "REPACK") 在不使用存取獨占鎖的情況下重建資料表 (Antonin Houska, Mihail Nikalayeu, Álvaro Herrera) [§](https://postgr.es/c/28d534e2a) [§](https://postgr.es/c/8fb95a8ab) [§](https://postgr.es/c/e76d8c749)

  這可透過 `CONCURRENTLY` 選項啟用。另外也新增了伺服器變數 [`max_repack_replication_slots`](https://www.postgresql.org/docs/19/runtime-config-replication.html#GUC-MAX-REPACK-REPLICATION-SLOTS)。
* 允許 [`GRANT`](../../reference/sql-commands/sql-grant.md "GRANT")／[`REVOKE`](../../reference/sql-commands/sql-revoke.md "REVOKE") 指定執行權限調整的實際角色 (Nathan Bossart, Tom Lane) [§](https://postgr.es/c/dd1398f13)

  這由 `GRANTED BY` 子句控制。
* 在 [`CREATE SCHEMA`](../../reference/sql-commands/sql-createschema.md "CREATE SCHEMA") 內的 `FOREIGN KEY` 限制條件子句中支援向前參照 (Jian He, Tom Lane) [§](https://postgr.es/c/404db8f9e)
* 允許 [`CHECKPOINT`](../../reference/sql-commands/sql-checkpoint.md "CHECKPOINT") 接受選項清單 (Christoph Berg) [§](https://postgr.es/c/a4f126516) [§](https://postgr.es/c/2f698d7f4) [§](https://postgr.es/c/8d33fbacb)

  支援的選項為 `MODE` 與 `FLUSH_UNLOGGED`。
* 在 [`CREATE FOREIGN DATA WRAPPER`](../../reference/sql-commands/sql-createforeigndatawrapper.md "CREATE FOREIGN DATA WRAPPER") 中新增 `CONNECTION` 子句，用於指定一個函式，供取得訂閱連線參數時呼叫 (Jeff Davis, Noriyoshi Shinoda) [§](https://postgr.es/c/8185bb534) [§](https://postgr.es/c/90630ec42)
* 在 [`CREATE AGGREGATE`](../../reference/sql-commands/sql-createaggregate.md "CREATE AGGREGATE") 中新增 `SUPPORT` 子句，讓擴充功能可以指定支援函式來最佳化彙總呼叫 (Tom Lane) [§](https://postgr.es/c/165aa5040)
* 在 [`VACUUM (VERBOSE)`](../../reference/sql-commands/sql-vacuum.md "VACUUM") 與[自動清理](https://www.postgresql.org/docs/19/routine-vacuuming.html#AUTOVACUUM "24.1.6. The Autovacuum Daemon")的日誌中加入記憶體用量與平行處理的回報 (Tatsuya Kawata, Daniil Davydov) [§](https://postgr.es/c/736f754ee) [§](https://postgr.es/c/adcdbe938)

<a id="RELEASE-19-CONSTRAINTS"></a>

##### E.1.3.3.1. [限制條件](../../the-sql-language/ddl/ddl-constraints.md "5.5. Constraints") [#](https://www.postgresql.org/docs/19/release-19.html#RELEASE-19-CONSTRAINTS)

* 允許對 `CHECK` 限制條件使用 [`ALTER TABLE ALTER CONSTRAINT ... [NOT] ENFORCED`](../../reference/sql-commands/sql-altertable.md "ALTER TABLE") (Jian He) [§](https://postgr.es/c/342051d73)

  先前只有外鍵限制條件支援變更強制狀態。
* 允許 [`ALTER TABLE ... COLUMN SET EXPRESSION`](../../reference/sql-commands/sql-altertable.md "ALTER TABLE") 在帶有 `CHECK` 限制條件的虛擬欄位上成功執行 (Jian He) [§](https://postgr.es/c/f80bedd52)

  先前這是被禁止的。

<a id="RELEASE-19-COPY"></a>

##### E.1.3.3.2. [COPY](../../reference/sql-commands/sql-copy.md "COPY") [#](https://www.postgresql.org/docs/19/release-19.html#RELEASE-19-COPY)

* 允許 [`COPY FROM`](../../reference/sql-commands/sql-copy.md "COPY") 略過多行標頭 (Shinya Kato, Fujii Masao) [§](https://postgr.es/c/bc2f348e8)

  先前只能略過一行標頭。
* 允許 [`COPY FROM`](../../reference/sql-commands/sql-copy.md "COPY") 將無效的輸入值設為 `NULL` (Jian He, Kirill Reshke) [§](https://postgr.es/c/2a525cc97)

  這是透過 [`COPY`](../../reference/sql-commands/sql-copy.md "COPY") 選項 `ON_ERROR SET_NULL` 達成。
* 允許 [`COPY TO`](../../reference/sql-commands/sql-copy.md "COPY") 輸出 JSON 格式 (Joe Conway, Jian He, Andrew Dunstan) [§](https://postgr.es/c/7dadd38cd) [§](https://postgr.es/c/4c0390ac5)

  使用 [`COPY`](../../reference/sql-commands/sql-copy.md "COPY") 選項 `FORCE_ARRAY`，JSON 輸出也可以是單一的 JSON 陣列。
* 允許 [`COPY TO`](../../reference/sql-commands/sql-copy.md "COPY") 處理分割資料表 (Jian He, Ajin Cherian) [§](https://postgr.es/c/4bea91f21) [§](https://postgr.es/c/266543a62)

  先前必須使用 [`COPY (SELECT ...)`](../../reference/sql-commands/sql-copy.md "COPY") 才能輸出分割資料表。這也改善了邏輯複寫的資料表同步。

<a id="RELEASE-19-EXPLAIN"></a>

##### E.1.3.3.3. [EXPLAIN](../../reference/sql-commands/sql-explain.md "EXPLAIN") [#](https://www.postgresql.org/docs/19/release-19.html#RELEASE-19-EXPLAIN)

* 新增 [`EXPLAIN ANALYZE`](../../reference/sql-commands/sql-explain.md "EXPLAIN") 選項 `IO`，用於回報非同步 IO 活動 (Tomas Vondra) [§](https://postgr.es/c/681daed93) [§](https://postgr.es/c/3b1117d6e) [§](https://postgr.es/c/e157fe6f7)
* 在 [`EXPLAIN (ANALYZE, WAL)`](../../reference/sql-commands/sql-explain.md "EXPLAIN") 的輸出中加入 WAL [全頁寫入](https://www.postgresql.org/docs/19/runtime-config-wal.html#GUC-FULL-PAGE-WRITES)位元組數的回報 (Shinya Kato) [§](https://postgr.es/c/5ab0b6a24)
* 在 [`EXPLAIN`](../../reference/sql-commands/sql-explain.md "EXPLAIN") 的輸出中加入 Memoize 快取與查找的估計值 (Ilia Evdokimov, Lukas Fittl) [§](https://postgr.es/c/4bc62b868)

  這可以顯示選擇 Memoize 的原因。

<a id="RELEASE-19-DATATYPES"></a>

#### E.1.3.4. 資料型別 [#](#e.1.3.4.-data-types) <a href="#e.1.3.4.-data-types" id="e.1.3.4.-data-types"></a>

* 新增 64 位元無號資料型別 [`oid8`](../../the-sql-language/datatype/datatype-oid.md "8.19. Object Identifier Types") (Michael Paquier) [§](https://postgr.es/c/b139bd3b6)
* 新增更多 [`jsonpath`](https://www.postgresql.org/docs/19/datatype-json.html#DATATYPE-JSONPATH "8.14.7. jsonpath Type") 字串方法 (Florents Tselai, David E. Wheeler) [§](https://postgr.es/c/bd4f879a9)

  這些方法為 [`ltrim()`](https://www.postgresql.org/docs/19/functions-json.html#FUNCTIONS-SQLJSON-PATH-OPERATORS "9.17.2.3. SQL/JSON Path Operators and Methods")、[`rtrim()`](https://www.postgresql.org/docs/19/functions-json.html#FUNCTIONS-SQLJSON-PATH-OPERATORS "9.17.2.3. SQL/JSON Path Operators and Methods")、[`btrim()`](https://www.postgresql.org/docs/19/functions-json.html#FUNCTIONS-SQLJSON-PATH-OPERATORS "9.17.2.3. SQL/JSON Path Operators and Methods")、[`lower()`](https://www.postgresql.org/docs/19/functions-json.html#FUNCTIONS-SQLJSON-PATH-OPERATORS "9.17.2.3. SQL/JSON Path Operators and Methods")、[`upper()`](https://www.postgresql.org/docs/19/functions-json.html#FUNCTIONS-SQLJSON-PATH-OPERATORS "9.17.2.3. SQL/JSON Path Operators and Methods")、[`initcap()`](https://www.postgresql.org/docs/19/functions-json.html#FUNCTIONS-SQLJSON-PATH-OPERATORS "9.17.2.3. SQL/JSON Path Operators and Methods")、[`replace()`](https://www.postgresql.org/docs/19/functions-json.html#FUNCTIONS-SQLJSON-PATH-OPERATORS "9.17.2.3. SQL/JSON Path Operators and Methods") 及 [`split_part()`](https://www.postgresql.org/docs/19/functions-json.html#FUNCTIONS-SQLJSON-PATH-OPERATORS "9.17.2.3. SQL/JSON Path Operators and Methods")。與非 JSON 的字串版本一樣，它們都是不可變的（immutable）。
* 允許 [`bytea`](../../the-sql-language/datatype/datatype-binary.md "8.4. Binary Data Types") 與 [`uuid`](../../the-sql-language/datatype/datatype-uuid.md "8.12. UUID Type") 資料型別之間的轉型 (Dagfinn Ilmari Mannsåker, Aleksander Alekseev) [§](https://postgr.es/c/ba21f5bf8)
* 新增使用 [`regdatabase`](../../the-sql-language/datatype/datatype-oid.md "8.19. Object Identifier Types") 在資料庫名稱與 [`oid`](../../the-sql-language/datatype/datatype-oid.md "8.19. Object Identifier Types") 之間轉型的能力 (Ian Lawrence Barwick) [§](https://postgr.es/c/bd09f024a)
* 新增函式 [`tid_block()`](../../the-sql-language/functions/functions-tid.md "9.14. TID Functions") 與 [`tid_offset()`](../../the-sql-language/functions/functions-tid.md "9.14. TID Functions")，用於從 [`tid`](../../the-sql-language/datatype/datatype-oid.md "8.19. Object Identifier Types") 值中取出區塊編號與位移量 (Ayush Tiwari) [§](https://postgr.es/c/df6949ccf)

<a id="RELEASE-19-FUNCTIONS"></a>

#### E.1.3.5. 函式 [#](#e.1.3.5.-functions) <a href="#e.1.3.5.-functions" id="e.1.3.5.-functions"></a>

* 新增 [`random(min, max)`](https://www.postgresql.org/docs/19/functions-math.html#FUNCTIONS-MATH-RANDOM-TABLE "Table 9.6. Random Functions") 的 [`date`](../../the-sql-language/datatype/datatype-datetime.md "8.5. Date/Time Types")、[`timestamp`](../../the-sql-language/datatype/datatype-datetime.md "8.5. Date/Time Types") 及 [`timestamptz`](../../the-sql-language/datatype/datatype-datetime.md "8.5. Date/Time Types") 版本 (Damien Clochard, Dean Rasheed) [§](https://postgr.es/c/faf071b55) [§](https://postgr.es/c/9c24111c4)
* 允許 [`encode()`](https://www.postgresql.org/docs/19/functions-binarystring.html#FUNCTIONS-BINARYSTRING-CONVERSIONS "Table 9.13. Text/Binary String Conversion Functions") 與 [`decode()`](https://www.postgresql.org/docs/19/functions-binarystring.html#FUNCTIONS-BINARYSTRING-CONVERSIONS "Table 9.13. Text/Binary String Conversion Functions") 處理 `base64url` 與 `base32hex` 格式的資料 (Andrey Borodin, Aleksander Alekseev, Florents Tselai) [§](https://postgr.es/c/497c1170c) [§](https://postgr.es/c/e752a2ccc) [§](https://postgr.es/c/e1d917182)

  與 `base32` 不同，此格式會保留排序。
* 新增函式，回傳範圍相減所產生的一組範圍 (Paul A. Jungwirth) [§](https://postgr.es/c/5eed8ce50)

  這些函式為 [`range_minus_multi()`](https://www.postgresql.org/docs/19/functions-range.html#RANGE-FUNCTIONS-TABLE "Table 9.61. Range Functions") 與 [`multirange_minus_multi()`](https://www.postgresql.org/docs/19/functions-range.html#MULTIRANGE-FUNCTIONS-TABLE "Table 9.62. Multirange Functions")。這對於表示帶有間隙的範圍相減結果很有用。
* 新增函式 [`error_on_null()`](https://www.postgresql.org/docs/19/functions-comparison.html#FUNCTIONS-COMPARISON-FUNC-TABLE "Table 9.3. Comparison Functions")，回傳所提供的參數，或在輸入為 `NULL` 時引發錯誤 (Joel Jacobson) [§](https://postgr.es/c/2b75c38b7)
* 允許 [`IS JSON`](https://www.postgresql.org/docs/19/functions-json.html#FUNCTIONS-SQLJSON-MISC "Table 9.51. SQL/JSON Testing Functions") 用於定義在支援之基礎型別上的網域 (Jian He) [§](https://postgr.es/c/3b4c2b9db)

  支援的基礎型別為 [`TEXT`](../../the-sql-language/datatype/datatype-character.md "8.3. Character Types")、[`JSON`](../../the-sql-language/datatype/datatype-json.md "8.14. JSON Types")、[`JSONB`](../../the-sql-language/datatype/datatype-json.md "8.14. JSON Types") 及 [`BYTEA`](../../the-sql-language/datatype/datatype-binary.md "8.4. Binary Data Types")。
* 新增波蘭語與世界語的[全文檢索詞幹分析器](https://www.postgresql.org/docs/19/textsearch-dictionaries.html#TEXTSEARCH-SNOWBALL-DICTIONARY "12.6.6. Snowball Dictionary") (Tom Lane) [§](https://postgr.es/c/7dc95cc3b)

  荷蘭語詞幹分析器現在使用不同的演算法，會改變許多單字的詞幹；先前的演算法可透過 [`dutch_porter`](https://www.postgresql.org/docs/19/textsearch-dictionaries.html#TEXTSEARCH-SNOWBALL-DICTIONARY "12.6.6. Snowball Dictionary") 使用。

  英語、法語、德語、立陶宛語、挪威語、西班牙語、瑞典語及土耳其語的詞幹分析器也已更新，對某些單字會產生不同的詞幹。
* 允許使用 [PL/Python](../../server-programming/plpython/README.md "Chapter 44. PL/Python — Python Procedural Language") 撰寫事件觸發程序 (Euler Taveira, Dimitri Fontaine) [§](https://postgr.es/c/53eff471c)

<a id="RELEASE-19-LIBPQ"></a>

#### E.1.3.6. [libpq](../../client-interfaces/libpq/README.md "Chapter 32. libpq — C Library") [#](#e.1.3.6.-libpq) <a href="#e.1.3.6.-libpq" id="e.1.3.6.-libpq"></a>

* 新增用於相容性測試的特殊 libpq 協定參數 (Jelte Fennema-Nio, Jacob Champion) [§](https://postgr.es/c/d8d7c5dc8)

  這也稱為 [protocol grease](https://wiki.postgresql.org/wiki/Grease)，曾在 19 版 beta 期間啟用。自 PostgreSQL 19 正式版起將不再傳送這些參數，但參數的保留仍會維持，以供未來可能使用。
* 新增 libpq 連線參數 [`oauth_ca_file`](https://www.postgresql.org/docs/19/libpq-connect.html#LIBPQ-CONNECT-OAUTH-CA-FILE)，用於指定與 OAuth 提供者通訊時使用的替代憑證授權單位 (Jonathan Gonzalez V., Jacob Champion) [§](https://postgr.es/c/993368113)

  這也可以透過 [`PGOAUTHCAFILE`](../../client-interfaces/libpq/libpq-envars.md "32.15. Environment Variables") 環境變數設定。預設使用 curl 內建的憑證。
* 允許 libpq 環境變數 [`PGOAUTHDEBUG`](../../client-interfaces/libpq/libpq-envars.md "32.15. Environment Variables") 指定特定的除錯選項 (Zsolt Parragi, Jacob Champion) [§](https://postgr.es/c/6d00fb904)

  `UNSAFE` 選項仍會產生所有除錯輸出。
* 改善自訂的 OAuth 用戶端流程 (Jacob Champion) [§](https://postgr.es/c/e982331b5) [§](https://postgr.es/c/0af4d402c)

  先前自訂流程失敗時，libpq 只會回報一般性的錯誤訊息，而且每個流程實作都必須自行計算發行者識別碼。新增一個 authdata 掛鉤類型 [`PQAUTHDATA_OAUTH_BEARER_TOKEN_V2`](https://www.postgresql.org/docs/19/libpq-oauth.html#LIBPQ-OAUTH-AUTHDATA-OAUTH-BEARER-TOKEN-V2)，會預先計算發行者 ID，並讓掛鉤提供錯誤詳細資訊。
* 新增 libpq 函式 [`PQgetThreadLock()`](../../client-interfaces/libpq/libpq-threading.md "32.21. Behavior in Threaded Programs")，用於取得目前的鎖定回呼 (Jacob Champion) [§](https://postgr.es/c/b8d768583)

<a id="RELEASE-19-PSQL"></a>

#### E.1.3.7. [psql](../../reference/reference-client/app-psql.md "psql") [#](#e.1.3.7.-psql) <a href="#e.1.3.7.-psql" id="e.1.3.7.-psql"></a>

* 允許透過 [`%S`](https://www.postgresql.org/docs/19/app-psql.html#APP-PSQL-PROMPTING-S) 在 [psql](../../reference/reference-client/app-psql.md "psql") 提示字元中顯示搜尋路徑 (Florents Tselai) [§](https://postgr.es/c/b3ce55f41)

  當 [psql](../../reference/reference-client/app-psql.md "psql") 連線到 PostgreSQL 18 或更新版本時，此功能才有作用。
* 允許透過 [`%i`](https://www.postgresql.org/docs/19/app-psql.html#APP-PSQL-PROMPTING-I) 在 [psql](../../reference/reference-client/app-psql.md "psql") 提示字元中顯示熱待命狀態 (Jim Jones) [§](https://postgr.es/c/dddbbc253)
* 修改 [psql](../../reference/reference-client/app-psql.md "psql") 的反斜線指令，以顯示發佈、訂閱及延伸統計資訊的註解 (Fujii Masao, Jim Jones) [§](https://postgr.es/c/aecc55866)

  修改的指令為 [`\dRp+`](https://www.postgresql.org/docs/19/app-psql.html#APP-PSQL-META-COMMAND-DRP)、[`\dRs+`](https://www.postgresql.org/docs/19/app-psql.html#APP-PSQL-META-COMMAND-DRS) 及 [`\dX+`](https://www.postgresql.org/docs/19/app-psql.html#APP-PSQL-META-COMMAND-DX-UC)。
* 允許控制布林值在 [psql](../../reference/reference-client/app-psql.md "psql") 中的顯示方式 (David G. Johnston) [§](https://postgr.es/c/645cb44c5)

  對應的 \pset 變數為 [`display_true`](https://www.postgresql.org/docs/19/app-psql.html#APP-PSQL-META-COMMAND-PSET-DISPLAY-TRUE) 與 [`display_false`](https://www.postgresql.org/docs/19/app-psql.html#APP-PSQL-META-COMMAND-PSET-DISPLAY-FALSE)。
* 允許 [psql](../../reference/reference-client/app-psql.md "psql") 更準確地判斷是否需要[分頁程式](https://www.postgresql.org/docs/19/app-psql.html#APP-PSQL-META-COMMAND-PSET-PAGER) (Erik Wienhold) [§](https://postgr.es/c/27da1a796)
* 新增或改善 [psql](../../reference/reference-client/app-psql.md "psql") 的 Tab 自動補全 (Yamaguchi Atsuo, Yugo Nagata, Haruna Miwa, Xuneng Zhou, Dagfinn Ilmari Mannsåker, Fujii Masao, Álvaro Herrera, Jian He, Tatsuya Kawata, Ian Lawrence Barwick, Vasuki M) [§](https://postgr.es/c/5fa7837d9) [§](https://postgr.es/c/c6a7d3bab) [§](https://postgr.es/c/81966c545) [§](https://postgr.es/c/a1f7f91be) [§](https://postgr.es/c/6d2ff1de4) [§](https://postgr.es/c/02fd47dbf) [§](https://postgr.es/c/14ee8e640) [§](https://postgr.es/c/ff0bcb248) [§](https://postgr.es/c/86c539c5a) [§](https://postgr.es/c/a604affad) [§](https://postgr.es/c/a4c10de92) [§](https://postgr.es/c/28c4b8a05) [§](https://postgr.es/c/0bf7d4ca9) [§](https://postgr.es/c/344b572e3)

<a id="RELEASE-19-SERVER-APPS"></a>

#### E.1.3.8. 伺服器應用程式 [#](#e.1.3.8.-server-applications) <a href="#e.1.3.8.-server-applications" id="e.1.3.8.-server-applications"></a>

* 允許 [pg_dump](../../reference/reference-client/app-pgdump.md "pg_dump") 包含可還原的延伸統計資訊 (Corey Huinker) [§](https://postgr.es/c/c32fb29e9)
* 變更 [vacuumdb](../../reference/reference-client/app-vacuumdb.md "vacuumdb") 的 `--analyze-only` 與 `--analyze-in-stages` 選項，在未指定目標時也分析分割資料表 (Laurenz Albe, Mircea Cadariu, Chao Li) [§](https://postgr.es/c/6429e5b77) [§](https://postgr.es/c/95b6ec52e)

  先前會略過分割資料表。現在的行為與 [`ANALYZE`](../../reference/sql-commands/sql-analyze.md "ANALYZE") 一致。
* 允許 [vacuumdb](../../reference/reference-client/app-vacuumdb.md "vacuumdb") 使用 `--dry-run` 選項，只回報要執行的指令而不實際執行 (Corey Huinker) [§](https://postgr.es/c/d107176d2)
* 允許 [pg_verifybackup](../../reference/reference-client/app-pgverifybackup.md "pg_verifybackup") 讀取儲存在 tar 封存檔中的 WAL 檔案 (Amul Sul) [§](https://postgr.es/c/b3cf461b3)

  新增選項 `--wal-path`，作為既有且已棄用之 `--wal-directory` 選項的別名。
* 允許 [pg_waldump](../../reference/reference-server/pgwaldump.md "pg_waldump") 讀取儲存在 tar 封存檔中的 WAL 檔案 (Amul Sul) [§](https://postgr.es/c/b15c15139)
* 改善 [pg_upgrade](../../reference/reference-server/pgupgrade.md "pg_upgrade") 複製大型物件中繼資料的效能 (Nathan Bossart) [§](https://postgr.es/c/3bcfcd815) [§](https://postgr.es/c/158408fef) [§](https://postgr.es/c/161a3e8b6) [§](https://postgr.es/c/b33f75361)

  依舊叢集的 PostgreSQL 版本，會使用不同的方法。
* 允許 [pg_upgrade](../../reference/reference-server/pgupgrade.md "pg_upgrade") 處理儲存在 `PGDATA` 目錄中的非預設資料表空間 (Nathan Bossart) [§](https://postgr.es/c/412036c22)

  先前這類資料表空間會產生錯誤。
* 新增 [pgbench](../../reference/reference-client/pgbench.md "pgbench") 選項 `--continue-on-error`，在發生 SQL 錯誤後繼續執行 (Rintaro Ikeda, Yugo Nagata, Fujii Masao) [§](https://postgr.es/c/0ab208fa5)
* 改善 [pg_test_timing](../../reference/reference-server/pgtesttiming.md "pg_test_timing") 的易用性 (Hannu Krosing, Tom Lane) [§](https://postgr.es/c/0b096e379) [§](https://postgr.es/c/9dcc76414)

  改以奈秒而非微秒回報。除了直方圖輸出之外，另外輸出第二個回報精確計時的表格，並可透過 `--cutoff` 設定選用的截斷值。

<a id="RELEASE-19-PG-CREATESUBSCRIBER"></a>

##### E.1.3.8.1. [pg_createsubscriber](../../reference/reference-server/app-pgcreatesubscriber.md "pg_createsubscriber") [#](https://www.postgresql.org/docs/19/release-19.html#RELEASE-19-PG-CREATESUBSCRIBER)

* 允許 [pg_createsubscriber](../../reference/reference-server/app-pgcreatesubscriber.md "pg_createsubscriber") 忽略已存在的指定發佈 (Shubham Khanna) [§](https://postgr.es/c/85ddcc2f4)

  先前這會產生錯誤。
* 變更 [pg_createsubscriber](../../reference/reference-server/app-pgcreatesubscriber.md "pg_createsubscriber") 儲存復原參數的方式 (Alyona Vinter) [§](https://postgr.es/c/639352d90)

  變更會儲存在可選擇性引入的 `pg_createsubscriber.conf` 中，而不是直接寫入 `postgresql.auto.conf`。
* 新增 [pg_createsubscriber](../../reference/reference-server/app-pgcreatesubscriber.md "pg_createsubscriber") 選項 `-l`／`--logdir`，將輸出重新導向至檔案 (Gyan Sreejith, Hayato Kuroda) [§](https://postgr.es/c/6b5b7eae3)

<a id="RELEASE-19-SOURCE-CODE"></a>

#### E.1.3.9. 原始碼 [#](#e.1.3.9.-source-code) <a href="#e.1.3.9.-source-code" id="e.1.3.9.-source-code"></a>

* 恢復對 [AIX](https://www.postgresql.org/docs/19/installation-platform-notes.html#INSTALLATION-NOTES-AIX "17.7.1. AIX") 的支援 (Aditya Kamath, Srirama Kucherlapati, Peter Eisentraut) [§](https://postgr.es/c/ecae09725) [§](https://postgr.es/c/4a1b05caa)

  此支援使用 gcc，且只支援 64 位元建置。
* 將 [Solaris](https://www.postgresql.org/docs/19/installation-platform-notes.html#INSTALLATION-NOTES-SOLARIS "17.7.5. Solaris") 改為使用未命名的 POSIX 號誌 (Tom Lane) [§](https://postgr.es/c/0123ce131)

  先前使用 System V 號誌。
* 需要 [Visual Studio 2019](https://www.postgresql.org/docs/19/installation-platform-notes.html#INSTALLATION-NOTES-VISUAL-STUDIO "17.7.6. Visual Studio") 或更新版本 (Peter Eisentraut) [§](https://postgr.es/c/8fd9bb1d9)
* 允許 [MSVC](https://www.postgresql.org/docs/19/installation-platform-notes.html#INSTALLATION-NOTES-VISUAL-STUDIO "17.7.6. Visual Studio") 使用 Python Limited API 建置 [PL/Python](../../server-programming/plpython/README.md "Chapter 44. PL/Python — Python Procedural Language") (Bryan Green) [§](https://postgr.es/c/2bc60f862)
* 允許使用 [MSVC](https://www.postgresql.org/docs/19/installation-platform-notes.html#INSTALLATION-NOTES-VISUAL-STUDIO "17.7.6. Visual Studio") 在 AArch64 上建置 (Niyas Sait, Greg Burd, Dave Cramer) [§](https://postgr.es/c/a516b3f00)
* 允許在 [Windows](https://www.postgresql.org/docs/19/installation-platform-notes.html#INSTALLATION-NOTES-VISUAL-STUDIO "17.7.6. Visual Studio") 上使用 `DbgHelp` 產生執行堆疊回溯 (Bryan Green) [§](https://postgr.es/c/65707ed9a)
* 將支援的 C 語言版本改為 C11 (Peter Eisentraut) [§](https://postgr.es/c/f5e0186f8) [§](https://postgr.es/c/4fbe01514)

  先前使用 C99。
* 若可用，則使用標準的 C23 與 C++ 屬性 (Peter Eisentraut) [§](https://postgr.es/c/76f4b92ba)
* 使用 AVX2 CPU 指令計算[頁面檢查碼](../../server-administration/wal/checksums.md "28.2. Data Checksums") (Matthew Sterrett, Andrew Kim) [§](https://postgr.es/c/5e13b0f24)
* 使用 ARM Crypto Extension 計算 CRC32C (John Naylor) [§](https://postgr.es/c/fbc57f2bc)
* 變更 [`hex_encode()`](../../the-sql-language/functions/functions-binarystring.md "9.5. Binary String Functions and Operators") 與 [`hex_decode()`](../../the-sql-language/functions/functions-binarystring.md "9.5. Binary String Functions and Operators")，改用 SIMD CPU 指令 (Nathan Bossart, Chiranmoy Bhattacharya) [§](https://postgr.es/c/ec8719ccb)
* 需要 [Meson](../../server-administration/installation/install-meson.md "17.4. Building and Installation with Meson") 0.57.2 或更新版本 (Peter Eisentraut) [§](https://postgr.es/c/f039c2244)
* 新增 Meson 選項，可同時建置共享與靜態程式庫，或只建置共享程式庫 (Peter Eisentraut) [§](https://postgr.es/c/78727dcba)
* 將 [Unicode](https://www.postgresql.org/docs/19/collation.html#COLLATION-MANAGING-STANDARD "23.2.2.1. Standard Collations") 資料更新至 17.0.0 版 (Peter Eisentraut) [§](https://postgr.es/c/57ee39795)
* 新增掛鉤 `planner_setup_hook`、`planner_shutdown_hook`、`joinrel_setup_hook` 及 `join_path_setup_hook` (Robert Haas) [§](https://postgr.es/c/94f3ad396) [§](https://postgr.es/c/4020b370f)
* 允許擴充功能以 SQL 查詢取代 `FROM` 子句中的[集合回傳函式](https://www.postgresql.org/docs/19/xfunc-sql.html#XFUNC-SQL-FUNCTIONS-RETURNING-SET "36.5.9. SQL Functions Returning Sets") (Paul A. Jungwirth) [§](https://postgr.es/c/b140c8d7a)
* 將 [multixact 成員](https://www.postgresql.org/docs/19/functions-info.html#FUNCTIONS-INFO-SNAPSHOT "9.28.8. Transaction ID and Snapshot Information Functions")改為 64 位元 (Maxim Orlov) [§](https://postgr.es/c/bd8d9c9bd)
* 變更函式原型，改用 `uint*` 而非 `bit*` typedef (Nathan Bossart) [§](https://postgr.es/c/bab2f27ea)
* 允許 OAuth 驗證器提供失敗的詳細資訊 (Jacob Champion) [§](https://postgr.es/c/d438a3659)

  這是透過設定 [`ValidatorModuleResult`](https://www.postgresql.org/docs/19/oauth-validator-callbacks.html#OAUTH-VALIDATOR-CALLBACK-VALIDATE "50.3.2. Validate Callback") 結構的成員 error_detail 來達成。
* 新增經簡化與改進的共享記憶體註冊函式 [`ShmemRequestStruct()`](https://www.postgresql.org/docs/19/xfunc-c.html#XFUNC-SHARED-ADDIN-AT-STARTUP "36.10.11.1. Requesting Shared Memory at Startup") (Heikki Linnakangas, Ashutosh Bapat) [§](https://postgr.es/c/283e823f9)

  為了向下相容，函式 [`ShmemInitStruct()`](https://www.postgresql.org/docs/19/xfunc-c.html#XFUNC-SHARED-ADDIN-AT-STARTUP "36.10.11.1. Requesting Shared Memory at Startup") 與 [`ShmemInitHash()`](https://www.postgresql.org/docs/19/xfunc-c.html#XFUNC-SHARED-ADDIN-AT-STARTUP "36.10.11.1. Requesting Shared Memory at Startup") 仍予保留。
* 新增伺服器變數 [`debug_exec_backend`](https://www.postgresql.org/docs/19/runtime-config-preset.html#GUC-DEBUG-EXEC-BACKEND)，用於回報參數如何傳遞給新的後端程序 (Daniel Gustafsson) [§](https://postgr.es/c/b3fe098d3)
* 新增關於[時態資料表](../../the-sql-language/ddl/ddl-temporal-tables.md "5.7. Temporal Tables")的文件章節 (Paul A. Jungwirth) [§](https://postgr.es/c/e4d8a2af0)
* 說明控制[迴歸測試](https://www.postgresql.org/docs/19/regress-run.html#REGRESS-RUN-PATH-SUBSTITUTION "31.1.6. Path Substitution")的環境變數 (Michael Paquier) [§](https://postgr.es/c/02976b0a1)
* 更新文件中的 [systemd 範例](../../server-administration/runtime/server-start.md "18.3. Starting the Database Server")，加入重新啟動設定 (Andrew Jackson) [§](https://postgr.es/c/b30656ce0)

<a id="RELEASE-19-MODULES"></a>

#### E.1.3.10. 附加模組 [#](#e.1.3.10.-additional-modules) <a href="#e.1.3.10.-additional-modules" id="e.1.3.10.-additional-modules"></a>

* 新增 [pg_plan_advice](../contrib/pgplanadvice.md "F.30. pg_plan_advice — help the planner get the right plan") 模組，用於穩定及控制規劃器的決策 (Robert Haas) [§](https://postgr.es/c/5883ff30b) [§](https://postgr.es/c/6455e55b0)
* 新增擴充功能 [pg_stash_advice](../contrib/pgstashadvice.md "F.33. pg_stash_advice — store and automatically apply plan advice")，允許依查詢 ID 指定建議 (Robert Haas, Lukas Fittl) [§](https://postgr.es/c/e8ec19aa3) [§](https://postgr.es/c/c10edb102)
* 在 [pg_stat_statements](../contrib/pgstatstatements.md "F.34. pg_stat_statements — track statistics of SQL planning and execution") 中將 [`FETCH`](../../reference/sql-commands/sql-fetch.md "FETCH") 查詢的筆數顯示為常數 (Sami Imseih) [§](https://postgr.es/c/bee23ea4d)

  不同筆數的擷取現在會在 [pg_stat_statements](../contrib/pgstatstatements.md "F.34. pg_stat_statements — track statistics of SQL planning and execution") 的輸出中歸為一組。
* 在 [pg_stat_statements](../contrib/pgstatstatements.md "F.34. pg_stat_statements — track statistics of SQL planning and execution") 中加入[通用計畫與自訂計畫](../../reference/sql-commands/sql-prepare.md "PREPARE")的次數 (Sami Imseih) [§](https://postgr.es/c/3357471cf)
* 重構 [pg_buffercache](../contrib/pgbuffercache.md "F.25. pg_buffercache — inspect PostgreSQL buffer cache state") 對共享記憶體對應的回報方式 (Bertrand Drouvot) [§](https://postgr.es/c/4b203d499)

  新的函式 `pg_buffercache_os_pages()` 與系統檢視表 `pg_buffercache_os_pages` 可回報共享記憶體對應；該函式可選擇包含 NUMA 詳細資訊。為了向下相容，函式 `pg_buffercache_numa_pages()` 仍予保留。
* 在 [pg_buffercache](../contrib/pgbuffercache.md "F.25. pg_buffercache — inspect PostgreSQL buffer cache state") 中新增將緩衝區標示為已修改的函式 (Nazir Bilal Yavuz) [§](https://postgr.es/c/9ccc049df)

  這些函式為 `pg_buffercache_mark_dirty()`、`pg_buffercache_mark_dirty_relation()` 及 `pg_buffercache_mark_dirty_all()`。
* 允許將[預備陳述式](../../reference/sql-commands/sql-prepare.md "PREPARE")中的陣列比較下推到 [postgres_fdw](../contrib/postgres-fdw.md "F.40. postgres_fdw — access data stored in external PostgreSQL servers") 外部伺服器 (Alexander Pyhalov) [§](https://postgr.es/c/62c3b4cd9)
* 允許從[外部資料包裝器伺服器](../../reference/sql-commands/sql-createforeigndatawrapper.md "CREATE FOREIGN DATA WRAPPER")取得統計資訊 (Corey Huinker, Etsuro Fujita) [§](https://postgr.es/c/28972b6fc) [§](https://postgr.es/c/48965e146)

  對 [postgres_fdw](../contrib/postgres-fdw.md "F.40. postgres_fdw — access data stored in external PostgreSQL servers") 可使用選項 `import_stats` 啟用此功能。預設情況下，[`ANALYZE`](../../reference/sql-commands/sql-analyze.md "ANALYZE") 會從遠端伺服器取得資料列，在本地產生統計資訊。
* 允許 [file_fdw](../contrib/file-fdw.md "F.15. file_fdw — access data files in the server's file system") 讀取使用多行標頭的檔案或程式輸出 (Shinya Kato) [§](https://postgr.es/c/26cb14aea)
* 新增伺服器變數 `auto_explain.log_io`，為 [auto_explain](../contrib/auto-explain.md "F.3. auto_explain — log execution plans of slow queries") 加入 IO 回報 (Tomas Vondra) [§](https://postgr.es/c/61c36a34a)
* 允許 [auto_explain](../contrib/auto-explain.md "F.3. auto_explain — log execution plans of slow queries") 透過伺服器變數 `auto_explain.log_extension_options` 加入擴充功能專屬的 [`EXPLAIN`](../../reference/sql-commands/sql-explain.md "EXPLAIN") 選項 (Robert Haas) [§](https://postgr.es/c/e972dff6c)
* 變更 [btree_gin](../contrib/btree-gin.md "F.7. btree_gin — GIN operator classes with B-tree behavior")，支援 btree 所支援的所有跨型別比較 (Tom Lane) [§](https://postgr.es/c/e2b64fcef) [§](https://postgr.es/c/fc896821c)
* 使用串流讀取改善 [bloom](../contrib/bloom.md "F.6. bloom — bloom filter index access method") 索引的效能 (Xuneng Zhou) [§](https://postgr.es/c/4c910f3bb) [§](https://postgr.es/c/d841ca2d1)
* 使用串流讀取改善 [pgstattuple](../contrib/pgstattuple.md "F.35. pgstattuple — obtain tuple-level statistics") 的效能 (Xuneng Zhou) [§](https://postgr.es/c/213f0079b) [§](https://postgr.es/c/ae58189a4)
* 修改 [oid2name](../contrib-prog/oid2name.md "oid2name") 的 `--extended`，使其回報關係的檔案路徑 (David Bidoc) [§](https://postgr.es/c/3c5ec35de)

<a id="RELEASE-19-ACKNOWLEDGEMENTS"></a>

### E.1.4. 致謝 [#](#e.1.4.-acknowledgments) <a href="#e.1.4.-acknowledgments" id="e.1.4.-acknowledgments"></a>

下列人士（依字母順序排列）以修補程式作者、提交者、審閱者、測試者或問題回報者的身分，對此版本做出貢獻。

<table border="0" class="simplelist" summary="Simple list"><tr><td>Adam Lee</td></tr><tr><td>Adam Pickering</td></tr><tr><td>Adam Warland</td></tr><tr><td>Aditya Gollamudi</td></tr><tr><td>Aditya Kamath</td></tr><tr><td>Afrah Razzak</td></tr><tr><td>Aidar Imamov</td></tr><tr><td>Ajay Pal</td></tr><tr><td>Ajin Cherian</td></tr><tr><td>Akshay Joshi</td></tr><tr><td>Alberto Piai</td></tr><tr><td>Aleksander Alekseev</td></tr><tr><td>Aleksey Solovev</td></tr><tr><td>Alex Guo</td></tr><tr><td>Alex Shapalov</td></tr><tr><td>Alex Young</td></tr><tr><td>Alexander Borisov</td></tr><tr><td>Alexander Kjäll</td></tr><tr><td>Alexander Korotkov</td></tr><tr><td>Alexander Kozhemyakin</td></tr><tr><td>Alexander Kukushkin</td></tr><tr><td>Alexander Kuzmenkov</td></tr><tr><td>Alexander Kuznetsov</td></tr><tr><td>Alexander Lakhin</td></tr><tr><td>Alexander Pyhalov</td></tr><tr><td>Alexandra Wang</td></tr><tr><td>Alexandre Felipe</td></tr><tr><td>Alexey Makhmutov</td></tr><tr><td>Alexey Shishkin</td></tr><tr><td>Ali Akbar</td></tr><tr><td>Altan Birler</td></tr><tr><td>Álvaro Herrera</td></tr><tr><td>Alyona Vinter</td></tr><tr><td>Amit Kapila</td></tr><tr><td>Amit Langote</td></tr><tr><td>Amjad Shahzad</td></tr><tr><td>Amul Sul</td></tr><tr><td>Amy Burnett</td></tr><tr><td>Andreas Karlsson</td></tr><tr><td>Andreas Lind</td></tr><tr><td>Andrei Klychkov</td></tr><tr><td>Andrei Lepikhov</td></tr><tr><td>Andrei Varashen</td></tr><tr><td>Andres Freund</td></tr><tr><td>Andrew Bille</td></tr><tr><td>Andrew Dunstan</td></tr><tr><td>Andrew Gierth</td></tr><tr><td>Andrew Jackson</td></tr><tr><td>Andrew Kim</td></tr><tr><td>Andrew Krylosov</td></tr><tr><td>Andrew Watkins</td></tr><tr><td>Andrey Borodin</td></tr><tr><td>Andrey Chernyy</td></tr><tr><td>Andrey Rachitskiy</td></tr><tr><td>Andrey Rudometov</td></tr><tr><td>Andrey Silitskiy</td></tr><tr><td>Andrzej Doros</td></tr><tr><td>Andy Fan</td></tr><tr><td>Anh Khoa</td></tr><tr><td>Ante Kresic</td></tr><tr><td>Anthonin Bonnefoy</td></tr><tr><td>Antoine Violin</td></tr><tr><td>Anton Voloshin</td></tr><tr><td>Antonin Houska</td></tr><tr><td>Ants Aasma</td></tr><tr><td>Arne Roland</td></tr><tr><td>Arseniy Mukhin</td></tr><tr><td>Artem Gavrilov</td></tr><tr><td>Arthur Nascimento</td></tr><tr><td>Artur Zakirov</td></tr><tr><td>Ashutosh Bapat</td></tr><tr><td>Ashutosh Sharma</td></tr><tr><td>Atsuo Yamaguchi</td></tr><tr><td>Atsushi Torikoshi</td></tr><tr><td>Aya Iwata</td></tr><tr><td>Ayoub Kazar</td></tr><tr><td>Ayush Tiwari</td></tr><tr><td>Ayush Vatsa</td></tr><tr><td>Baji Shaik</td></tr><tr><td>Ben Morris</td></tr><tr><td>Benoit Lobréau</td></tr><tr><td>Bernd Helmle</td></tr><tr><td>Bernd Reiß</td></tr><tr><td>Bernice Southey</td></tr><tr><td>Bertrand Drouvot</td></tr><tr><td>Bharath Rupireddy</td></tr><tr><td>Bihua Wang</td></tr><tr><td>Bill Kim</td></tr><tr><td>Bing Tian</td></tr><tr><td>Bing’e Jin</td></tr><tr><td>Bob Kline</td></tr><tr><td>Bowen Shi</td></tr><tr><td>Brian Carpenter</td></tr><tr><td>Bruce Dang</td></tr><tr><td>Bruce Momjian</td></tr><tr><td>Bryan Fox</td></tr><tr><td>Bryan Green</td></tr><tr><td>Bykov Ivan</td></tr><tr><td>Cai Mengjuan</td></tr><tr><td>Cándido Antonio Martínez Descalzo</td></tr><tr><td>Cary Huang</td></tr><tr><td>Casey Shobe</td></tr><tr><td>Chaitanya Choudhary</td></tr><tr><td>ChangAo Chen</td></tr><tr><td>Changhong Fei</td></tr><tr><td>Chao Li</td></tr><tr><td>Charles Samborski</td></tr><tr><td>Chee Wooson</td></tr><tr><td>Chengpeng Yan</td></tr><tr><td>Chengxi Sun</td></tr><tr><td>Chi Zhang</td></tr><tr><td>Chiranmoy Bhattacharya</td></tr><tr><td>Chong Peng</td></tr><tr><td>Christian Ullrich</td></tr><tr><td>Christoph Berg</td></tr><tr><td>Christophe Pettus</td></tr><tr><td>Chuanwen Hu</td></tr><tr><td>Corey Huinker</td></tr><tr><td>DaeMyung Kang</td></tr><tr><td>Dagfinn Ilmari Mannsåker</td></tr><tr><td>Daisuke Higuchi</td></tr><tr><td>Damien Clochard</td></tr><tr><td>Dan Stefura</td></tr><tr><td>Daniel Bakker</td></tr><tr><td>Daniel Bauman</td></tr><tr><td>Daniel Farkaš</td></tr><tr><td>Daniel Firer</td></tr><tr><td>Daniel Gustafsson</td></tr><tr><td>Daniel Vérité</td></tr><tr><td>Daniel Woelfel</td></tr><tr><td>Daniele Varrazzo</td></tr><tr><td>Daniil Davydov</td></tr><tr><td>Dapeng Wang</td></tr><tr><td>Daria Shanina</td></tr><tr><td>Dave Cramer</td></tr><tr><td>David Bidoc</td></tr><tr><td>David Christensen</td></tr><tr><td>David Fetter</td></tr><tr><td>David G. Johnston</td></tr><tr><td>David Geier</td></tr><tr><td>David Rowley</td></tr><tr><td>David Steele</td></tr><tr><td>David Wheeler</td></tr><tr><td>Davin Shearer</td></tr><tr><td>Dean Rasheed</td></tr><tr><td>Dennis Björklund</td></tr><tr><td>Devanga Susmitha</td></tr><tr><td>Devrim Gündüz</td></tr><tr><td>Dewei Dai</td></tr><tr><td>Dharin Shah</td></tr><tr><td>Dhruv Chauhan</td></tr><tr><td>Dian Fay</td></tr><tr><td>Diego Frias</td></tr><tr><td>Dilip Kumar</td></tr><tr><td>Dimitre Radoulov</td></tr><tr><td>Dimitri Fontaine</td></tr><tr><td>Dimitrios Apostolou</td></tr><tr><td>Dipesh Dhameliya</td></tr><tr><td>Dmitriy Kuzmin</td></tr><tr><td>Dmitry Astapov</td></tr><tr><td>Dmitry Dolgov</td></tr><tr><td>Dmitry Fomin</td></tr><tr><td>Dmitry Igrishin</td></tr><tr><td>Dmitry Koval</td></tr><tr><td>Dmitry Kovalenko</td></tr><tr><td>Dmitry Mityugov</td></tr><tr><td>Dmitry Yurichev</td></tr><tr><td>Domenico Sgarbossa</td></tr><tr><td>Dominique Devienne</td></tr><tr><td>Donghang Lin</td></tr><tr><td>Doruk Yilmaz</td></tr><tr><td>Egor Chindyaskin</td></tr><tr><td>Ekaterina Sokolova</td></tr><tr><td>Emmanuel Sibi</td></tr><tr><td>Emmanuel Touzery</td></tr><tr><td>Eric Ridge</td></tr><tr><td>Erik Nordström</td></tr><tr><td>Erik Rijkers</td></tr><tr><td>Erik Wienhold</td></tr><tr><td>Ethan Mertz</td></tr><tr><td>Etsuro Fujita</td></tr><tr><td>Eugene Morgunov</td></tr><tr><td>Euler Taveira</td></tr><tr><td>Evan Montgomery-Recht</td></tr><tr><td>Evan Si</td></tr><tr><td>Evgeniy Gorbanev</td></tr><tr><td>Evgeny Voropaev</td></tr><tr><td>Ewan Young</td></tr><tr><td>Fabrice Chapuis</td></tr><tr><td>Fabrízio de Royes Mello</td></tr><tr><td>Feilong Meng</td></tr><tr><td>Feng Wu</td></tr><tr><td>Filip Janus</td></tr><tr><td>Florents Tselai</td></tr><tr><td>Florin Irion</td></tr><tr><td>Francesco Verardi</td></tr><tr><td>François Jehl</td></tr><tr><td>Frédéric Yhuel</td></tr><tr><td>Fredrik Widlert</td></tr><tr><td>Gabriel Gibson</td></tr><tr><td>Gaurav Singh</td></tr><tr><td>Gavin Panella</td></tr><tr><td>George Tarasov</td></tr><tr><td>Gilles Darold</td></tr><tr><td>Gilles Parc</td></tr><tr><td>Giovanni Fabris</td></tr><tr><td>Glauber Batista</td></tr><tr><td>Gleb Kashkin</td></tr><tr><td>Greg Burd</td></tr><tr><td>Greg Sabino Mullane</td></tr><tr><td>Gregory Smith</td></tr><tr><td>Grem Snoort</td></tr><tr><td>Grigorev Jurij</td></tr><tr><td>Grigory Smolkin</td></tr><tr><td>Guillaume Lelarge</td></tr><tr><td>Gunnar Morling</td></tr><tr><td>Guoqing Yang</td></tr><tr><td>Gurjeet Singh</td></tr><tr><td>Gyan Sreejith</td></tr><tr><td>Haibo Yan</td></tr><tr><td>Haiyang Li</td></tr><tr><td>Hang Ammmkilo</td></tr><tr><td>Hannu Krosing</td></tr><tr><td>Hans Buschmann</td></tr><tr><td>Haowu Ge</td></tr><tr><td>Haoyan Wang</td></tr><tr><td>Haruka Takatsuka</td></tr><tr><td>Haruna Miwa</td></tr><tr><td>Hayato Kuroda</td></tr><tr><td>Heewon Song</td></tr><tr><td>Heikki Linnakangas</td></tr><tr><td>Henrik TJ</td></tr><tr><td>Henson Choi</td></tr><tr><td>Hillai Ben Sasson</td></tr><tr><td>Holger Hoffstätte</td></tr><tr><td>Hubert Lubaczewski</td></tr><tr><td>Hugo Dubois</td></tr><tr><td>Hüseyin Demir</td></tr><tr><td>Ian Barwick</td></tr><tr><td>Ignat Remizov</td></tr><tr><td>Igor Stepansky</td></tr><tr><td>Ilia Evdokimov</td></tr><tr><td>Ilia Kashintsev</td></tr><tr><td>Ilya Cherdakov</td></tr><tr><td>Ilya Portnov</td></tr><tr><td>Ilya Staroverov</td></tr><tr><td>Ilyasov Ian</td></tr><tr><td>Imran Zaheer</td></tr><tr><td>Ivan Kush</td></tr><tr><td>Izumi Igi</td></tr><tr><td>Jack Bonatakis</td></tr><tr><td>Jacob Brazeal</td></tr><tr><td>Jacob Champion</td></tr><tr><td>Jacques Combrink</td></tr><tr><td>Jakob Egger</td></tr><tr><td>Jakub Wartak</td></tr><tr><td>Jan Nidzwetzki</td></tr><tr><td>Japin Li</td></tr><tr><td>Jasper Smit</td></tr><tr><td>Javier Maestro</td></tr><tr><td>Jeevan Chalke</td></tr><tr><td>Jeff Davis</td></tr><tr><td>Jeff Janes</td></tr><tr><td>Jehan-Guillaume de Rorthais</td></tr><tr><td>Jelte Fennema-Nio</td></tr><tr><td>Jérémie Hodnik</td></tr><tr><td>Jeroen Gui</td></tr><tr><td>Ji Xu</td></tr><tr><td>Jian He</td></tr><tr><td>Jianghua Yang</td></tr><tr><td>Jiao Shuntian</td></tr><tr><td>Jie Wang</td></tr><tr><td>Jihe Wang</td></tr><tr><td>Jim Jones</td></tr><tr><td>Jim Nasby</td></tr><tr><td>Jingtang Zhang</td></tr><tr><td>Jingzhou Fu</td></tr><tr><td>Jinhui Lai</td></tr><tr><td>Jinyang Liu</td></tr><tr><td>João Costa</td></tr><tr><td>Jochen Bandhauer</td></tr><tr><td>Joe Conway</td></tr><tr><td>Joel Jacobson</td></tr><tr><td>John Hsu</td></tr><tr><td>John Naylor</td></tr><tr><td>Jonas Boberg</td></tr><tr><td>Jonathan Gonzalez V.</td></tr><tr><td>Jonathan S. Katz</td></tr><tr><td>Jorge Solórzano</td></tr><tr><td>Josef Šimánek</td></tr><tr><td>Joseph Koshakow</td></tr><tr><td>Joshua Shanks</td></tr><tr><td>Julien Rouhaud</td></tr><tr><td>Julien Tachoires</td></tr><tr><td>Junwang Zhao</td></tr><tr><td>Junwen An</td></tr><tr><td>Justin Kwan</td></tr><tr><td>Justin Pryzby</td></tr><tr><td>Kamil Monicz</td></tr><tr><td>Karavaev Alexey</td></tr><tr><td>Karina Litskevich</td></tr><tr><td>Karthik S</td></tr><tr><td>Kartyshov Ivan</td></tr><tr><td>Ke Lan</td></tr><tr><td>Keisuke Kuroda</td></tr><tr><td>Keith Paskett</td></tr><tr><td>Kenny Chen</td></tr><tr><td>Kentaro Sato</td></tr><tr><td>Kevin K Biju</td></tr><tr><td>Kevin Oommen Anish</td></tr><tr><td>Kiran Kaki</td></tr><tr><td>Kirill Reshke</td></tr><tr><td>Konstantin Knizhnik</td></tr><tr><td>Krasiyan Andreev</td></tr><tr><td>Kristian Lejao</td></tr><tr><td>Kuan-Ting Kuo</td></tr><tr><td>Kunpeng Yi</td></tr><tr><td>Kuntal Ghosh</td></tr><tr><td>Kyotaro Horiguchi</td></tr><tr><td>Lakshmi G</td></tr><tr><td>Lakshmi N</td></tr><tr><td>Lars Kanis</td></tr><tr><td>Laurenz Albe</td></tr><tr><td>Lauri Siltanen</td></tr><tr><td>Lev Nikolaev</td></tr><tr><td>Lihui Zhang</td></tr><tr><td>Lori Corbani</td></tr><tr><td>Lu Feng</td></tr><tr><td>Lucas Velgus</td></tr><tr><td>Lucio Chiessi</td></tr><tr><td>Lukas Eder</td></tr><tr><td>Lukas Fittl</td></tr><tr><td>Maciek Sakrejda</td></tr><tr><td>Madhukar Prasad</td></tr><tr><td>Magnus Hagander</td></tr><tr><td>Mahendra Singh Thalor</td></tr><tr><td>Maksim Logvinenko</td></tr><tr><td>Maksim Melnikov</td></tr><tr><td>Maksim Milyutin</td></tr><tr><td>Man Zeng</td></tr><tr><td>Manni Wood</td></tr><tr><td>Manuel Reyes Bravo</td></tr><tr><td>Marco Nenciarini</td></tr><tr><td>Marcos Pegoraro</td></tr><tr><td>Marcus Gartner</td></tr><tr><td>Marian Muller Rebeyrol</td></tr><tr><td>Mario González</td></tr><tr><td>Mark Callaghan</td></tr><tr><td>Mark Dilger</td></tr><tr><td>Mark Frost</td></tr><tr><td>Mark Wong</td></tr><tr><td>Marko Grujic</td></tr><tr><td>Marko Tiikkaja</td></tr><tr><td>Martin Heistermann</td></tr><tr><td>Martin Rakhmanov</td></tr><tr><td>Masahiko Sawada</td></tr><tr><td>Masahiro Ikeda</td></tr><tr><td>Masao Fujii</td></tr><tr><td>Masashi Kamura</td></tr><tr><td>Matheus Alcantara</td></tr><tr><td>Mats Kindahl</td></tr><tr><td>Matt Long</td></tr><tr><td>Matthew Sterrett</td></tr><tr><td>Matthias van de Meent</td></tr><tr><td>Matthieu Denais</td></tr><tr><td>Matthijs van der Vleuten</td></tr><tr><td>Maxim Boguk</td></tr><tr><td>Maxim Orlov</td></tr><tr><td>Maxime Schoemans</td></tr><tr><td>Mehmet D. Ince</td></tr><tr><td>Melanie Plageman</td></tr><tr><td>Melih Mutlu</td></tr><tr><td>Meng Zhang</td></tr><tr><td>Merlin Moncure</td></tr><tr><td>Mert Alev</td></tr><tr><td>Michael Banck</td></tr><tr><td>Michael Malis</td></tr><tr><td>Michael Paquier</td></tr><tr><td>Michael Schönitzer</td></tr><tr><td>Mikael Gustavsson</td></tr><tr><td>Mikhail Gribkov</td></tr><tr><td>Mikhail Kot</td></tr><tr><td>Mikhail Litsarev</td></tr><tr><td>Mikhail Nikalayeu</td></tr><tr><td>Milosz Bieniek</td></tr><tr><td>Mingyang Zhen</td></tr><tr><td>Mircea Cadariu</td></tr><tr><td>Mohamed Ali</td></tr><tr><td>Moritz Sanft</td></tr><tr><td>Muhammad Taha Naveed</td></tr><tr><td>Mutaamba Maasha</td></tr><tr><td>Naga Appani</td></tr><tr><td>Natalya Aksman</td></tr><tr><td>Nathan Bossart</td></tr><tr><td>Nazir Bilal Yavuz</td></tr><tr><td>Neil Chen</td></tr><tr><td>Neil Conway</td></tr><tr><td>Niall Newman</td></tr><tr><td>Niccolò Fei</td></tr><tr><td>Nick Ivanov</td></tr><tr><td>Nicolas Adenis-Lamarre</td></tr><tr><td>Nikhil Kumar Veldanda</td></tr><tr><td>Nikhil Sontakke</td></tr><tr><td>Nikita Kalinin</td></tr><tr><td>Nikolay Samokhvalov</td></tr><tr><td>Nikolay Shaplov</td></tr><tr><td>Ning Sun</td></tr><tr><td>Ning Wu</td></tr><tr><td>Nisha Moond</td></tr><tr><td>Nishant Sharma</td></tr><tr><td>Nitin Jadhav</td></tr><tr><td>Nitin Motiani</td></tr><tr><td>Niyas Sait</td></tr><tr><td>Noah Misch</td></tr><tr><td>Noboru Saito</td></tr><tr><td>Noriyoshi Shinoda</td></tr><tr><td>Oleg Ivanov</td></tr><tr><td>Oleg Samoylov</td></tr><tr><td>Oleg Sibiryakov</td></tr><tr><td>Oleg Tkachenko</td></tr><tr><td>Oleg Tselebrovskiy</td></tr><tr><td>Oli Sennhauser</td></tr><tr><td>Oliver Ford</td></tr><tr><td>Oreo Yang</td></tr><tr><td>Orestis Markou</td></tr><tr><td>Osama Abdul Qader</td></tr><tr><td>Palak Chaturvedi</td></tr><tr><td>Palayret Jacques</td></tr><tr><td>Patrick Reynolds</td></tr><tr><td>Patrick Stählin</td></tr><tr><td>Paul Bunn</td></tr><tr><td>Paul Gerste</td></tr><tr><td>Paul Jungwirth</td></tr><tr><td>Paul Kim</td></tr><tr><td>Paul Ramsey</td></tr><tr><td>Pavel Borisov</td></tr><tr><td>Pavel Kohout</td></tr><tr><td>Pavel Kopylov</td></tr><tr><td>Pavel Luzanov</td></tr><tr><td>Pavel Seleznev</td></tr><tr><td>Pavel Stehule</td></tr><tr><td>Pavel Tyslacki</td></tr><tr><td>Pavlo Golub</td></tr><tr><td>Pedro Brantes</td></tr><tr><td>Peng Wang</td></tr><tr><td>Peter Eisentraut</td></tr><tr><td>Peter Geoghegen</td></tr><tr><td>Peter Mitteregger</td></tr><tr><td>Peter Smith</td></tr><tr><td>Pierre Ducroquet</td></tr><tr><td>Pierre Forstmann</td></tr><tr><td>Pierre Senellart</td></tr><tr><td>Pierrick Chovelon</td></tr><tr><td>Potapov Alexander</td></tr><tr><td>Pradeep Kumar</td></tr><tr><td>Przemyslaw Sztoch</td></tr><tr><td>Qifan Liu</td></tr><tr><td>Qing Zhang</td></tr><tr><td>Quan Zongliang</td></tr><tr><td>Radim Marek</td></tr><tr><td>Rafia Sabih</td></tr><tr><td>Rahila Syed</td></tr><tr><td>Rambabu V</td></tr><tr><td>Ran Benita</td></tr><tr><td>Ranier Vilela</td></tr><tr><td>Renan Davanzo</td></tr><tr><td>Renli Zou</td></tr><tr><td>Renzo Dani</td></tr><tr><td>Richard Guo</td></tr><tr><td>Richard Neill</td></tr><tr><td>Rick de Jager</td></tr><tr><td>Rintaro Ikeda</td></tr><tr><td>Rithvika Devisetti</td></tr><tr><td>Robert Haas</td></tr><tr><td>Robert Pang</td></tr><tr><td>Robert Treat</td></tr><tr><td>Rogers Wang</td></tr><tr><td>Rohit Prasad</td></tr><tr><td>Roman Khapov</td></tr><tr><td>Ronan Dunklau</td></tr><tr><td>Ruben Ruiz</td></tr><tr><td>Rui Zhao</td></tr><tr><td>Ruikai Peng</td></tr><tr><td>Runyuan He</td></tr><tr><td>Ruohang Feng</td></tr><tr><td>Rustam Allakov</td></tr><tr><td>Rustam Khamidullin</td></tr><tr><td>Ryan Bird</td></tr><tr><td>Ryo Kanbayashi</td></tr><tr><td>Ryo Matsumura</td></tr><tr><td>Sadhuprasad Patro</td></tr><tr><td>Sahitya Chandra</td></tr><tr><td>Sajeeb Lohani</td></tr><tr><td>Sami Imseih</td></tr><tr><td>Samuel Thibault</td></tr><tr><td>Sandeep Thakkar</td></tr><tr><td>Sandro Santilli</td></tr><tr><td>Sanjaya Waruna</td></tr><tr><td>Sarath Kumar</td></tr><tr><td>Satya Narlapuram</td></tr><tr><td>Satyanarayana Narlapuram</td></tr><tr><td>Sehrope Sarkuni</td></tr><tr><td>Semih Dogan</td></tr><tr><td>Sergei Glukhov</td></tr><tr><td>Sergei Kornilov</td></tr><tr><td>Sergei Patiakin</td></tr><tr><td>Sergey Fukanchik</td></tr><tr><td>Sergey Koposov</td></tr><tr><td>Sergey Prokhorenko</td></tr><tr><td>Sergey Shinderuk</td></tr><tr><td>Sergey Soloviev</td></tr><tr><td>Sergey Tatarintsev</td></tr><tr><td>Sergey Zhuravlev</td></tr><tr><td>Shengbin Zhao</td></tr><tr><td>Shenhao Wang</td></tr><tr><td>Shihao Zhong</td></tr><tr><td>Shinya Kato</td></tr><tr><td>Shinya Sugamoto</td></tr><tr><td>Shishir Sharma</td></tr><tr><td>Shixin Wang</td></tr><tr><td>Shiyu Qin</td></tr><tr><td>Shlok Kyal</td></tr><tr><td>Shruthi Gowda</td></tr><tr><td>Shubham Khanna</td></tr><tr><td>Shveta Malik</td></tr><tr><td>Siddharth Kothari</td></tr><tr><td>Sirisha Chamarthi</td></tr><tr><td>Solaimurugan V</td></tr><tr><td>Songjin Zhou</td></tr><tr><td>Sophie Alpert</td></tr><tr><td>Soumya S Murali</td></tr><tr><td>Srinath Reddy Sadipiralla</td></tr><tr><td>Srirama Kucherlapati</td></tr><tr><td>Stepan Neretin</td></tr><tr><td>Stephan Springl</td></tr><tr><td>Stéphane Schildknecht</td></tr><tr><td>Stephane Tachoires</td></tr><tr><td>Stephen Frost</td></tr><tr><td>Steve Baldwin</td></tr><tr><td>Steve Lau</td></tr><tr><td>Steven Niu</td></tr><tr><td>Stolpovskikh Danil</td></tr><tr><td>Sungwoo Chang</td></tr><tr><td>Sunil S</td></tr><tr><td>Surya Poondla</td></tr><tr><td>Suyang Zhong</td></tr><tr><td>Sven Klemm</td></tr><tr><td>Swirl Smog Dowry</td></tr><tr><td>Sylvie Mayer</td></tr><tr><td>Taiki Koshino</td></tr><tr><td>Takamichi Osumi</td></tr><tr><td>Tan Yang</td></tr><tr><td>Tan Zhen</td></tr><tr><td>Tatsuhito Kasahara</td></tr><tr><td>Tatsuo Ishii</td></tr><tr><td>Tatsuro Yamada</td></tr><tr><td>Tatsuya Kawata</td></tr><tr><td>Temuri Doghonadze</td></tr><tr><td>Tender Wang</td></tr><tr><td>Tenglong Gu</td></tr><tr><td>Thom Brown</td></tr><tr><td>Thomas Gabriel de Medeiros Silva</td></tr><tr><td>Thomas Kellerer</td></tr><tr><td>Thomas Munro</td></tr><tr><td>Tianchen Zhang</td></tr><tr><td>Tiancheng Ge</td></tr><tr><td>Tim Wood</td></tr><tr><td>Timur Magomedov</td></tr><tr><td>Tingchuan Sun</td></tr><tr><td>Tobias Bussmann</td></tr><tr><td>Todd Lang</td></tr><tr><td>Todd Liebenschutz-Jones</td></tr><tr><td>Tom Lane</td></tr><tr><td>Tomas Vondra</td></tr><tr><td>Tomer Fichman</td></tr><tr><td>Torsten Förtsch</td></tr><tr><td>Torsten Rupp</td></tr><tr><td>Tristan Partin</td></tr><tr><td>Tushar Ahuja</td></tr><tr><td>Tyler Smart</td></tr><tr><td>Ulisses de Mello dos Santos</td></tr><tr><td>Vaibhav Dalvi</td></tr><tr><td>Vaibhav Jain</td></tr><tr><td>Vaibhave Sekar</td></tr><tr><td>Valery Gubanov</td></tr><tr><td>Varik Matevosyan</td></tr><tr><td>Vasuki M</td></tr><tr><td>Victor Yegorov</td></tr><tr><td>Vignesh C</td></tr><tr><td>Vik Fearing</td></tr><tr><td>Viktor Holmberg</td></tr><tr><td>Viktor Leis</td></tr><tr><td>Vinod Sridharan</td></tr><tr><td>Vishal Prasanna</td></tr><tr><td>Vismay Tiwari</td></tr><tr><td>Vitaly Davydov</td></tr><tr><td>Vlad Lesin</td></tr><tr><td>Vladimir Tokarev</td></tr><tr><td>Walid Ibrahim</td></tr><tr><td>Wenhui Qiu</td></tr><tr><td>Xiangyu Liang</td></tr><tr><td>Xiaohui Liu</td></tr><tr><td>Xiaopeng Wang</td></tr><tr><td>Xing Guo</td></tr><tr><td>Xingbin She</td></tr><tr><td>Xingwang Xiang</td></tr><tr><td>Xueyu Gao</td></tr><tr><td>Xuneng Zhou</td></tr><tr><td>Xunqi Hu</td></tr><tr><td>Yang Zhu</td></tr><tr><td>Yanjie Zhao</td></tr><tr><td>Yanliang Lei</td></tr><tr><td>Yaroslav Saburov</td></tr><tr><td>Yaroslav Syrytsia</td></tr><tr><td>Yasuo Honda</td></tr><tr><td>Yi Ding</td></tr><tr><td>Yilin Zhang</td></tr><tr><td>Yingying Chen</td></tr><tr><td>Yiyang Liu</td></tr><tr><td>Yonghao Lee</td></tr><tr><td>Yonghwa Lee</td></tr><tr><td>Yu Wang</td></tr><tr><td>Yuan Li</td></tr><tr><td>Yuanchao Zhang</td></tr><tr><td>Yuanzhou Yang</td></tr><tr><td>Yuchen Li</td></tr><tr><td>Yuefei Shi</td></tr><tr><td>Yuelin Wang</td></tr><tr><td>Yugo Nagata</td></tr><tr><td>Yuhang Qiu</td></tr><tr><td>Yuhang Wu</td></tr><tr><td>Yura Sokolov</td></tr><tr><td>Yuri Zamyatin</td></tr><tr><td>Yuxiao Guo</td></tr><tr><td>Zane Duffield</td></tr><tr><td>Zechman, Derek S</td></tr><tr><td>Zengqi Gao</td></tr><tr><td>Zepeng Zhang</td></tr><tr><td>Zexin Li</td></tr><tr><td>Zhang Hu</td></tr><tr><td>Zhang Mingli</td></tr><tr><td>Zheng Tao</td></tr><tr><td>Zheng Wang</td></tr><tr><td>Zheng Yu</td></tr><tr><td>Zhenpeng Lin</td></tr><tr><td>Zhenwei Shang</td></tr><tr><td>Zhibai Song</td></tr><tr><td>Zhibin Wang</td></tr><tr><td>Zhihong Yu</td></tr><tr><td>Zhijie Hou</td></tr><tr><td>Zhiyuan Su</td></tr><tr><td>Zhou Digoal</td></tr><tr><td>Zizhen Qiao</td></tr><tr><td>Zizhuan Liu</td></tr><tr><td>Zsolt Parragi</td></tr></table>

---

原文：[PostgreSQL 19.0 Documentation](https://www.postgresql.org/docs/19/release-19.html)（原文版本：19.0；核對日期：2026-12-02）
