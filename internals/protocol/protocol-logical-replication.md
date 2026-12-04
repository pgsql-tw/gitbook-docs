<a id="PROTOCOL-LOGICAL-REPLICATION"></a>

## 54.5. 邏輯串流複寫協定 [#](#protocol-logical-replication) <a href="#protocol-logical-replication" id="protocol-logical-replication"></a>

[54.5.1. 邏輯串流複寫參數](protocol-logical-replication.md#protocol-logical-replication-params)

[54.5.2. 邏輯複寫協定訊息](protocol-logical-replication.md#protocol-logical-messages)

[54.5.3. 邏輯複寫協定訊息流程](protocol-logical-replication.md#protocol-logical-messages-flow)

本節說明邏輯複寫協定，也就是由 `START_REPLICATION` `SLOT` *`slot_name`* `LOGICAL` 複寫命令啟動的訊息流程。

邏輯串流複寫協定建立在實體串流複寫協定的基本機制之上。

<a id="PROTOCOL-LOGICAL-REPLICATION-PARAMS"></a>

### 54.5.1. 邏輯串流複寫參數 [#](#protocol-logical-replication-params) <a href="#protocol-logical-replication-params" id="protocol-logical-replication-params"></a>

`START_REPLICATION` 命令可以將選項傳給與指定複寫插槽相關聯的邏輯解碼輸出外掛。標準（`pgoutput`）外掛所接受的選項，請參閱[第 47.6.1.1 節](https://www.postgresql.org/docs/19/logicaldecoding-output-plugin.html#LOGICALDECODING-PGOUTPUT-OPTIONS)。

<a id="PROTOCOL-LOGICAL-MESSAGES"></a>

### 54.5.2. 邏輯複寫協定訊息 [#](#protocol-logical-messages) <a href="#protocol-logical-messages" id="protocol-logical-messages"></a>

以下各小節將討論個別的協定訊息。個別訊息的說明請參閱[第 54.9 節](protocol-logicalrep-message-formats.md)。

所有最上層協定訊息都以一個訊息類型位元組開頭。雖然在程式碼中以字元表示，但它是沒有關聯編碼的有號位元組。

由於串流複寫協定會提供訊息長度，最上層協定訊息不需要在其標頭中嵌入長度。

<a id="PROTOCOL-LOGICAL-MESSAGES-FLOW"></a>

### 54.5.3. 邏輯複寫協定訊息流程 [#](#protocol-logical-messages-flow) <a href="#protocol-logical-messages-flow" id="protocol-logical-messages-flow"></a>

除了 `START_REPLICATION` 命令與重播進度訊息之外，所有資訊都只會從後端流向前端。

邏輯複寫協定會逐一傳送個別交易。這表示一對 Begin 與 Commit 訊息之間的所有訊息都屬於同一個交易。同樣地，一對 Begin Prepare 與 Prepare 訊息之間的所有訊息也屬於同一個交易。它也會在一對 Stream Start 與 Stream Stop 訊息之間傳送大型進行中交易的變更。此類交易的最後一個串流會包含 Stream Commit 或 Stream Abort 訊息。

每個傳送的交易都包含零個或多個 DML 訊息（Insert、Update、Delete）。在串聯設定的情況下，它也可能包含 Origin 訊息。Origin 訊息表示該交易源自不同的複寫節點。由於在邏輯複寫協定的範圍內，複寫節點幾乎可以是任何東西，唯一的識別資訊就是來源名稱。視需要（若有需要）處理此資訊是下游端的責任。Origin 訊息一律在交易中的任何 DML 訊息之前傳送。

每個 DML 訊息都包含一個關聯 OID，用以識別發佈者被操作的關聯。在針對某個關聯 OID 的第一個 DML 訊息之前，會先傳送 Relation 訊息，描述該關聯的結構。之後，若自上次為該關聯傳送 Relation 訊息以來，該關聯的定義已有變更，就會傳送新的 Relation 訊息。（此協定假設用戶端能夠為所需數量的關聯記住這些中繼資料。）

Relation 訊息以 OID 識別欄位型別。對於內建型別，會假設用戶端能夠在本機查詢該型別 OID，因此不需要額外資料。對於非內建的型別 OID，會在 Relation 訊息之前傳送 Type 訊息，以提供與該 OID 關聯的型別名稱。因此，需要明確識別關聯欄位型別的用戶端，應該快取 Type 訊息的內容，並先查閱該快取，確認該型別 OID 是否已定義於其中。若沒有，則在本機查詢該型別 OID。

---

原文：[PostgreSQL 19.0 Documentation](https://www.postgresql.org/docs/19/protocol-logical-replication.html)（原文版本：19.0；核對日期：2026-12-04）
