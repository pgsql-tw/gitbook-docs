<a id="SQL-REPACK"></a>

<a id="id-1.9.3.165.1"></a>

# REPACK

REPACK — 重寫資料表以回收磁碟空間

## 語法

```

REPACK [ ( option [, ...] ) ] [ table_and_columns [ USING INDEX [ index_name ] ] ]
REPACK [ ( option [, ...] ) ] USING INDEX

where option can be one of:

    VERBOSE [ boolean ]
    ANALYZE [ boolean ]
    CONCURRENTLY [ boolean ]

and table_and_columns is:

    table_name [ ( column_name [, ...] ) ]
```

<a id="id-1.9.3.165.5"></a>

## 說明

`REPACK` 會回收死亡元組所占用的儲存空間。與 `VACUUM` 不同，它的做法是將 *`table_name`* 所指定資料表的全部內容重寫到一個沒有多餘空間的新磁碟檔案中（`fillfactor` 儲存參數所保留的空間除外），讓未使用的空間得以歸還給作業系統。

若未指定 *`table_name`*，`REPACK` 會處理目前資料庫中，目前使用者擁有 `MAINTAIN` 權限的每個資料表與具體化檢視表。這種形式的 `REPACK` 不能在交易區塊內執行。此外，使用 `CONCURRENTLY` 選項時不允許這種形式。

如果指定了 `USING INDEX` 子句，資料列會依據索引的資訊進行實體重新排序。請參閱下方的[叢集化注意事項](#notes-on-clustering "Notes on Clustering")。

資料表在重新整理期間會被取得 `ACCESS EXCLUSIVE` 鎖，除非指定了 `CONCURRENTLY` 選項。關於此選項的影響，請參閱[並行操作注意事項](#notes-on-concurrent-operation "Notes on Concurrent Operation")。

<a id="id-1.9.3.165.6"></a>

## 參數

<dl class="variablelist"><dt><span class="term"><em class="replaceable"><code>table_name</code></em></span></dt><dd><p>
      資料表的名稱（可以加上綱要限定）。
     </p></dd><dt><span class="term"><em class="replaceable"><code>column_name</code></em></span></dt><dd><p>
      要分析的特定欄位名稱。預設為所有欄位。如果指定了欄位清單，也必須指定 <code class="literal">ANALYZE</code>。
     </p></dd><dt><span class="term"><em class="replaceable"><code>index_name</code></em></span></dt><dd><p>
      索引的名稱。
     </p></dd><dt><span class="term"><code class="literal">CONCURRENTLY</code></span></dt><dd><p>
      允許其他交易在資料表重新整理期間使用該資料表。詳情請參閱<a class="xref" href="#notes-on-concurrent-operation" title="Notes on Concurrent Operation">並行操作注意事項</a>。
     </p></dd><dt><span class="term"><code class="literal">VERBOSE</code></span></dt><dd><p>
      在重新整理每個資料表時，以 <code class="literal">INFO</code> 層級輸出進度報告。
     </p></dd><dt><span class="term"><code class="literal">ANALYZE</code><br/></span><span class="term"><code class="literal">ANALYSE</code></span></dt><dd><p>
      在重新整理後對資料表執行 <a class="xref" href="sql-analyze.md" title="ANALYZE"><span class="refentrytitle">ANALYZE</span></a>。目前只有在指定單一（非分割）資料表時才支援此功能。此選項不能在交易區塊內使用，也不能從函式、程序或 <code class="command">DO</code> 區塊中使用。
     </p></dd><dt><span class="term"><em class="replaceable"><code>boolean</code></em></span></dt><dd><p>
      指定所選的選項應開啟或關閉。你可以寫 <code class="literal">TRUE</code>、<code class="literal">ON</code> 或 <code class="literal">1</code> 來啟用選項，寫 <code class="literal">FALSE</code>、<code class="literal">OFF</code> 或 <code class="literal">0</code> 來停用。<em class="replaceable"><code>boolean</code></em> 值也可以省略，此時視為 <code class="literal">TRUE</code>。
     </p></dd></dl>

<a id="SQL-REPACK-NOTES"></a>

## 注意事項

要重新整理資料表，必須擁有該資料表的 `MAINTAIN` 權限。

`REPACK` 的主要用途是移除膨脹，並在搭配 `USING INDEX` 時將資料表叢集化，以提升效能。雖然它也會推進資料表的 `relfrozenxid` 與 `relminmxid`，但它並不是防止交易 ID 或 multixact ID 回捲的好方法：它會重寫整個資料表及其所有索引，因此所需時間遠比 `VACUUM` 長，而且可能在大部分工作完成後才失敗，尤其是在忙碌的資料表上使用 `CONCURRENTLY` 時。因此建議改用 `VACUUM`（請參閱[第 24.1.5 節](https://www.postgresql.org/docs/19/routine-vacuuming.html#VACUUM-FOR-WRAPAROUND "24.1.5. Preventing Transaction ID Wraparound Failures")）。當資料表接近回捲時，`VACUUM` 會自行略過索引清理（請參閱 [vacuum_failsafe_age](https://www.postgresql.org/docs/19/runtime-config-vacuum.html#GUC-VACUUM-FAILSAFE-AGE)），而它的 [`INDEX_CLEANUP OFF`](sql-vacuum.md "VACUUM") 選項可以更早達到相同效果。

如果資料表上有無效的索引，`REPACK` 會拒絕處理該資料表。使用者必須事先刪除或重建這類索引。

`REPACK` 執行期間，[search_path](https://www.postgresql.org/docs/19/runtime-config-client.html#GUC-SEARCH-PATH) 會暫時變更為 `pg_catalog, pg_temp`。

每個執行 `REPACK` 的後端都會在 `pg_stat_progress_repack` 檢視表中回報其進度。詳情請參閱[第 27.4.5 節](https://www.postgresql.org/docs/19/progress-reporting.html#REPACK-PROGRESS-REPORTING "27.4.5. REPACK Progress Reporting")。

重新整理分割資料表時，會重新整理其每個分割區。如果指定了索引，每個分割區會使用該索引對應的分割區進行重新整理。對分割資料表執行的 `REPACK` 不能在交易區塊內執行。

<a id="SQL-REPACK-NOTES-ON-CLUSTERING"></a>

### 叢集化注意事項 <a href="#notes-on-clustering" id="notes-on-clustering"></a>

如果指定了 `USING INDEX` 子句，資料表中的資料列會依指定索引所隱含的順序進行實體重新排列；這稱為*叢集化*（clustering）。這可能會影響效能：若你是隨機存取資料表中的單一資料列，資料在資料表中的實際順序並不重要。然而，若你傾向於比其他資料更常存取某些資料，而且有一個索引會把這些資料歸在一起，那麼使用叢集化會讓你受益。若你要從資料表中查詢某個範圍的索引值，或查詢一個有多筆相符資料列的單一索引值，叢集化會有幫助，因為一旦索引找出第一筆相符資料列所在的資料表頁面，其他所有相符的資料列很可能已經位於同一個資料表頁面上，因此可以節省磁碟存取並加快查詢速度。

對於 B-Tree 索引，叢集化使用的順序是該索引的線性排序順序。其他可叢集化的索引存取方法可能使用不同的排序策略，而且不一定對應任何 SQL 排序順序。如果指令中指定了索引名稱，就會使用該索引，並將其記錄為資料表的叢集索引。（提供給 `CLUSTER` 指令的索引也同樣適用。）如果未指定索引名稱，則會使用已設定為叢集索引的索引；若未設定任何叢集索引，則會拋出錯誤。可以使用 `ALTER TABLE ... CLUSTER ON` 手動設定索引，並以 `ALTER TABLE ... SET WITHOUT CLUSTER` 重設。

叢集化是一次性的操作：之後資料表更新時，變更不會被叢集化。也就是說，系統不會嘗試依叢集順序儲存新增或更新的資料列。（如有需要，可以再次下達指令，定期重新叢集化。此外，將資料表的 `fillfactor` 儲存參數設為小於 100%，有助於在更新期間維持叢集順序，因為只要同一頁面有足夠空間，更新後的資料列就會保留在該頁面上。）

以 B-Tree 索引進行叢集化時，`REPACK` 可以使用指定索引上的索引掃描，或先循序掃描再排序的方式來重寫資料表。它會依據規劃器的成本參數與可用的統計資訊，嘗試選擇較快的方法。以 B-Tree 以外存取方法的索引進行叢集化時，`REPACK` 一律使用索引掃描。

由於規劃器會記錄資料表排序方式的統計資訊，建議指定 `ANALYZE` 選項，或對剛重新整理的資料表執行 [`ANALYZE`](sql-analyze.md "ANALYZE")。否則，規劃器可能會選出不佳的查詢計畫。

如果 `REPACK USING INDEX` 中未指定資料表名稱，則會處理所有已定義叢集索引、且呼叫者擁有權限的資料表。

<a id="SQL-REPACK-NOTES-ON-RESOURCES"></a>

### 資源注意事項

`REPACK` 會建立資料表及其所有索引的暫存副本，因此你需要的磁碟可用空間至少等於資料表大小與各索引大小的總和。

如果提供了 `USING INDEX` 子句，且規劃器選擇以循序掃描加排序的方式實作，那麼除了上述空間之外，還需要一個最大可達資料表大小的暫存排序檔。這種方法通常比索引掃描快，但若無法容忍其磁碟空間需求，可以暫時將 [enable_sort](https://www.postgresql.org/docs/19/runtime-config-query.html#GUC-ENABLE-SORT) 設為 `off` 來停用這個選擇；如果資料表不需要重新排序，也可以省略 `USING INDEX`。

就交易 ID 回捲而言（請參閱[第 24.1.5 節](https://www.postgresql.org/docs/19/routine-vacuuming.html#VACUUM-FOR-WRAPAROUND "24.1.5. Preventing Transaction ID Wraparound Failures")），`REPACK` 會被視為單一長時間執行的交易，這會阻止 `VACUUM` 清除其他資料表中的死亡資料列。重新整理非常大的資料表時，建議監控執行 `REPACK` 之程序的 `pg_stat_activity.backend_xid`，以免造成其他資料表過度膨脹。

建議在重新整理之前，將 [maintenance_work_mem](https://www.postgresql.org/docs/19/runtime-config-resource.html#GUC-MAINTENANCE-WORK-MEM) 設為合理的較大值（但不要超過你能分配給 `REPACK` 操作的 RAM 容量）。

<a id="SQL-REPACK-NOTES-ON-CONCURRENTLY"></a>

### 並行操作注意事項 <a href="#notes-on-concurrent-operation" id="notes-on-concurrent-operation"></a>

### 警告

帶有 `CONCURRENTLY` 選項的 `REPACK` 並非 MVCC 安全。重新整理的交易提交後，對於使用重新整理開始前所取得之快照的並行交易而言，該資料表會顯示為空的。詳情請參閱[第 13.6 節](../../the-sql-language/mvcc/mvcc-caveats.md "13.6. Caveats")。

`REPACK` 會將資料表的內容（忽略死亡元組）依指定索引排序後複製到一個新檔案，並為每個索引也建立一個新檔案。接著，它會將資料表及所有索引的新舊檔案互換，並刪除舊檔案。若未使用 `CONCURRENTLY` 選項，會在一開始就取得 `ACCESS EXCLUSIVE` 鎖，並在整個操作期間持續持有，以確保處理期間舊檔案不會變動；否則，任何並行的變更都會因檔案互換而遺失。

相較之下，指定 `CONCURRENTLY` 選項時，操作的大部分是在持有 `SHARE UPDATE EXCLUSIVE` 鎖的情況下執行，只有在互換資料表與索引檔案的最後階段才會取得 `ACCESS EXCLUSIVE` 鎖。建立新資料表與索引檔案期間所發生的資料變更，會透過邏輯解碼（請參閱[第 47 章](../../server-programming/logicaldecoding/README.md "Chapter 47. Logical Decoding")）擷取，並在要求 `ACCESS EXCLUSIVE` 鎖之前套用。取得該鎖之後，會對剩餘已擷取的並行資料變更進行最後一輪處理，然後互換檔案。因此，該鎖通常只會持有很短的時間，長短取決於等待取得鎖期間所累積的變更量。

處理這些並行變更時，每個被並行更新或刪除的元組都需要固定的少量記憶體，且不受 [maintenance_work_mem](https://www.postgresql.org/docs/19/runtime-config-resource.html#GUC-MAINTENANCE-WORK-MEM) 限制；如果在 `REPACK` 執行期間有超過約 1.04 億個資料列被並行更新或刪除，指令就會失敗。此外，所有並行變更的完整元組資料（未被 `UPDATE` 修改的 TOAST 欄位除外）會另外儲存在磁碟上。

如果其他交易在重新整理期間對該資料表執行 DDL 指令，`REPACK (CONCURRENTLY)` 可能無法完成。

`REPACK (CONCURRENTLY) USING INDEX` 不會嘗試排序重新整理開始後才插入資料表的資料列。

在下列情況下不能使用 `CONCURRENTLY` 選項：

* 該關聯不是資料表（例如它是具體化檢視表）。
* 該資料表為 `UNLOGGED`。
* 該資料表已分割。
* 該資料表沒有主鍵，也沒有以索引為基礎的複寫識別。
* 該資料表是系統目錄或 TOAST 資料表。
* 該資料表的存取方法不是 `heap`。
* 該資料表使用 [`user_catalog_table`](https://www.postgresql.org/docs/19/sql-createtable.html#RELOPTION-USER-CATALOG-TABLE) 儲存參數宣告為目錄資料表。
* `REPACK` 在交易區塊內執行。
* [`max_repack_replication_slots`](https://www.postgresql.org/docs/19/runtime-config-replication.html#GUC-MAX-REPACK-REPLICATION-SLOTS) 設定參數不允許再建立一個複寫插槽。

<a id="id-1.9.3.165.8"></a>

## 範例

重新整理資料表 `employees`：

```

REPACK employees;
```

依據資料表 `employees` 的索引 `employees_ind` 重新整理該資料表（由於指定了索引，這實際上就是叢集化）：

```

REPACK employees USING INDEX employees_ind;
```

以並行模式，依照先前使用過的同一個索引重新整理 `employees` 資料表：

```

REPACK (CONCURRENTLY) employees USING INDEX;
```

依實體順序重新整理資料表 `cases`，在重新整理完成後對指定欄位執行 `ANALYZE`，並顯示資訊訊息：

```

REPACK (ANALYZE, VERBOSE) cases (district, case_nr);
```

重新整理資料庫中你擁有 `MAINTAIN` 權限的所有資料表：

```

REPACK;
```

重新整理所有先前已設定叢集索引、且你擁有 `MAINTAIN` 權限的資料表，並顯示資訊訊息：

```

REPACK (VERBOSE) USING INDEX;
```

<a id="id-1.9.3.165.9"></a>

## 相容性

SQL 標準中沒有 `REPACK` 陳述式。

<a id="id-1.9.3.165.10"></a>

## 另請參閱

[第 27.4.5 節](https://www.postgresql.org/docs/19/progress-reporting.html#REPACK-PROGRESS-REPORTING "27.4.5. REPACK Progress Reporting")

---

原文：[PostgreSQL 19.0 Documentation](https://www.postgresql.org/docs/19/sql-repack.html)（原文版本：19.0；核對日期：2026-12-02）
