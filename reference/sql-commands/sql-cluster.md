<a id="SQL-CLUSTER"></a><a id="id-1.9.3.51.1"></a>

## CLUSTER

CLUSTER — 依據索引將資料表叢集化

<a id="id-1.9.3.51.4"></a>

## 語法

```

CLUSTER [ ( option [, ...] ) ] [ table_name [ USING index_name ] ]

where option can be one of:

    VERBOSE [ boolean ]
```

<a id="id-1.9.3.51.5"></a>

## 說明

`CLUSTER` 命令等同於帶有 `USING INDEX` 子句的 [REPACK](sql-repack.md)。詳細資訊請參閱該命令。

<a id="id-1.9.3.51.6"></a>

## 參數

*`table_name`*
:   資料表的名稱（可能以綱要限定）。

*`index_name`*
:   索引的名稱。

`VERBOSE`
:   在每個資料表叢集化時，以 `INFO` 層級輸出進度報告。

*`boolean`*
:   指定所選選項應開啟或關閉。你可以寫 `TRUE`、`ON` 或 `1` 來啟用該選項，寫 `FALSE`、`OFF` 或 `0` 來停用它。*`boolean`* 值也可以省略，此時會假定為 `TRUE`。

<a id="id-1.9.3.51.7"></a>

## 注意事項

要將資料表叢集化，必須擁有該資料表的 `MAINTAIN` 權限。

`CLUSTER` 執行期間，[search_path](../../server-administration/runtime-config/runtime-config-client.md#GUC-SEARCH-PATH) 會暫時變更為 `pg_catalog,
pg_temp`。

由於 `CLUSTER` 會記住哪些索引已被叢集化，你可以在第一次手動將想要叢集化的資料表叢集化，然後設定一個定期執行不帶任何參數之 `CLUSTER` 的維護腳本，讓所需的資料表定期重新叢集化。

每個執行 `CLUSTER` 的後端都會在 `pg_stat_progress_cluster` 檢視表中回報其進度。詳情請參閱[第 27.4.2 節](../../server-administration/monitoring/progress-reporting/cluster-progress-reporting.md#cluster-progress-reporting)。

將分割資料表叢集化時，會使用指定分割索引中對應的分割區，將其每個分割區叢集化。將分割資料表叢集化時，不可省略索引。對分割資料表執行的 `CLUSTER` 不能在交易區塊內執行。

<a id="id-1.9.3.51.8"></a>

## 範例

依據資料表 `employees` 的索引 `employees_ind` 將其叢集化：

```

CLUSTER employees USING employees_ind;
```

使用先前所用的相同索引將 `employees` 資料表叢集化：

```

CLUSTER employees;
```

將資料庫中所有先前已叢集化的資料表叢集化：

```

CLUSTER;
```

<a id="id-1.9.3.51.9"></a>

## 相容性

SQL 標準中沒有 `CLUSTER` 陳述式。

下列語法在 PostgreSQL 17 之前使用，目前仍受支援：

```

CLUSTER [ VERBOSE ] [ table_name [ USING index_name ] ]
```

下列語法在 PostgreSQL 8.3 之前使用，目前仍受支援：

```

CLUSTER index_name ON table_name
```

<a id="id-1.9.3.51.10"></a>

## 另請參閱

[REPACK](sql-repack.md), [clusterdb](../reference-client/app-clusterdb.md), [第 27.4.2 節](../../server-administration/monitoring/progress-reporting/cluster-progress-reporting.md#cluster-progress-reporting)

---

原文：[PostgreSQL 19.0 Documentation](https://www.postgresql.org/docs/19/sql-cluster.html)（原文版本：19.0；核對日期：2026-12-05）
