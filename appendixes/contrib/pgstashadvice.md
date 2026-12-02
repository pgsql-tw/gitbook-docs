<a id="PGSTASHADVICE"></a>

# F.33. pg_stash_advice — 儲存並自動套用計畫建議 [#](#f.33.-pg_stash_advice-store-and-automatically-apply-plan-advice) <a href="#f.33.-pg_stash_advice-store-and-automatically-apply-plan-advice" id="f.33.-pg_stash_advice-store-and-automatically-apply-plan-advice"></a>

<dl class="toc"><dt><span class="sect2"><a href="#f.33.1.-functions">F.33.1. 函式</a></span></dt><dt><span class="sect2"><a href="#f.33.2.-configuration-parameters">F.33.2. 設定參數</a></span></dt><dt><span class="sect2"><a href="#f.33.3.-author">F.33.3. 作者</a></span></dt></dl>

<a id="id-1.11.7.43.2"></a>

`pg_stash_advice` 擴充功能可讓你將[計畫建議](pgplanadvice.md "F.30. pg_plan_advice — help the planner get the right plan")字串暫存在動態共享記憶體中，以便自動套用。建議暫存區（`advice stash`）是從[查詢識別碼](https://www.postgresql.org/docs/19/runtime-config-statistics.html#GUC-COMPUTE-QUERY-ID)到計畫建議字串的對應。每當工作階段要規劃的查詢，其查詢 ID 出現在相關的建議暫存區中時，就會自動套用該計畫建議字串來引導規劃。請注意，建議暫存區儲存在動態配置的共享記憶體中。這表示在決定要暫存多少計畫建議時，必須留意記憶體的用量。建議暫存區及其內容也可以選擇自動保存到磁碟，並從磁碟重新載入；請參閱下文的 `pg_stash_advice.persist`。

要使用此模組，你需要在至少一個資料庫中執行 `CREATE EXTENSION pg_stash_advice`，以便取用管理建議暫存區的 SQL 函式。你還需要在所有希望此模組自動套用建議的工作階段中載入 `pg_stash_advice` 模組。通常最好的做法是將 `pg_stash_advice` 加入 [shared_preload_libraries](https://www.postgresql.org/docs/19/runtime-config-client.html#GUC-SHARED-PRELOAD-LIBRARIES) 並重新啟動伺服器。

符合上述條件後，你可以使用下文所述的 `pg_create_advice_stash` 函式建立建議暫存區，並使用 `pg_set_stashed_advice` 函式在指定的暫存區中，為指定的查詢 ID 設定計畫建議。接著，你只需要設定 `pg_stash_advice.stash_name`，指向所選的建議暫存區名稱即可。在某些使用情境中，與其在全系統層級設定，你可能會發現使用 `ALTER DATABASE ... SET` 或 `ALTER ROLE ... SET` 設定僅套用於某個資料庫或某個角色的值更為合適。同樣地，有時在特定工作階段中使用 `SET` 設定暫存區名稱可能更好。

由於 `pg_stash_advice` 是以查詢識別碼為基礎運作，你需要找出每個想控制其計畫之查詢的查詢識別碼，也需要決定要為每個查詢儲存的建議字串。其中一種方式是使用 `EXPLAIN`：`VERBOSE` 選項會顯示查詢 ID，`PLAN_ADVICE` 選項會顯示計畫建議。查詢識別碼也可以透過 [pg_stat_statements](pgstatstatements.md "F.34. pg_stat_statements — track statistics of SQL planning and execution") 或[第 27.2.3 節](https://www.postgresql.org/docs/19/monitoring-stats.html#MONITORING-PG-STAT-ACTIVITY-VIEW "27.2.3. pg_stat_activity")等工具取得，但這些工具不會提供計畫建議字串。請注意，必須啟用 [compute_query_id](https://www.postgresql.org/docs/19/runtime-config-statistics.html#GUC-COMPUTE-QUERY-ID) 才會計算查詢識別碼；若設為 `auto`，載入 `pg_stash_advice` 時會自動啟用它。

暫存的建議只會在規劃查詢時套用。新增、取代或移除暫存區項目，或變更 `pg_stash_advice.stash_name`，都不會影響已快取的計畫。請參閱[第 F.30.7 節](https://www.postgresql.org/docs/19/pgplanadvice.html#PGPLANADVICE-LIMITATIONS "F.30.7. Limitations")。

一般而言，規劃器能隨著底層資料分布的變化而改變查詢計畫，這是一項功能，而非缺陷。此外，即使套用計畫建議並未改變查詢計畫，也可能帶來明顯的效能成本。因此，最好只在需要時、並在需要的範圍內使用此功能。計畫建議字串可以精簡到只提及計畫中需要控制的部分，並且只用於被認為有相當規劃器誤判風險的查詢。

請注意，`pg_stash_advice` 目前缺乏完善的安全模型。只有超級使用者，或獲超級使用者授予相關函式 `EXECUTE` 權限的使用者，才能建立建議暫存區或修改其內容；但任何使用者都可以為自己的工作階段設定 `pg_stash_advice.stash_name`，而這可能會揭露任何同名建議暫存區的內容。使用者應假設嵌入在暫存建議字串中的資訊，可能會被無特殊權限的使用者看到。

<a id="PGSTASHADVICE-FUNCTIONS"></a>

### F.33.1. 函式 [#](#f.33.1.-functions) <a href="#f.33.1.-functions" id="f.33.1.-functions"></a>

<dl class="variablelist"><dt><span class="term">
<code class="function">pg_create_advice_stash(stash_name text) returns void</code>
<a class="indexterm" id="id-1.11.7.43.10.2.1.1.2"></a>
</span></dt><dd><p>
      以指定的名稱建立一個新的空白建議暫存區。
     </p></dd><dt><span class="term">
<code class="function">pg_drop_advice_stash(stash_name text) returns void</code>
<a class="indexterm" id="id-1.11.7.43.10.2.2.1.2"></a>
</span></dt><dd><p>
      刪除指定的建議暫存區及其所有項目。
     </p></dd><dt><span class="term">
<code class="function">pg_set_stashed_advice(stash_name text, query_id bigint,
       advice_string text) returns void</code>
<a class="indexterm" id="id-1.11.7.43.10.2.3.1.2"></a>
</span></dt><dd><p>
      將建議字串儲存到指定的建議暫存區中，並與指定的查詢識別碼關聯。如果暫存區中已有該查詢識別碼的項目，則會被取代。如果 <em class="parameter"><code>advice_string</code></em> 為 <code class="literal">NULL</code>，則會移除該查詢識別碼的任何現有項目。
     </p></dd><dt><span class="term">
<code class="function">pg_get_advice_stashes() returns setof (stash_name text,
       num_entries bigint)</code>
<a class="indexterm" id="id-1.11.7.43.10.2.4.1.2"></a>
</span></dt><dd><p>
      為每個建議暫存區回傳一列，顯示暫存區名稱及其包含的項目數。
     </p></dd><dt><span class="term">
<code class="function">pg_get_advice_stash_contents(stash_name text) returns setof
       (stash_name text, query_id bigint, advice_string text)</code>
<a class="indexterm" id="id-1.11.7.43.10.2.5.1.2"></a>
</span></dt><dd><p>
      為指定建議暫存區中的每個項目回傳一列。如果 <em class="parameter"><code>stash_name</code></em> 為 <code class="literal">NULL</code>，則回傳所有暫存區的項目。
     </p></dd><dt><span class="term">
<code class="function">pg_start_stash_advice_worker() returns void</code>
<a class="indexterm" id="id-1.11.7.43.10.2.6.1.2"></a>
</span></dt><dd><p>
      啟動背景工作程序，讓建議暫存區的內容能自動保存到磁碟。如果在啟動時將此模組納入 <a class="xref" href="https://www.postgresql.org/docs/19/runtime-config-client.html#GUC-SHARED-PRELOAD-LIBRARIES">shared_preload_libraries</a> 並設定 <code class="literal">pg_stash_advice.persist = true</code>，背景工作程序會自動啟動。以手動方式啟動時，背景工作程序不會從磁碟載入任何內容，但仍會將資料保存到磁碟。之後你可以將伺服器設定為在下次重新啟動後自動啟動背景工作程序，以保留你現在新增的任何暫存建議。
     </p></dd></dl>

<a id="PGSTASHADVICE-CONFIG-PARAMS"></a>

### F.33.2. 設定參數 [#](#f.33.2.-configuration-parameters) <a href="#f.33.2.-configuration-parameters" id="f.33.2.-configuration-parameters"></a>

<dl class="variablelist"><dt><span class="term">
<code class="varname">pg_stash_advice.persist</code> (<code class="type">boolean</code>)
     <a class="indexterm" id="id-1.11.7.43.11.2.1.1.3"></a>
</span></dt><dd><p>
      控制是否要將建議暫存區及暫存區項目保存到磁碟。預設為開啟。只要有任何暫存區被保存，就會在資料目錄中建立名為 <code class="literal">pg_stash_advice.tsv</code> 的檔案。暫存區透過背景工作程序載入與儲存。此參數只能在伺服器啟動時設定。
     </p></dd><dt><span class="term">
<code class="varname">pg_stash_advice.persist_interval</code> (<code class="type">integer</code>)
     <a class="indexterm" id="id-1.11.7.43.11.2.2.1.3"></a>
</span></dt><dd><p>
      指定檢查需要寫入 <code class="literal">pg_stash_advice.tsv</code> 之變更的間隔，以秒為單位。若設為零，則只在伺服器關閉時寫入變更。預設值為 <code class="literal">30</code>。此參數只能在 <code class="filename">postgresql.conf</code> 檔案或伺服器命令列中設定。
     </p></dd><dt><span class="term">
<code class="varname">pg_stash_advice.stash_name</code> (<code class="type">string</code>)
     <a class="indexterm" id="id-1.11.7.43.11.2.3.1.3"></a>
</span></dt><dd><p>
      指定在查詢規劃期間要參考的建議暫存區名稱。預設值為空字串，表示停用此模組。
     </p></dd></dl>

<a id="PGSTASHADVICE-AUTHOR"></a>

### F.33.3. 作者 [#](#f.33.3.-author) <a href="#f.33.3.-author" id="f.33.3.-author"></a>

Robert Haas `<rhaas@postgresql.org>`

---

原文：[PostgreSQL 19.0 Documentation](https://www.postgresql.org/docs/19/pgstashadvice.html)（原文版本：19.0；核對日期：2026-12-02）
