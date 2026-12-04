<a id="CATALOG-PG-SUBSCRIPTION-REL"></a>

## 52.55. `pg_subscription_rel` [#](#catalog-pg-subscription-rel) <a href="#catalog-pg-subscription-rel" id="catalog-pg-subscription-rel"></a>

<a id="id-1.10.4.57.2"></a>

目錄 `pg_subscription_rel` 儲存每個訂閱中每個被複寫之資料表與序列的狀態。這是多對多的對應。

此目錄包含執行下列命令之後，訂閱所知道的資料表與序列：[`CREATE SUBSCRIPTION`](../../reference/sql-commands/sql-createsubscription.md)、[`ALTER SUBSCRIPTION ... REFRESH PUBLICATION`](https://www.postgresql.org/docs/19/sql-altersubscription.html#SQL-ALTERSUBSCRIPTION-PARAMS-REFRESH-PUBLICATION) 或 [`ALTER SUBSCRIPTION ... REFRESH SEQUENCES`](https://www.postgresql.org/docs/19/sql-altersubscription.html#SQL-ALTERSUBSCRIPTION-PARAMS-REFRESH-SEQUENCES)。

<a id="id-1.10.4.57.5"></a>

### 表 52.55. `pg_subscription_rel` 欄位 [#](#catalog-pg-subscription-rel-columns) <a href="#catalog-pg-subscription-rel-columns" id="catalog-pg-subscription-rel-columns"></a>

<table border="1" class="table" summary="表 52.55. pg_subscription_rel 欄位"><colgroup><col/></colgroup><thead><tr><th class="catalog_table_entry"><p class="column_definition">
       欄位類型
      </p>
<p>
       說明
      </p></th></tr></thead><tbody><tr><td class="catalog_table_entry"><p class="column_definition">
<code class="structfield">srsubid</code> <code class="type">oid</code>
       （參照 <a class="link" href="catalog-pg-subscription.md"><code class="structname">pg_subscription</code></a>.<code class="structfield">oid</code>）
      </p>
<p>
       對訂閱的參照
      </p></td></tr><tr><td class="catalog_table_entry"><p class="column_definition">
<code class="structfield">srrelid</code> <code class="type">oid</code>
       （參照 <a class="link" href="catalog-pg-class.md"><code class="structname">pg_class</code></a>.<code class="structfield">oid</code>）
      </p>
<p>
       對資料表或序列的參照
      </p></td></tr><tr><td class="catalog_table_entry"><p class="column_definition">
<code class="structfield">srsubstate</code> <code class="type">char</code>
</p>
<p>
       資料表或序列的狀態代碼。
      </p>
<p>
       資料表的狀態代碼：
       <code class="literal">i</code> = 初始化，
       <code class="literal">d</code> = 正在複製資料，
       <code class="literal">f</code> = 資料表複製完成，
       <code class="literal">s</code> = 已同步，
       <code class="literal">r</code> = 就緒（正常複寫）
      </p>
<p>
       序列的狀態代碼：<code class="literal">i</code> = 初始化，<code class="literal">r</code> = 就緒
      </p></td></tr><tr><td class="catalog_table_entry"><p class="column_definition">
<code class="structfield">srsublsn</code> <code class="type">pg_lsn</code>
</p>
<p>
       對於資料表，只有在處於 <code class="literal">s</code> 或 <code class="literal">r</code> 狀態時，
       此欄位才是用於同步協調之狀態變更的遠端 LSN；否則為 null。對於序列，此欄位改為存放上次同步時發佈端序列的頁面 LSN；它不像資料表那樣用來追蹤複寫進度。關於如何用它偵測不同步的序列，請參閱<a class="xref" href="../../server-administration/logical-replication/logical-replication-sequences.md#id-29.7.2.-refreshing-out-of-sync-sequences">第 29.7.2 節</a>。
      </p></td></tr></tbody></table>

<br>

---

原文：[PostgreSQL 19.0 Documentation](https://www.postgresql.org/docs/19/catalog-pg-subscription-rel.html)（原文版本：19.0；核對日期：2026-12-04）
