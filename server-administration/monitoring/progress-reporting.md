<a id="PROGRESS-REPORTING"></a>

## 27.4. 進度回報 [#](#progress-reporting) <a href="#progress-reporting" id="progress-reporting"></a>

[27.4.1. ANALYZE 進度回報](progress-reporting/analyze-progress-reporting.md#analyze-progress-reporting)

[27.4.2. CLUSTER 進度回報](progress-reporting/cluster-progress-reporting.md#cluster-progress-reporting)

[27.4.3. COPY 進度回報](progress-reporting/copy-progress-reporting.md#copy-progress-reporting)

[27.4.4. CREATE INDEX 進度回報](progress-reporting/create-index-progress-reporting.md#create-index-progress-reporting)

[27.4.5. REPACK 進度回報](progress-reporting.md#repack-progress-reporting)

[27.4.6. VACUUM 進度回報](progress-reporting/vacuum-progress-reporting.md#vacuum-progress-reporting)

[27.4.7. 基礎備份進度回報](progress-reporting/basebackup-progress-reporting.md#basebackup-progress-reporting)

PostgreSQL 具備在命令執行期間，
回報特定命令執行進度的能力。目前支援進度回報的命令，
僅有 `ANALYZE`、
`COPY`、`CREATE INDEX`、
`REPACK`（以及其已過時的拼寫形式 `CLUSTER`）、
`VACUUM`，
以及 [BASE_BACKUP](../../internals/protocol/protocol-replication.md#PROTOCOL-REPLICATION-BASE-BACKUP)
（也就是 [pg_basebackup](../../reference/reference-client/app-pgbasebackup.md)
用來取得基礎備份時所發出的複寫命令）。
未來可能會擴充支援的命令範圍。

### 27.4.1. ANALYZE 進度回報 [#](#analyze-progress-reporting) <a href="#analyze-progress-reporting" id="analyze-progress-reporting"></a>

完整內容請見 [27.4.1. ANALYZE 進度回報](progress-reporting/analyze-progress-reporting.md#analyze-progress-reporting)。

### 27.4.2. CLUSTER 進度回報 [#](#cluster-progress-reporting) <a href="#cluster-progress-reporting" id="cluster-progress-reporting"></a>

完整內容請見 [27.4.2. CLUSTER 進度回報](progress-reporting/cluster-progress-reporting.md#cluster-progress-reporting)。

### 27.4.3. COPY 進度回報 [#](#copy-progress-reporting) <a href="#copy-progress-reporting" id="copy-progress-reporting"></a>

完整內容請見 [27.4.3. COPY 進度回報](progress-reporting/copy-progress-reporting.md#copy-progress-reporting)。

### 27.4.4. CREATE INDEX 進度回報 [#](#create-index-progress-reporting) <a href="#create-index-progress-reporting" id="create-index-progress-reporting"></a>

完整內容請見 [27.4.4. CREATE INDEX 進度回報](progress-reporting/create-index-progress-reporting.md#create-index-progress-reporting)。

<a id="REPACK-PROGRESS-REPORTING"></a>

### 27.4.5. REPACK 進度回報 [#](#repack-progress-reporting) <a href="#repack-progress-reporting" id="repack-progress-reporting"></a>

每當 `REPACK`、`CLUSTER` 或 `VACUUM FULL` 正在執行時，`pg_stat_progress_repack` 檢視表中，就會針對每個目前正在執行這些命令之一的後端，各含有一列。下方的表格說明了會被回報的資訊，並提供如何解讀這些資訊的說明。

<a id="PG-STAT-PROGRESS-REPACK-VIEW"></a>

### 表 27.48. `pg_stat_progress_repack` 檢視表 [#](#pg-stat-progress-repack-view) <a href="#pg-stat-progress-repack-view" id="pg-stat-progress-repack-view"></a>

<table border="1" class="table" summary="pg_stat_progress_repack View"><colgroup><col/></colgroup><thead><tr><th class="catalog_table_entry"><p class="column_definition">
       欄位型別
      </p>
<p>
       說明
      </p></th></tr></thead><tbody><tr><td class="catalog_table_entry"><p class="column_definition">
<code class="structfield">pid</code> <code class="type">integer</code>
</p>
<p>
       後端的程序 ID。
      </p></td></tr><tr><td class="catalog_table_entry"><p class="column_definition">
<code class="structfield">datid</code> <code class="type">oid</code>
</p>
<p>
       此後端所連線之資料庫的 OID。
      </p></td></tr><tr><td class="catalog_table_entry"><p class="column_definition">
<code class="structfield">datname</code> <code class="type">name</code>
</p>
<p>
       此後端所連線之資料庫的名稱。
      </p></td></tr><tr><td class="catalog_table_entry"><p class="column_definition">
<code class="structfield">relid</code> <code class="type">oid</code>
</p>
<p>
       正在處理之資料表的 OID。
      </p></td></tr><tr><td class="catalog_table_entry"><p class="column_definition">
<code class="structfield">command</code> <code class="type">text</code>
</p>
<p>
       目前正在執行的命令。可能是 <code class="command">CLUSTER</code>、
       <code class="command">REPACK</code> 或 <code class="command">VACUUM FULL</code>。
      </p></td></tr><tr><td class="catalog_table_entry"><p class="column_definition">
<code class="structfield">phase</code> <code class="type">text</code>
</p>
<p>
       目前的處理階段。請參閱<a class="xref" href="#repack-phases">表 27.49</a>。
      </p></td></tr><tr><td class="catalog_table_entry"><p class="column_definition">
<code class="structfield">repack_index_relid</code> <code class="type">oid</code>
</p>
<p>
       定義重寫後資料表排列順序之索引的 OID；若未要求依索引排序，則為零。
      </p></td></tr><tr><td class="catalog_table_entry"><p class="column_definition">
<code class="structfield">heap_tuples_scanned</code> <code class="type">bigint</code>
</p>
<p>
       已掃描的堆積元組數量。此計數器只會在階段為 <code class="literal">seq scanning heap</code>、<code class="literal">index scanning heap</code> 或 <code class="literal">writing new heap</code> 時才會前進。
      </p></td></tr><tr><td class="catalog_table_entry"><p class="column_definition">
<code class="structfield">heap_tuples_inserted</code> <code class="type">bigint</code>
</p>
<p>
       已插入的堆積元組數量。此計數器只會在階段為 <code class="literal">seq scanning heap</code>、<code class="literal">index scanning heap</code>、<code class="literal">writing new heap</code> 或 <code class="literal">catch-up</code> 時才會前進。
      </p></td></tr><tr><td class="catalog_table_entry"><p class="column_definition">
<code class="structfield">heap_tuples_updated</code> <code class="type">bigint</code>
</p>
<p>
       已更新的堆積元組數量。此計數器只會在階段為 <code class="literal">catch-up</code> 時才會前進。
      </p></td></tr><tr><td class="catalog_table_entry"><p class="column_definition">
<code class="structfield">heap_tuples_deleted</code> <code class="type">bigint</code>
</p>
<p>
       已刪除的堆積元組數量。此計數器只會在階段為 <code class="literal">catch-up</code> 時才會前進。
      </p></td></tr><tr><td class="catalog_table_entry"><p class="column_definition">
<code class="structfield">heap_blks_total</code> <code class="type">bigint</code>
</p>
<p>
       資料表中的堆積區塊總數。此數值是在 <code class="literal">seq scanning heap</code> 開始時回報的。
      </p></td></tr><tr><td class="catalog_table_entry"><p class="column_definition">
<code class="structfield">heap_blks_scanned</code> <code class="type">bigint</code>
</p>
<p>
       已掃描的堆積區塊數量。此計數器只會在階段為 <code class="literal">seq scanning heap</code> 時才會前進。
      </p></td></tr><tr><td class="catalog_table_entry"><p class="column_definition">
<code class="structfield">index_rebuild_count</code> <code class="type">bigint</code>
</p>
<p>
       已重建的索引數量。此計數器只會在階段為 <code class="literal">rebuilding index</code> 時才會前進。
      </p></td></tr></tbody></table>

<br><a id="REPACK-PHASES"></a>

### 表 27.49. REPACK 各階段 [#](#repack-phases) <a href="#repack-phases" id="repack-phases"></a>

<table border="1" class="table" summary="REPACK Phases"><colgroup><col class="col1"/><col class="col2"/></colgroup><thead><tr><th>階段</th><th>說明</th></tr></thead><tbody><tr><td><code class="literal">initializing</code></td><td>
       此命令正在準備開始掃描堆積。預期此階段耗時應非常短暫，但 <code class="command">REPACK CONCURRENTLY</code> 例外：此階段還涵蓋啟用邏輯解碼並將其初始化。若 <a class="xref" href="https://www.postgresql.org/docs/19/runtime-config-preset.html#GUC-EFFECTIVE-WAL-LEVEL">effective_wal_level</a> 已經是 <code class="literal">logical</code>，啟用時就沒有要做的事；否則會等待所有程序確認它們已開始寫入邏輯解碼所需的額外 WAL 資訊。接著，初始化會等待所有已分配交易 ID 的交易結束，包括在等待期間才開始的交易，因此此階段可能比命令開始時執行最久的交易還要久。這也包括任何其他的 <code class="command">REPACK CONCURRENTLY</code>，因為它會持有交易 ID 直到完成為止。
     </td></tr><tr><td><code class="literal">seq scanning heap</code></td><td>
       此命令目前正在使用循序掃描來掃描資料表。
     </td></tr><tr><td><code class="literal">index scanning heap</code></td><td>
       <code class="command">REPACK</code> 目前正在使用索引掃描來掃描資料表。
     </td></tr><tr><td><code class="literal">sorting tuples</code></td><td>
       <code class="command">REPACK</code> 目前正在排序元組。
     </td></tr><tr><td><code class="literal">writing new heap</code></td><td>
       <code class="command">REPACK</code> 目前正在寫入新的堆積。
     </td></tr><tr><td><code class="literal">catch-up</code></td><td>
       <code class="command">REPACK CONCURRENTLY</code> 目前正在處理其他交易於先前任一階段期間所執行的 DML 命令。此階段也涵蓋等待交換檔案所需的 <code class="literal">ACCESS EXCLUSIVE</code> 鎖定，因此被衝突鎖定阻擋的命令會停留在此階段。非並行模式時會略過此階段。
     </td></tr><tr><td><code class="literal">swapping relation files</code></td><td>
       此命令目前正在將新建立的檔案交換就位。
     </td></tr><tr><td><code class="literal">rebuilding index</code></td><td>
       此命令目前正在重建索引。
     </td></tr><tr><td><code class="literal">performing final cleanup</code></td><td>
       此命令正在執行最後的清理。此階段完成後，<code class="command">REPACK</code> 就會結束。
     </td></tr></tbody></table>

<br>

### 27.4.6. VACUUM 進度回報 [#](#vacuum-progress-reporting) <a href="#vacuum-progress-reporting" id="vacuum-progress-reporting"></a>

完整內容請見 [27.4.6. VACUUM 進度回報](progress-reporting/vacuum-progress-reporting.md#vacuum-progress-reporting)。

### 27.4.7. 基礎備份進度回報 [#](#basebackup-progress-reporting) <a href="#basebackup-progress-reporting" id="basebackup-progress-reporting"></a>

完整內容請見 [27.4.7. 基礎備份進度回報](progress-reporting/basebackup-progress-reporting.md#basebackup-progress-reporting)。


---

原文：[PostgreSQL 19.0 Documentation](https://www.postgresql.org/docs/19/progress-reporting.html)（原文版本：19.0；核對日期：2026-12-06）
