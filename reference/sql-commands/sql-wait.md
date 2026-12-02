<a id="SQL-WAIT"></a>

<a id="id-1.9.3.187.1"></a>

# WAIT

WAIT — 等待 WAL 到達目標 LSN

## 語法

```

WAIT FOR LSN 'lsn'
    [ WITH ( option [, ...] ) ]

where option can be:

    MODE 'mode'
    TIMEOUT 'timeout'
    NO_THROW

and mode can be:

    standby_replay | standby_write | standby_flush | primary_flush
```

<a id="id-1.9.3.187.5"></a>

## 說明

依指定的 *`mode`* 等待，直到到達指定的 *`lsn`*；模式決定要等待 WAL 被寫入、刷寫還是重播。如果未指定 *`timeout`* 或將其設為零，此指令會無限期等待 *`lsn`*。

逾時時會發出錯誤，除非在 WITH 子句中指定了 `NO_THROW`。對於待命模式（`standby_replay`、`standby_write`、`standby_flush`），如果伺服器在到達 *`lsn`* 之前被提升，也會發出錯誤。如果指定了 *`NO_THROW`*，此指令會改以狀態字串回報這些結果，而不是引發錯誤。

可能的回傳值為 `success`、`timeout` 及 `not in recovery`。

<a id="id-1.9.3.187.6"></a>

## 參數

<dl class="variablelist"><dt><span class="term"><em class="replaceable"><code>lsn</code></em></span></dt><dd><p> 指定要等待的目標 <acronym class="acronym">LSN</acronym>。 </p></dd><dt><span class="term"><code class="literal">WITH ( <em class="replaceable"><code>option</code></em> [, ...] )</code></span></dt><dd><p> 此子句指定等待操作的選擇性參數。支援下列參數：  </p><div class="variablelist"><dl class="variablelist"><dt><span class="term"><code class="literal">MODE</code> '<em class="replaceable"><code>mode</code></em>'</span></dt><dd><p> 指定要等待的 LSN 處理類型。若未指定，預設為 <code class="literal">standby_replay</code>。有效的模式為： </p><div class="itemizedlist"><ul class="itemizedlist" style="list-style-type: disc; "><li class="listitem"><p> <code class="literal">standby_replay</code>：等待該 LSN 在待命伺服器上被重播（套用到資料庫）。成功完成後，<code class="function">pg_last_wal_replay_lsn()</code> 會回傳大於或等於目標 LSN 的值。此模式只能在復原期間使用。 </p></li><li class="listitem"><p> <code class="literal">standby_write</code>：等待包含該 LSN 的 WAL 在待命伺服器上寫入磁碟，但不一定已經刷寫。這比 <code class="literal">standby_flush</code> 快，但提供的持久性保證較弱，因為資料可能仍位於作業系統緩衝區中。待命伺服器上既有的 WAL（來自基礎備份、封存還原或先前的串流）以及從主要伺服器新接收的 WAL，都能滿足此條件。此模式只能在復原期間使用。 </p></li><li class="listitem"><p> <code class="literal">standby_flush</code>：等待包含該 LSN 的 WAL 在待命伺服器上刷寫到磁碟。這提供了持久性保證，而不必等待 WAL 被套用。待命伺服器上既有的 WAL（來自基礎備份、封存還原或先前的串流）以及從主要伺服器新接收的 WAL，都能滿足此條件。此模式只能在復原期間使用。 </p></li><li class="listitem"><p> <code class="literal">primary_flush</code>：等待包含該 LSN 的 WAL 在主要伺服器上刷寫到磁碟。成功完成後，<code class="function">pg_current_wal_flush_lsn()</code> 會回傳大於或等於目標 LSN 的值。此模式只能在主要伺服器上使用（不能在復原期間使用）。 </p></li></ul></div></dd><dt><span class="term"><code class="literal">TIMEOUT</code> '<em class="replaceable"><code>timeout</code></em>'</span></dt><dd><p> 若有指定且 <em class="parameter"><code>timeout</code></em> 大於零，此指令會等待直到到達 <em class="parameter"><code>lsn</code></em>，或經過指定的 <em class="parameter"><code>timeout</code></em> 為止。值為零（預設值）表示此指令會無限期等待。 </p><p> <em class="parameter"><code>timeout</code></em> 是以毫秒為單位的時間長度。它也可以指定為一個字串，內容為數值後接時間單位（請參閱<a class="xref" href="https://www.postgresql.org/docs/19/config-setting.html#CONFIG-SETTING-NAMES-VALUES" title="19.1.1. Parameter Names and Values">第 19.1.1 節</a>）。最大值為 <code class="literal">2147483647 ms</code>。 </p><p> 小數值會四捨五入到最接近的毫秒。請注意，因此 <em class="parameter"><code>timeout</code></em> 若為半毫秒或更小，會捨入為零，也就是無限期等待。 </p></dd><dt><span class="term"><code class="literal">NO_THROW</code></span></dt><dd><p> 指定在逾時或於主要伺服器上執行時不拋出錯誤。在這種情況下，可以從回傳值取得結果狀態。 </p><p> 當 <code class="literal">timeout</code> 或 <code class="literal">not in recovery</code> 是應用程式打算自行處理的預期結果時，請使用此選項，例如重試等待、回報複寫延遲，或為後續操作改選其他伺服器。此時指令會以狀態回傳結果，應用程式必須先檢查該狀態，才能假設已到達目標 <acronym class="acronym">LSN</acronym>。若應用程式在未到達目標 <acronym class="acronym">LSN</acronym> 時絕不能繼續執行，請省略此選項，讓未成功的等待以錯誤中止正常執行。 </p><p> 回傳狀態也會讓明確交易保持可用；若未使用此選項，對應的錯誤會要求先回復該交易，或回復到某個交易儲存點，才能下達後續指令。 </p><p> 此選項只改變 <code class="literal">timeout</code> 與 <code class="literal">not in recovery</code> 的回報方式，其他錯誤仍會引發。這包括無效的輸入，例如格式錯誤的 <acronym class="acronym">LSN</acronym> 或無法辨識的選項值，以及等待開始前檢查的所有條件，例如在復原期間要求 <code class="literal">primary_flush</code>，或在等待待命伺服器 <acronym class="acronym">LSN</acronym> 時持有鎖。此選項也不會限制等待的時間長度；如需限制，請指定 <code class="literal">TIMEOUT</code>。 </p></dd></dl></div><p> </p></dd></dl>

<a id="id-1.9.3.187.7"></a>

## 輸出

<dl class="variablelist"><dt><span class="term"><code class="literal">success</code></span></dt><dd><p>
      此回傳值表示已成功到達目標 <em class="parameter"><code>lsn</code></em>。
     </p></dd><dt><span class="term"><code class="literal">timeout</code></span></dt><dd><p>
      此回傳值表示在到達目標 <em class="parameter"><code>lsn</code></em> 之前已經逾時。
     </p></dd><dt><span class="term"><code class="literal">not in recovery</code></span></dt><dd><p>
      此回傳值表示資料庫伺服器不在復原狀態。這可能表示資料庫伺服器在收到指令時並不在復原中（亦即在主要伺服器上執行），或是在到達目標 <em class="parameter"><code>lsn</code></em> 之前已被提升。在提升的情況下，此狀態表示發生了時間軸變更，應用程式應重新評估目標 LSN 是否仍然適用。
     </p></dd></dl>

<a id="id-1.9.3.187.8"></a>

## 注意事項

`WAIT` 必須以最上層指令執行，不能從函式、程序或 `DO` 區塊中執行。在目前交易持有快照時也不能執行。`WAIT` 本身不會取得快照，因此它可以在 `REPEATABLE READ` 或 `SERIALIZABLE` 交易中第一個取得快照的陳述式之前執行，但不能在其之後執行；在任何隔離等級下，當游標或匯出的快照持有快照時也不能執行。在此持有的快照可能會延遲重播，而 `standby_replay` 等待的正是重播，其他待命模式最終也可能需要等待重播。這也是 `WAIT` 是指令而非函式或程序的原因，因為函式與程序執行時會持有快照。

在復原進行中，當工作階段已持有鎖且尚未到達目標 *`lsn`* 時，以 `standby_replay`（預設）、`standby_write` 或 `standby_flush` 模式進行的等待會被拒絕。這樣的鎖可能使啟動程序直接或透過另一個工作階段等待此工作階段，而此工作階段又在等待啟動程序推進復原。這個循環在此工作階段這一側並不涉及鎖等待，因此死結偵測看不到它，也沒有任何機制能打破它。目標已經到達的等待會立即返回，因此一律允許。

請在交易區塊之外下達 `WAIT FOR`，或將它作為交易區塊的第一個陳述式，並在執行任何取得鎖的操作之前下達。這也是下方範例所示「讀取自身寫入」（read-your-writes）模式的自然順序：先等待目標 *`lsn`*，再執行需要看到該結果的查詢。請注意，在 `READ COMMITTED` 下，先前陳述式取得的鎖即使其快照已不存在，仍會繼續持有；因此即使隔離等級允許，放在這類陳述式之後的等待仍會被拒絕。

此限制同樣涵蓋 `standby_write` 與 `standby_flush`，即使串流複寫可以在不經過啟動程序的情況下推進這些位置。這兩個位置至少都會等於重播位置，因此在沒有運作中的 walreceiver 時，重播可能是它們唯一的推進來源。如果持有的鎖阻擋了重播，工作階段會等待重播推進，而重播則等待該工作階段釋放鎖。在串流複寫下，只有在 WAL 持續到達時，這些位置才會獨立推進。如果接收在到達目標之前停止，被阻擋的啟動程序無法重新啟動 walreceiver，也無法重播推進重新啟動點及回收 WAL 所需的較新檢查點記錄，因此 `pg_wal` 可能會被填滿，使接收在到達目標之前停止。因此，即使等待開始時串流處於運作中，此限制仍然適用。

`WAIT` 會依指定的 *`mode`* 等待，直到到達指定的 *`lsn`*。`standby_replay` 模式等待該 LSN 被重播（套用到資料庫）；在讀取使用非同步副本、寫入使用主要伺服器的情況下，只要目標 LSN 位於主要伺服器上相關寫入交易之 `COMMIT` 記錄結尾或之後，這個模式就有助於達成「讀取自身寫入」的一致性。`standby_flush` 模式等待 WAL 在副本上刷寫到持久儲存裝置，或已經從待命伺服器上既有的 WAL 重播。`standby_write` 模式等待 WAL 寫入作業系統，或已經被重播；對於新接收的 WAL，這比刷寫快，但提供的持久性保證較弱。`primary_flush` 模式等待 WAL 在主要伺服器上被刷寫。在所有情況下，最後一次修改的 LSN 都應該儲存在用戶端應用程式端或連線池端。

待命模式（`standby_replay`、`standby_write`、`standby_flush`）只能在復原期間使用，`primary_flush` 則只能在主要伺服器上使用。針對目前的伺服器狀態使用錯誤的模式會導致錯誤。如果待命伺服器在以待命模式等待期間被提升，此指令會回傳 `not in recovery`（若未指定 `NO_THROW` 則會拋出錯誤）。提升會建立新的時間軸，而所等待的 LSN 可能指向舊時間軸上的 WAL。

`WAIT` 只比較 LSN 數值，並不考量 WAL 記錄屬於哪一條時間軸。當待命伺服器跨越上游的時間軸切換繼續復原時，這一點就很重要，例如上游被提升的串接待命伺服器。在這種情況下，只要所選等待模式使用的位置到達或超過該 LSN 數值，`WAIT` 就會回傳 `success`，不論該 LSN 屬於哪一條時間軸。需要確認目標指向預期時間軸的應用程式，必須自行驗證時間軸。

在待命伺服器上，`WAIT` 工作階段可能會因復原衝突而被中斷。有些復原衝突是無法避免的，例如重播刪除資料表空間的操作時，會終止所有後端程序來解決衝突，不論它們正在做什麼。在待命伺服器上使用 `WAIT` 的應用程式應準備好處理這類中斷，例如重試指令或改用替代機制。

<a id="id-1.9.3.187.9"></a>

## 範例

你可以使用 `WAIT` 指令等待 `pg_lsn` 值。舉例來說，應用程式可以更新 `movie` 資料表，並取得一個位於相關寫入交易之 `COMMIT` 記錄結尾或之後的 lsn。在此處所示的預設自動提交模式下，`UPDATE` 會在後續的 `SELECT` 之前提交。由於 `synchronous_commit` 可能設為 `off`，此範例在主要伺服器上使用 `pg_current_wal_insert_lsn` 取得 lsn。

```

postgres=# UPDATE movie SET genre = 'Dramatic' WHERE genre = 'Drama';
UPDATE 100
postgres=# SELECT pg_current_wal_insert_lsn();
 pg_current_wal_insert_lsn
---------------------------
 0/0306EE20
(1 row)
```

接著，應用程式可以使用提交後從主要伺服器取得的 *`lsn`* 執行 `WAIT`。之後，在主要伺服器上所做的變更應保證在副本上可見。

```

postgres=# WAIT FOR LSN '0/0306EE20';
 status
---------
 success
(1 row)
postgres=# SELECT * FROM movie WHERE genre = 'Drama';
 genre
-------
(0 rows)
```

等待刷寫（資料在副本上已持久化）：

```

postgres=# WAIT FOR LSN '0/0306EE20' WITH (MODE 'standby_flush');
 status
---------
 success
(1 row)
```

等待寫入並設定逾時：

```

postgres=# WAIT FOR LSN '0/0306EE20' WITH (MODE 'standby_write', TIMEOUT '100ms', NO_THROW);
 status
---------
 success
(1 row)
```

在主要伺服器上等待刷寫：

```

postgres=# WAIT FOR LSN '0/0306EE20' WITH (MODE 'primary_flush');
 status
---------
 success
(1 row)
```

如果在逾時前未到達目標 LSN，會拋出錯誤：

```

postgres=# WAIT FOR LSN '0/0306EE20' WITH (TIMEOUT '0.1s');
ERROR:  timed out while waiting for target LSN 0/0306EE20 to be replayed; current standby_replay LSN 0/0306EA60
```

同一個範例改用帶有 *`NO_THROW`* 選項的 `WAIT`：

```

postgres=# WAIT FOR LSN '0/0306EE20' WITH (TIMEOUT '100ms', NO_THROW);
 status
---------
 timeout
(1 row)
```

---

原文：[PostgreSQL 19.0 Documentation](https://www.postgresql.org/docs/19/sql-wait.html)（原文版本：19.0；核對日期：2026-12-02）
