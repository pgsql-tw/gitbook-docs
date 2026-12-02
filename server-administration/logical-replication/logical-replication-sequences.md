<a id="LOGICAL-REPLICATION-SEQUENCES"></a>

# 29.7. 複寫序列 [#](#id-29.7.-replicating-sequences) <a href="#id-29.7.-replicating-sequences" id="id-29.7.-replicating-sequences"></a>

<dl class="toc"><dt><span class="sect2"><a href="#id-29.7.1.-sequence-definition-mismatches">29.7.1. 序列定義不一致</a></span></dt><dt><span class="sect2"><a href="#id-29.7.2.-refreshing-out-of-sync-sequences">29.7.2. 重新整理不同步的序列</a></span></dt><dt><span class="sect2"><a href="#id-29.7.3.-examples">29.7.3. 範例</a></span></dt></dl>

若要將序列從發佈者同步到訂閱者，首先使用 [`CREATE PUBLICATION ... FOR ALL SEQUENCES`](https://www.postgresql.org/docs/19/sql-createpublication.html#SQL-CREATEPUBLICATION-PARAMS-FOR-ALL-SEQUENCES) 發佈這些序列，接著在訂閱者上：

* 使用 [`CREATE SUBSCRIPTION`](../../reference/sql-commands/sql-createsubscription.md "CREATE SUBSCRIPTION") 並設定 [`copy_data = true`](https://www.postgresql.org/docs/19/sql-createsubscription.html#SQL-CREATESUBSCRIPTION-PARAMS-WITH-COPY-DATA)（預設值），從發佈者複製初始的序列值。
* 使用 [`ALTER SUBSCRIPTION ... REFRESH PUBLICATION`](https://www.postgresql.org/docs/19/sql-altersubscription.html#SQL-ALTERSUBSCRIPTION-PARAMS-REFRESH-PUBLICATION)，只同步新加入的序列。
* 使用 [`ALTER SUBSCRIPTION ... REFRESH SEQUENCES`](https://www.postgresql.org/docs/19/sql-altersubscription.html#SQL-ALTERSUBSCRIPTION-PARAMS-REFRESH-SEQUENCES)，重新同步該訂閱目前已知的所有序列。

執行上述任一個訂閱者指令後，會啟動一個*序列同步工作程序*，並在序列同步完成後結束。

能否啟動序列同步工作程序，受 [`max_sync_workers_per_subscription`](https://www.postgresql.org/docs/19/runtime-config-replication.html#GUC-MAX-SYNC-WORKERS-PER-SUBSCRIPTION) 設定的限制。

### 注意

序列同步要求發佈者執行 PostgreSQL 19 或更新的版本。

<a id="SEQUENCE-DEFINITION-MISMATCHES"></a>

### 29.7.1. 序列定義不一致 [#](#id-29.7.1.-sequence-definition-mismatches) <a href="#id-29.7.1.-sequence-definition-mismatches" id="id-29.7.1.-sequence-definition-mismatches"></a>

序列同步工作程序會驗證發佈者與訂閱者之間的序列定義是否一致。如果有不一致之處，工作程序會記錄一則指出這些不一致的錯誤，然後結束。套用工作程序會持續重新啟動序列同步工作程序，直到同步成功為止。另請參閱 [`wal_retrieve_retry_interval`](https://www.postgresql.org/docs/19/runtime-config-replication.html#GUC-WAL-RETRIEVE-RETRY-INTERVAL)。

要解決此問題，請使用 [`ALTER SEQUENCE`](../../reference/sql-commands/sql-altersequence.md "ALTER SEQUENCE") 將訂閱者的序列參數調整為與發佈者一致。

<a id="SEQUENCES-OUT-OF-SYNC"></a>

### 29.7.2. 重新整理不同步的序列 [#](#id-29.7.2.-refreshing-out-of-sync-sequences) <a href="#id-29.7.2.-refreshing-out-of-sync-sequences" id="id-29.7.2.-refreshing-out-of-sync-sequences"></a>

隨著發佈者推進序列，訂閱者的序列值會變得不同步。

要偵測這種情況，請比較訂閱者上的 [pg_subscription_rel](../../internals/catalogs/catalog-pg-subscription-rel.md "52.55. pg_subscription_rel").`srsublsn` 與發佈者上該序列透過 [`pg_get_sequence_data`](https://www.postgresql.org/docs/19/functions-sequence.html#FUNC-PG-GET-SEQUENCE-DATA) 函式取得的 `page_lsn`。接著視需要執行 [`ALTER SUBSCRIPTION ... REFRESH SEQUENCES`](https://www.postgresql.org/docs/19/sql-altersubscription.html#SQL-ALTERSUBSCRIPTION-PARAMS-REFRESH-SEQUENCES) 重新同步。

### 警告

每個序列在產生新的 WAL 記錄之前，會先在記憶體中快取一批值（通常為 32 個），因此只有在整批快取值都用完後，其 LSN 才會推進。因此，當序列的遞增仍落在同一個快取區塊內（通常為 32 個值）時，無法透過比較 LSN 偵測序列值的偏移。

<a id="LOGICAL-REPLICATION-SEQUENCES-EXAMPLES"></a>

### 29.7.3. 範例 [#](#id-29.7.3.-examples) <a href="#id-29.7.3.-examples" id="id-29.7.3.-examples"></a>

在發佈者上建立一些序列。

```

/* pub # */ CREATE SEQUENCE s1 START WITH 10 INCREMENT BY 1;
/* pub # */ CREATE SEQUENCE s2 START WITH 100 INCREMENT BY 10;
```

在訂閱者上建立相同的序列。

```

/* sub # */ CREATE SEQUENCE s1 START WITH 10 INCREMENT BY 1;
/* sub # */ CREATE SEQUENCE s2 START WITH 100 INCREMENT BY 10;
```

在發佈者上推進序列幾次。

```

/* pub # */ SELECT nextval('s1');
 nextval
---------
      10
(1 row)
/* pub # */ SELECT nextval('s1');
 nextval
---------
      11
(1 row)
/* pub # */ SELECT nextval('s2');
 nextval
---------
     100
(1 row)
/* pub # */ SELECT nextval('s2');
 nextval
---------
     110
(1 row)
```

檢查發佈者上的序列頁面 LSN。

```

/* pub # */ SELECT * FROM pg_get_sequence_data('s1');
 last_value | is_called |  page_lsn
------------+-----------+------------
         11 | t         | 0/0178F9E0
(1 row)
/* pub # */ SELECT * FROM pg_get_sequence_data('s2');
 last_value | is_called |  page_lsn
------------+-----------+------------
        110 | t         | 0/0178FAB0
(1 row)
```

為這些序列建立發佈。

```

/* pub # */ CREATE PUBLICATION pub1 FOR ALL SEQUENCES;
```

訂閱該發佈。

```

/* sub # */ CREATE SUBSCRIPTION sub1
/* sub - */ CONNECTION 'host=localhost dbname=test_pub application_name=sub1'
/* sub - */ PUBLICATION pub1;
```

確認初始的序列值已同步。

```

/* sub # */ SELECT last_value, is_called FROM s1;
 last_value | is_called
------------+-----------
         11 | t
(1 row)

/* sub # */ SELECT last_value, is_called FROM s2;
 last_value | is_called
------------+-----------
        110 | t
(1 row)
```

確認發佈者上的序列頁面 LSN 已記錄在訂閱者上。

```

/* sub # */ SELECT srrelid::regclass, srsublsn FROM pg_subscription_rel;
 srrelid |  srsublsn
---------+------------
 s1      | 0/0178F9E0
 s2      | 0/0178FAB0
(2 rows)
```

在發佈者上再推進序列 50 次。

```

/* pub # */  SELECT nextval('s1') FROM generate_series(1,50);
/* pub # */  SELECT nextval('s2') FROM generate_series(1,50);
```

檢查發佈者上的序列頁面 LSN。

```

/* pub # */ SELECT * FROM pg_get_sequence_data('s1');
 last_value | is_called |  page_lsn
------------+-----------+------------
         61 | t         | 0/017CED28
(1 row)

/* pub # */ SELECT * FROM pg_get_sequence_data('s2');
 last_value | is_called |  page_lsn
------------+-----------+------------
        610 | t         | 0/017CEDF8
(1 row)
```

發佈者上的序列頁面 LSN 與訂閱者上的序列頁面 LSN 之間的差異，表示序列已不同步。使用 [`ALTER SUBSCRIPTION ... REFRESH SEQUENCES`](https://www.postgresql.org/docs/19/sql-altersubscription.html#SQL-ALTERSUBSCRIPTION-PARAMS-REFRESH-SEQUENCES) 重新同步訂閱者已知的所有序列。

```

/* sub # */ ALTER SUBSCRIPTION sub1 REFRESH SEQUENCES;
```

再次檢查訂閱者上的序列。

```

/* sub # */ SELECT last_value, is_called FROM s1;
 last_value | is_called
------------+-----------
         61 | t
(1 row)

/* sub # */ SELECT last_value, is_called FROM s2;
 last_value | is_called
------------+-----------
        610 | t
(1 row)
```

---

原文：[PostgreSQL 19.0 Documentation](https://www.postgresql.org/docs/19/logical-replication-sequences.html)（原文版本：19.0；核對日期：2026-12-02）
