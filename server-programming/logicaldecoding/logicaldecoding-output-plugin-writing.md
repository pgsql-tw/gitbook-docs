<a id="LOGICALDECODING-OUTPUT-PLUGIN-WRITING"></a>

# 47.7. 撰寫邏輯解碼輸出外掛程式 [#](#id-47.7.-writing-logical-decoding-output-plugins) <a href="#id-47.7.-writing-logical-decoding-output-plugins" id="id-47.7.-writing-logical-decoding-output-plugins"></a>

<dl class="toc"><dt><span class="sect2"><a href="#id-47.7.1.-initialization-function">47.7.1. 初始化函式</a></span></dt><dt><span class="sect2"><a href="#id-47.7.2.-capabilities">47.7.2. 能力</a></span></dt><dt><span class="sect2"><a href="#id-47.7.3.-output-modes">47.7.3. 輸出模式</a></span></dt><dt><span class="sect2"><a href="#id-47.7.4.-output-plugin-callbacks">47.7.4. 輸出外掛程式回呼</a></span></dt><dt><span class="sect2"><a href="#id-47.7.5.-functions-for-producing-output">47.7.5. 產生輸出用的函式</a></span></dt></dl>

在 PostgreSQL 原始碼樹的 [`contrib/test_decoding`](../../appendixes/contrib/test-decoding.md "F.47. test_decoding — SQL-based test/example module for WAL logical decoding") 子目錄中，可以找到輸出外掛程式的範例。

<a id="LOGICALDECODING-OUTPUT-INIT"></a>

### 47.7.1. 初始化函式 [#](#id-47.7.1.-initialization-function) <a href="#id-47.7.1.-initialization-function" id="id-47.7.1.-initialization-function"></a>

<a id="id-1.8.14.13.3.2"></a>

輸出外掛程式的載入方式，是動態載入一個以該輸出外掛程式名稱作為程式庫基底名稱的共享程式庫。系統會使用一般的程式庫搜尋路徑來尋找該程式庫。為了提供所需的輸出外掛程式回呼，並表明該程式庫確實是一個輸出外掛程式，它需要提供一個名為 `_PG_output_plugin_init` 的函式。這個函式會收到一個結構，需要以各個動作的回呼函式指標填入該結構。

```

typedef struct OutputPluginCallbacks
{
    LogicalDecodeStartupCB startup_cb;
    LogicalDecodeBeginCB begin_cb;
    LogicalDecodeChangeCB change_cb;
    LogicalDecodeTruncateCB truncate_cb;
    LogicalDecodeCommitCB commit_cb;
    LogicalDecodeMessageCB message_cb;
    LogicalDecodeFilterByOriginCB filter_by_origin_cb;
    LogicalDecodeShutdownCB shutdown_cb;
    LogicalDecodeFilterPrepareCB filter_prepare_cb;
    LogicalDecodeBeginPrepareCB begin_prepare_cb;
    LogicalDecodePrepareCB prepare_cb;
    LogicalDecodeCommitPreparedCB commit_prepared_cb;
    LogicalDecodeRollbackPreparedCB rollback_prepared_cb;
    LogicalDecodeStreamStartCB stream_start_cb;
    LogicalDecodeStreamStopCB stream_stop_cb;
    LogicalDecodeStreamAbortCB stream_abort_cb;
    LogicalDecodeStreamPrepareCB stream_prepare_cb;
    LogicalDecodeStreamCommitCB stream_commit_cb;
    LogicalDecodeStreamChangeCB stream_change_cb;
    LogicalDecodeStreamMessageCB stream_message_cb;
    LogicalDecodeStreamTruncateCB stream_truncate_cb;
} OutputPluginCallbacks;

typedef void (*LogicalOutputPluginInit) (struct OutputPluginCallbacks *cb);
```

`begin_cb`、`change_cb` 與 `commit_cb` 這三個回呼是必要的，而 `startup_cb`、`truncate_cb`、`message_cb`、`filter_by_origin_cb` 與 `shutdown_cb` 則是選用的。若未設定 `truncate_cb`，但需要解碼 `TRUNCATE`，則該動作會被忽略。

輸出外掛程式也可以定義函式，以支援大型進行中交易的串流傳輸。`stream_start_cb`、`stream_stop_cb`、`stream_abort_cb`、`stream_commit_cb` 與 `stream_change_cb` 是必要的，而 `stream_message_cb` 與 `stream_truncate_cb` 則是選用的。若該輸出外掛程式也支援兩階段提交，則還需要 `stream_prepare_cb`。

輸出外掛程式也可以定義函式以支援兩階段提交，讓動作能在 `PREPARE TRANSACTION` 時被解碼。`begin_prepare_cb`、`prepare_cb`、`commit_prepared_cb` 與 `rollback_prepared_cb` 這些回呼是必要的，而 `filter_prepare_cb` 則是選用的。若該輸出外掛程式也支援大型進行中交易的串流傳輸，則還需要 `stream_prepare_cb`。

<a id="LOGICALDECODING-CAPABILITIES"></a>

### 47.7.2. 能力 [#](#id-47.7.2.-capabilities) <a href="#id-47.7.2.-capabilities" id="id-47.7.2.-capabilities"></a>

為了解碼、格式化並輸出變更，輸出外掛程式可以使用後端大部分的一般基礎架構，包括呼叫輸出函式。只要存取的關係是由 `initdb` 在 `pg_catalog` 綱要中建立的，或是使用以下方式標記為使用者提供的目錄資料表，就允許對關係進行唯讀存取：

```

ALTER TABLE user_catalog_table SET (user_catalog_table = true);
CREATE TABLE another_catalog_table(data text) WITH (user_catalog_table = true);
```

請注意，輸出外掛程式對使用者目錄資料表或一般系統目錄資料表的存取，都必須僅透過 `systable_*` 掃描 API 進行。透過 `heap_*` 掃描 API 存取會導致錯誤。此外，任何會導致指派交易 ID 的動作都是被禁止的。這包括寫入資料表、執行 DDL 變更，以及呼叫 `pg_current_xact_id()` 等。

<a id="LOGICALDECODING-OUTPUT-MODE"></a>

### 47.7.3. 輸出模式 [#](#id-47.7.3.-output-modes) <a href="#id-47.7.3.-output-modes" id="id-47.7.3.-output-modes"></a>

輸出外掛程式回呼可以用幾乎任意的格式將資料傳遞給消費端。對於某些使用情境，例如透過 SQL 檢視變更，以能容納任意資料的資料型別（例如 `bytea`）傳回資料會比較麻煩。若輸出外掛程式只輸出以伺服器編碼表示的文字資料，它可以在[啟動回呼](#id-47.7.4.1.-startup-callback "47.7.4.1. Startup Callback")中將 `OutputPluginOptions.output_type` 設為 `OUTPUT_PLUGIN_TEXTUAL_OUTPUT` 而非 `OUTPUT_PLUGIN_BINARY_OUTPUT`，以宣告這一點。在這種情況下，所有資料都必須以伺服器編碼表示，以便 `text` 資料值能夠容納。這一點會在啟用斷言（assertion）的建置版本中檢查。

<a id="LOGICALDECODING-OUTPUT-PLUGIN-CALLBACKS"></a>

### 47.7.4. 輸出外掛程式回呼 [#](#id-47.7.4.-output-plugin-callbacks) <a href="#id-47.7.4.-output-plugin-callbacks" id="id-47.7.4.-output-plugin-callbacks"></a>

輸出外掛程式會透過它需要提供的各種回呼，得知正在發生的變更。

並行的交易會依提交順序解碼，且只有屬於特定交易的變更，才會在 `begin` 與 `commit` 回呼之間被解碼。被明確或隱含回復的交易永遠不會被解碼。成功的交易儲存點會依它們在該交易中執行的順序，併入包含它們的交易。使用 `PREPARE TRANSACTION` 為兩階段提交而準備的交易，若提供了解碼它所需的輸出外掛程式回呼，也會被解碼。目前正在解碼的已準備交易，有可能透過 `ROLLBACK PREPARED` 指令被並行中止。在這種情況下，該交易的邏輯解碼也會一併中止。一旦偵測到中止並呼叫了 `prepare_cb` 回呼，這類交易的所有變更都會被跳過。因此，即使發生並行中止，輸出外掛程式仍會獲得足夠的資訊，在解碼到 `ROLLBACK PREPARED` 時正確處理它。

### 注意

只有已安全刷寫至磁碟的交易才會被解碼。這可能導致在 `synchronous_commit` 設為 `off` 時，緊接在後的 `pg_logical_slot_get_changes()` 呼叫中，`COMMIT` 不會立即被解碼。

<a id="LOGICALDECODING-OUTPUT-PLUGIN-STARTUP"></a>

#### 47.7.4.1. 啟動回呼 [#](#id-47.7.4.1.-startup-callback) <a href="#id-47.7.4.1.-startup-callback" id="id-47.7.4.1.-startup-callback"></a>

選用的 `startup_cb` 回呼會在複寫插槽被建立或被要求串流傳輸變更時呼叫，與目前已準備好輸出的變更數量無關。

```

typedef void (*LogicalDecodeStartupCB) (struct LogicalDecodingContext *ctx,
                                        OutputPluginOptions *options,
                                        bool is_init);
```

當複寫插槽正在被建立時，`is_init` 參數為 true，否則為 false。*`options`* 指向一個選項結構，輸出外掛程式可以設定其中的選項：

```

typedef struct OutputPluginOptions
{
    OutputPluginOutputType output_type;
    bool        receive_rewrites;
} OutputPluginOptions;
```

`output_type` 必須設為 `OUTPUT_PLUGIN_TEXTUAL_OUTPUT` 或 `OUTPUT_PLUGIN_BINARY_OUTPUT` 其中之一。另請參閱[第 47.7.3 節](#id-47.7.3.-output-modes "47.7.3. Output Modes")。若 `receive_rewrites` 為 true，則系統也會針對某些 DDL 操作期間由堆積重寫所產生的變更呼叫輸出外掛程式。處理 DDL 複寫的外掛程式會關注這些變更，但它們需要特殊處理。

啟動回呼應驗證 `ctx->output_plugin_options` 中的選項。若輸出外掛程式需要保有狀態，可以使用 `ctx->output_plugin_private` 儲存。

<a id="LOGICALDECODING-OUTPUT-PLUGIN-SHUTDOWN"></a>

#### 47.7.4.2. 關閉回呼 [#](#id-47.7.4.2.-shutdown-callback) <a href="#id-47.7.4.2.-shutdown-callback" id="id-47.7.4.2.-shutdown-callback"></a>

選用的 `shutdown_cb` 回呼會在先前活躍的複寫插槽不再使用時呼叫，可用於釋放輸出外掛程式私有的資源。此插槽不一定會被刪除，只是串流傳輸被停止而已。

```

typedef void (*LogicalDecodeShutdownCB) (struct LogicalDecodingContext *ctx);
```

<a id="LOGICALDECODING-OUTPUT-PLUGIN-BEGIN"></a>

#### 47.7.4.3. 交易開始回呼 [#](#id-47.7.4.3.-transaction-begin-callback) <a href="#id-47.7.4.3.-transaction-begin-callback" id="id-47.7.4.3.-transaction-begin-callback"></a>

必要的 `begin_cb` 回呼會在一個已提交交易的開始被解碼時呼叫。已中止的交易及其內容永遠不會被解碼。

```

typedef void (*LogicalDecodeBeginCB) (struct LogicalDecodingContext *ctx,
                                      ReorderBufferTXN *txn);
```

*`txn`* 參數包含該交易的中繼資訊，例如它被提交時的時間戳記及其 XID。

<a id="LOGICALDECODING-OUTPUT-PLUGIN-COMMIT"></a>

#### 47.7.4.4. 交易結束回呼 [#](#id-47.7.4.4.-transaction-end-callback) <a href="#id-47.7.4.4.-transaction-end-callback" id="id-47.7.4.4.-transaction-end-callback"></a>

必要的 `commit_cb` 回呼會在交易提交被解碼時呼叫。若有任何資料列被修改，所有已修改資料列的 `change_cb` 回呼都會在此之前被呼叫。

```

typedef void (*LogicalDecodeCommitCB) (struct LogicalDecodingContext *ctx,
                                       ReorderBufferTXN *txn,
                                       XLogRecPtr commit_lsn);
```

<a id="LOGICALDECODING-OUTPUT-PLUGIN-CHANGE"></a>

#### 47.7.4.5. 變更回呼 [#](#id-47.7.4.5.-change-callback) <a href="#id-47.7.4.5.-change-callback" id="id-47.7.4.5.-change-callback"></a>

必要的 `change_cb` 回呼會針對交易內每一筆個別的資料列修改呼叫，無論它是 `INSERT`、`UPDATE` 還是 `DELETE`。即使原始指令一次修改了多筆資料列，該回呼仍會針對每一列個別呼叫。`change_cb` 回呼可以存取系統或使用者目錄資料表，以協助輸出該資料列修改的詳細內容。在解碼已準備（但尚未提交）的交易，或解碼未提交交易的過程中，這個變更回呼也有可能因為這個交易本身同時被回復而發生錯誤。在這種情況下，這個已中止交易的邏輯解碼會被正常停止。

```

typedef void (*LogicalDecodeChangeCB) (struct LogicalDecodingContext *ctx,
                                       ReorderBufferTXN *txn,
                                       Relation relation,
                                       ReorderBufferChange *change);
```

*`ctx`* 與 *`txn`* 參數的內容與 `begin_cb` 及 `commit_cb` 回呼相同，但另外還會傳入關係描述子 *`relation`*，指向該資料列所屬的關係，以及描述該資料列修改的結構 *`change`*。

### 注意

只有使用者定義、且既非無日誌（請參閱 [`UNLOGGED`](https://www.postgresql.org/docs/19/sql-createtable.html#SQL-CREATETABLE-UNLOGGED)）也非暫存（請參閱 [`TEMPORARY` 或 `TEMP`](https://www.postgresql.org/docs/19/sql-createtable.html#SQL-CREATETABLE-TEMPORARY)）的資料表，其變更才能透過邏輯解碼擷取。

<a id="LOGICALDECODING-OUTPUT-PLUGIN-TRUNCATE"></a>

#### 47.7.4.6. TRUNCATE 回呼 [#](#id-47.7.4.6.-truncate-callback) <a href="#id-47.7.4.6.-truncate-callback" id="id-47.7.4.6.-truncate-callback"></a>

選用的 `truncate_cb` 回呼會針對 `TRUNCATE` 指令呼叫。

```

typedef void (*LogicalDecodeTruncateCB) (struct LogicalDecodingContext *ctx,
                                         ReorderBufferTXN *txn,
                                         int nrelations,
                                         Relation relations[],
                                         ReorderBufferChange *change);
```

參數與 `change_cb` 回呼類似。不過，由於對以外鍵相連的資料表所執行的 `TRUNCATE` 動作必須一起執行，此回呼接收的是一個關係陣列，而不只是單一關係。詳情請參閱 [TRUNCATE](../../reference/sql-commands/sql-truncate.md "TRUNCATE") 陳述式的說明。

<a id="LOGICALDECODING-OUTPUT-PLUGIN-FILTER-ORIGIN"></a>

#### 47.7.4.7. 來源篩選回呼 [#](#id-47.7.4.7.-origin-filter-callback) <a href="#id-47.7.4.7.-origin-filter-callback" id="id-47.7.4.7.-origin-filter-callback"></a>

選用的 `filter_by_origin_cb` 回呼會被呼叫，以判斷從 *`origin_id`* 重播而來的資料是否為輸出外掛程式所關注。

```

typedef bool (*LogicalDecodeFilterByOriginCB) (struct LogicalDecodingContext *ctx,
                                               ReplOriginId origin_id);
```

*`ctx`* 參數的內容與其他回呼相同。除了來源之外，沒有其他資訊可用。若要表示源自所傳入節點的變更不相關，請回傳 true，使這些變更被篩除；否則回傳 false。對於已被篩除的交易與變更，不會呼叫其他回呼。

這在實作串接或多向複寫方案時很有用。依來源篩選可以避免在這類架構中來回複寫相同的變更。雖然交易與變更本身也帶有來源資訊，但透過此回呼篩選的效率明顯較高。

<a id="LOGICALDECODING-OUTPUT-PLUGIN-MESSAGE"></a>

#### 47.7.4.8. 通用訊息回呼 [#](#id-47.7.4.8.-generic-message-callback) <a href="#id-47.7.4.8.-generic-message-callback" id="id-47.7.4.8.-generic-message-callback"></a>

選用的 `message_cb` 回呼會在邏輯解碼訊息被解碼時呼叫。

```

typedef void (*LogicalDecodeMessageCB) (struct LogicalDecodingContext *ctx,
                                        ReorderBufferTXN *txn,
                                        XLogRecPtr message_lsn,
                                        bool transactional,
                                        const char *prefix,
                                        Size message_size,
                                        const char *message);
```

*`txn`* 參數包含該交易的中繼資訊，例如它被提交時的時間戳記及其 XID。不過請注意，當訊息不屬於交易、且記錄該訊息的交易尚未指派 XID 時，它可能為 NULL。*`lsn`* 包含該訊息的 WAL 位置。*`transactional`* 表示該訊息是否以交易方式送出。與變更回呼類似，在解碼已準備（但尚未提交）的交易，或解碼未提交交易的過程中，這個訊息回呼也有可能因為這個交易本身同時被回復而發生錯誤。在這種情況下，這個已中止交易的邏輯解碼會被正常停止。*`prefix`* 是以 NUL 字元結尾的任意前綴，可用於識別目前外掛程式所關注的訊息。最後，*`message`* 參數存放實際的訊息，其大小為 *`message_size`*。

應特別留意，確保輸出外掛程式所關注的前綴是唯一的。使用擴充功能或輸出外掛程式本身的名稱通常是不錯的選擇。

<a id="LOGICALDECODING-OUTPUT-PLUGIN-FILTER-PREPARE"></a>

#### 47.7.4.9. 準備篩選回呼 [#](#id-47.7.4.9.-prepare-filter-callback) <a href="#id-47.7.4.9.-prepare-filter-callback" id="id-47.7.4.9.-prepare-filter-callback"></a>

選用的 `filter_prepare_cb` 回呼會被呼叫，以判斷屬於目前兩階段提交交易的資料，應在此準備階段納入解碼，還是稍後在 `COMMIT PREPARED` 時當作一般的單階段交易解碼。若要表示應略過解碼，請回傳 `true`；否則回傳 `false`。未定義此回呼時，視為 `false`（亦即不篩選，所有使用兩階段提交的交易也都會分兩階段解碼）。

```

typedef bool (*LogicalDecodeFilterPrepareCB) (struct LogicalDecodingContext *ctx,
                                              TransactionId xid,
                                              const char *gid);
```

*`ctx`* 參數的內容與其他回呼相同。參數 *`xid`* 與 *`gid`* 提供兩種識別交易的方式。之後的 `COMMIT PREPARED` 或 `ROLLBACK PREPARED` 會同時帶有這兩個識別碼，讓輸出外掛程式自行選擇要使用哪一個。

對於每個要解碼的交易，此回呼可能被呼叫多次，且對於同一組 *`xid`* 與 *`gid`*，每次呼叫都必須提供相同的固定答案。

<a id="LOGICALDECODING-OUTPUT-PLUGIN-BEGIN-PREPARE"></a>

#### 47.7.4.10. 交易開始準備回呼 [#](#id-47.7.4.10.-transaction-begin-prepare-callback) <a href="#id-47.7.4.10.-transaction-begin-prepare-callback" id="id-47.7.4.10.-transaction-begin-prepare-callback"></a>

必要的 `begin_prepare_cb` 回呼會在已準備交易的開始被解碼時呼叫。屬於 *`txn`* 參數一部分的 *`gid`* 欄位，可在此回呼中用來檢查外掛程式是否已經收到這個 `PREPARE`；若已收到，它可以回報錯誤，或略過該交易剩餘的變更。

```

typedef void (*LogicalDecodeBeginPrepareCB) (struct LogicalDecodingContext *ctx,
                                             ReorderBufferTXN *txn);
```

<a id="LOGICALDECODING-OUTPUT-PLUGIN-PREPARE"></a>

#### 47.7.4.11. 交易準備回呼 [#](#id-47.7.4.11.-transaction-prepare-callback) <a href="#id-47.7.4.11.-transaction-prepare-callback" id="id-47.7.4.11.-transaction-prepare-callback"></a>

必要的 `prepare_cb` 回呼會在為兩階段提交而準備的交易被解碼時呼叫。若有任何資料列被修改，所有已修改資料列的 `change_cb` 回呼都會在此之前被呼叫。屬於 *`txn`* 參數一部分的 *`gid`* 欄位可在此回呼中使用。

```

typedef void (*LogicalDecodePrepareCB) (struct LogicalDecodingContext *ctx,
                                        ReorderBufferTXN *txn,
                                        XLogRecPtr prepare_lsn);
```

<a id="LOGICALDECODING-OUTPUT-PLUGIN-COMMIT-PREPARED"></a>

#### 47.7.4.12. 已準備交易的提交回呼 [#](#id-47.7.4.12.-transaction-commit-prepared-callback) <a href="#id-47.7.4.12.-transaction-commit-prepared-callback" id="id-47.7.4.12.-transaction-commit-prepared-callback"></a>

必要的 `commit_prepared_cb` 回呼會在交易的 `COMMIT PREPARED` 被解碼時呼叫。屬於 *`txn`* 參數一部分的 *`gid`* 欄位可在此回呼中使用。

```

typedef void (*LogicalDecodeCommitPreparedCB) (struct LogicalDecodingContext *ctx,
                                               ReorderBufferTXN *txn,
                                               XLogRecPtr commit_lsn);
```

<a id="LOGICALDECODING-OUTPUT-PLUGIN-ROLLBACK-PREPARED"></a>

#### 47.7.4.13. 已準備交易的回復回呼 [#](#id-47.7.4.13.-transaction-rollback-prepared-callback) <a href="#id-47.7.4.13.-transaction-rollback-prepared-callback" id="id-47.7.4.13.-transaction-rollback-prepared-callback"></a>

必要的 `rollback_prepared_cb` 回呼會在交易的 `ROLLBACK PREPARED` 被解碼時呼叫。屬於 *`txn`* 參數一部分的 *`gid`* 欄位可在此回呼中使用。參數 *`prepare_end_lsn`* 與 *`prepare_time`* 可用來檢查外掛程式是否已收到這個 `PREPARE TRANSACTION`；若已收到，便可套用回復，否則可以略過回復操作。只有 *`gid`* 並不足夠，因為下游節點可能有一個具有相同識別碼的已準備交易。

```

typedef void (*LogicalDecodeRollbackPreparedCB) (struct LogicalDecodingContext *ctx,
                                                 ReorderBufferTXN *txn,
                                                 XLogRecPtr prepare_end_lsn,
                                                 TimestampTz prepare_time);
```

<a id="LOGICALDECODING-OUTPUT-PLUGIN-STREAM-START"></a>

#### 47.7.4.14. 串流開始回呼 [#](#id-47.7.4.14.-stream-start-callback) <a href="#id-47.7.4.14.-stream-start-callback" id="id-47.7.4.14.-stream-start-callback"></a>

必要的 `stream_start_cb` 回呼會在開啟一個來自進行中交易的串流變更區塊時呼叫。

```

typedef void (*LogicalDecodeStreamStartCB) (struct LogicalDecodingContext *ctx,
                                            ReorderBufferTXN *txn);
```

<a id="LOGICALDECODING-OUTPUT-PLUGIN-STREAM-STOP"></a>

#### 47.7.4.15. 串流停止回呼 [#](#id-47.7.4.15.-stream-stop-callback) <a href="#id-47.7.4.15.-stream-stop-callback" id="id-47.7.4.15.-stream-stop-callback"></a>

必要的 `stream_stop_cb` 回呼會在關閉一個來自進行中交易的串流變更區塊時呼叫。

```

typedef void (*LogicalDecodeStreamStopCB) (struct LogicalDecodingContext *ctx,
                                           ReorderBufferTXN *txn);
```

<a id="LOGICALDECODING-OUTPUT-PLUGIN-STREAM-ABORT"></a>

#### 47.7.4.16. 串流中止回呼 [#](#id-47.7.4.16.-stream-abort-callback) <a href="#id-47.7.4.16.-stream-abort-callback" id="id-47.7.4.16.-stream-abort-callback"></a>

必要的 `stream_abort_cb` 回呼會被呼叫，以中止先前已串流傳輸的交易。

```

typedef void (*LogicalDecodeStreamAbortCB) (struct LogicalDecodingContext *ctx,
                                            ReorderBufferTXN *txn,
                                            XLogRecPtr abort_lsn);
```

<a id="LOGICALDECODING-OUTPUT-PLUGIN-STREAM-PREPARE"></a>

#### 47.7.4.17. 串流準備回呼 [#](#id-47.7.4.17.-stream-prepare-callback) <a href="#id-47.7.4.17.-stream-prepare-callback" id="id-47.7.4.17.-stream-prepare-callback"></a>

`stream_prepare_cb` 回呼會被呼叫，以在兩階段提交中準備先前已串流傳輸的交易。當輸出外掛程式同時支援大型進行中交易的串流傳輸與兩階段提交時，此回呼是必要的。

```

typedef void (*LogicalDecodeStreamPrepareCB) (struct LogicalDecodingContext *ctx,
                                              ReorderBufferTXN *txn,
                                              XLogRecPtr prepare_lsn);
```

<a id="LOGICALDECODING-OUTPUT-PLUGIN-STREAM-COMMIT"></a>

#### 47.7.4.18. 串流提交回呼 [#](#id-47.7.4.18.-stream-commit-callback) <a href="#id-47.7.4.18.-stream-commit-callback" id="id-47.7.4.18.-stream-commit-callback"></a>

必要的 `stream_commit_cb` 回呼會被呼叫，以提交先前已串流傳輸的交易。

```

typedef void (*LogicalDecodeStreamCommitCB) (struct LogicalDecodingContext *ctx,
                                             ReorderBufferTXN *txn,
                                             XLogRecPtr commit_lsn);
```

<a id="LOGICALDECODING-OUTPUT-PLUGIN-STREAM-CHANGE"></a>

#### 47.7.4.19. 串流變更回呼 [#](#id-47.7.4.19.-stream-change-callback) <a href="#id-47.7.4.19.-stream-change-callback" id="id-47.7.4.19.-stream-change-callback"></a>

必要的 `stream_change_cb` 回呼會在傳送串流變更區塊（以 `stream_start_cb` 與 `stream_stop_cb` 呼叫劃分界限）中的某個變更時呼叫。實際的變更不會顯示，因為該交易可能在之後的某個時間點中止，而我們不會解碼已中止交易的變更。

```

typedef void (*LogicalDecodeStreamChangeCB) (struct LogicalDecodingContext *ctx,
                                             ReorderBufferTXN *txn,
                                             Relation relation,
                                             ReorderBufferChange *change);
```

<a id="LOGICALDECODING-OUTPUT-PLUGIN-STREAM-MESSAGE"></a>

#### 47.7.4.20. 串流訊息回呼 [#](#id-47.7.4.20.-stream-message-callback) <a href="#id-47.7.4.20.-stream-message-callback" id="id-47.7.4.20.-stream-message-callback"></a>

選用的 `stream_message_cb` 回呼會在傳送串流變更區塊（以 `stream_start_cb` 與 `stream_stop_cb` 呼叫劃分界限）中的通用訊息時呼叫。交易性訊息的內容不會顯示，因為該交易可能在之後的某個時間點中止，而我們不會解碼已中止交易的變更。

```

typedef void (*LogicalDecodeStreamMessageCB) (struct LogicalDecodingContext *ctx,
                                              ReorderBufferTXN *txn,
                                              XLogRecPtr message_lsn,
                                              bool transactional,
                                              const char *prefix,
                                              Size message_size,
                                              const char *message);
```

<a id="LOGICALDECODING-OUTPUT-PLUGIN-STREAM-TRUNCATE"></a>

#### 47.7.4.21. 串流 TRUNCATE 回呼 [#](#id-47.7.4.21.-stream-truncate-callback) <a href="#id-47.7.4.21.-stream-truncate-callback" id="id-47.7.4.21.-stream-truncate-callback"></a>

選用的 `stream_truncate_cb` 回呼會針對串流變更區塊（以 `stream_start_cb` 與 `stream_stop_cb` 呼叫劃分界限）中的 `TRUNCATE` 指令呼叫。

```

typedef void (*LogicalDecodeStreamTruncateCB) (struct LogicalDecodingContext *ctx,
                                               ReorderBufferTXN *txn,
                                               int nrelations,
                                               Relation relations[],
                                               ReorderBufferChange *change);
```

參數與 `stream_change_cb` 回呼類似。不過，由於對以外鍵相連的資料表所執行的 `TRUNCATE` 動作必須一起執行，此回呼接收的是一個關係陣列，而不只是單一關係。詳情請參閱 [TRUNCATE](../../reference/sql-commands/sql-truncate.md "TRUNCATE") 陳述式的說明。

<a id="LOGICALDECODING-OUTPUT-PLUGIN-OUTPUT"></a>

### 47.7.5. 產生輸出用的函式 [#](#id-47.7.5.-functions-for-producing-output) <a href="#id-47.7.5.-functions-for-producing-output" id="id-47.7.5.-functions-for-producing-output"></a>

為了實際產生輸出，輸出外掛程式在 `begin_cb`、`commit_cb` 或 `change_cb` 回呼中，可以將資料寫入 `ctx->out` 中的 `StringInfo` 輸出緩衝區。寫入輸出緩衝區之前必須呼叫 `OutputPluginPrepareWrite(ctx, last_write)`，完成寫入緩衝區之後則必須呼叫 `OutputPluginWrite(ctx, last_write)` 以執行寫入。*`last_write`* 表示某次寫入是否為該回呼的最後一次寫入。

下列範例示範如何將資料輸出給輸出外掛程式的消費端：

```

OutputPluginPrepareWrite(ctx, true);
appendStringInfo(ctx->out, "BEGIN %u", txn->xid);
OutputPluginWrite(ctx, true);
```

---

原文：[PostgreSQL 19.0 Documentation](https://www.postgresql.org/docs/19/logicaldecoding-output-plugin-writing.html)（原文版本：19.0；核對日期：2026-12-02）
