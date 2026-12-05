<a id="LOGICALDECODING-OUTPUT-PLUGIN"></a>
## 47.6. 邏輯解碼輸出外掛程式 [#](#logicaldecoding-output-plugin) <a href="#logicaldecoding-output-plugin" id="logicaldecoding-output-plugin"></a>

[47.6.1. `pgoutput` — 標準邏輯解碼輸出外掛程式](logicaldecoding-output-plugin.md#logicaldecoding-pgoutput)

PostgreSQL 提供兩個邏輯解碼輸出外掛程式：[`pgoutput`](logicaldecoding-output-plugin.md#logicaldecoding-pgoutput) 與 [`test_decoding`](../../appendixes/contrib/test-decoding.md)。您也可以自行開發輸出外掛程式（詳細資訊請參閱[第 47.7 節](logicaldecoding-output-plugin-writing.md)）。

<a id="LOGICALDECODING-PGOUTPUT"></a>

### 47.6.1. `pgoutput` — 標準邏輯解碼輸出外掛程式 [#](#logicaldecoding-pgoutput) <a href="#logicaldecoding-pgoutput" id="logicaldecoding-pgoutput"></a>

`pgoutput` 是 PostgreSQL 所提供的標準邏輯解碼輸出外掛程式，內建的[邏輯複寫](../../server-administration/logical-replication/README.md)就是使用它。

<a id="LOGICALDECODING-PGOUTPUT-OPTIONS"></a>

#### 47.6.1.1. 選項 [#](#logicaldecoding-pgoutput-options) <a href="#logicaldecoding-pgoutput-options" id="logicaldecoding-pgoutput-options"></a>

<a id="PGOUTPUT-OPTIONS-PROTO-VERSION"></a>

`proto_version` (`integer`)
:   指定協定版本。目前支援版本 `1`、`2`、`3` 與 `4`。必須提供有效的版本。版本 `2` 在伺服器版本 14 以上受支援，而要將 `streaming` 設為 `on` 以串流傳送大型進行中交易時，必須使用此版本。版本 `3` 在伺服器版本 15 以上受支援，而啟用 `two_phase` 以串流傳送兩階段提交時，必須使用此版本。版本 `4` 在伺服器版本 16 以上受支援，而要將 `streaming` 設為 `parallel`，以串流傳送要平行套用的大型進行中交易時，必須使用此版本。

<a id="PGOUTPUT-OPTIONS-PUBLICATION-NAMES"></a>

`publication_names` (`string`)
:   要訂閱的發佈名稱清單，以逗號分隔。個別發佈名稱會被視為標準物件名稱，並可視需要以相同方式加上引號。至少需要一個發佈名稱。

<a id="PGOUTPUT-OPTIONS-BINARY"></a>

`binary` (`boolean`)
:   啟用二進位傳輸模式。二進位模式比文字模式快，但穩健性略差。預設為 `off`。

<a id="PGOUTPUT-OPTIONS-MESSAGES"></a>

`messages` (`boolean`)
:   啟用傳送由 [`pg_logical_emit_message`](https://www.postgresql.org/docs/19/functions-admin.html#PG-LOGICAL-EMIT-MESSAGE) 寫入的訊息。預設為 `off`。

<a id="PGOUTPUT-OPTIONS-STREAMING"></a>

`streaming` (`enum`)
:   啟用串流傳送進行中交易。有效值為 `off`（預設）、`on` 與 `parallel`。設為 `off` 時，`pgoutput` 會先完整解碼一個交易，再將其整體傳送出去；此模式適用於任何協定版本。設為 `on` 時，`pgoutput` 會串流傳送大型進行中交易；這需要協定版本 2 以上。設為 `parallel` 時，`pgoutput` 會串流傳送大型進行中交易，並在部分訊息中額外傳送資訊以支援平行處理；這需要協定版本 4 以上。

<a id="PGOUTPUT-OPTIONS-TWO-PHASE"></a>

`two_phase` (`boolean`)
:   啟用傳送兩階段交易。要將其開啟，至少需要協定版本 3。預設為 `off`。

<a id="PGOUTPUT-OPTIONS-ORIGIN"></a>

`origin` (`enum`)
:   指定是否依變更的來源來傳送變更。可能的值為 `none`，表示只傳送沒有關聯來源的變更；或 `any`，表示不論來源為何都傳送變更。這可用來避免複寫節點之間產生迴圈（相同資料無限複寫）。預設為 `any`。

<a id="LOGICALDECODING-PGOUTPUT-NOTES"></a>

#### 47.6.1.2. 注意事項 [#](#logicaldecoding-pgoutput-notes) <a href="#logicaldecoding-pgoutput-notes" id="logicaldecoding-pgoutput-notes"></a>

`pgoutput` 產生的是二進位輸出，因此不能搭配預期文字資料的函式（[`pg_logical_slot_peek_changes`](https://www.postgresql.org/docs/19/functions-admin.html#PG-LOGICAL-SLOT-PEEK-CHANGES) 與 [`pg_logical_slot_get_changes`](https://www.postgresql.org/docs/19/functions-admin.html#PG-LOGICAL-SLOT-GET-CHANGES)）使用。請改用 [`pg_logical_slot_peek_binary_changes`](https://www.postgresql.org/docs/19/functions-admin.html#PG-LOGICAL-SLOT-PEEK-BINARY-CHANGES) 或 [`pg_logical_slot_get_binary_changes`](https://www.postgresql.org/docs/19/functions-admin.html#PG-LOGICAL-SLOT-GET-BINARY-CHANGES)。

---

原文：[PostgreSQL 19.0 Documentation](https://www.postgresql.org/docs/19/logicaldecoding-output-plugin.html)（原文版本：19.0；核對日期：2026-12-05）
