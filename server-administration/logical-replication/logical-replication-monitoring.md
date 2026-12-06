<a id="LOGICAL-REPLICATION-MONITORING"></a>

## 29.11. 監控 [#](#logical-replication-monitoring) <a href="#logical-replication-monitoring" id="logical-replication-monitoring"></a>

由於串流邏輯複寫的架構與[串流實體複寫](../high-availability/warm-standby.md#streaming-replication)相近，發佈節點的監控方式也類似於實體複寫主要伺服器的監控（請參閱[第 26.2.5.2 節](../high-availability/warm-standby.md#STREAMING-REPLICATION-MONITORING)）。

訂閱的監控資訊可在 [`pg_stat_subscription`](../monitoring/monitoring-stats/monitoring-pg-stat-subscription.md#monitoring-pg-stat-subscription)中查看。此檢視表會為每個訂閱工作者包含一個資料列。訂閱可依其狀態有零個或多個作用中的訂閱工作者。

一般而言，已啟用的訂閱會有一個套用程序執行。已停用或當機的訂閱在此檢視表中沒有資料列。若任何資料表正在進行初始資料同步，則會有額外工作者處理同步中的資料表。此外，若[`streaming`](../../reference/sql-commands/sql-createsubscription-parameters.md#sql-createsubscription-params-with-streaming)交易以平行方式套用，可能還會有額外的平行套用工作者。

---

原文：[PostgreSQL 19.0 Documentation](https://www.postgresql.org/docs/19/logical-replication-monitoring.html)（原文版本：19.0；核對日期：2026-12-06）
