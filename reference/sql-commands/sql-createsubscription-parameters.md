# CREATE SUBSCRIPTION 訂閱參數

[返回 CREATE SUBSCRIPTION](sql-createsubscription.md)

下列參數控制建立訂閱期間會發生的事：

<a id="SQL-CREATESUBSCRIPTION-PARAMS-WITH-CONNECT"></a>

## `connect` (`boolean`) [#](#sql-createsubscription-params-with-connect) <a href="#sql-createsubscription-params-with-connect" id="sql-createsubscription-params-with-connect"></a>

指定 `CREATE SUBSCRIPTION` 命令究竟是否應該連線到發佈者。預設為 `true`。將此參數設為 `false` 會強制將 `create_slot`、`enabled` 與 `copy_data` 的值設為 `false`。（你不能在將 `connect` 設為 `false` 的同時，將 `create_slot`、`enabled` 或 `copy_data` 設為 `true`。）

由於此選項為 `false` 時不會建立任何連線，因此不會訂閱任何資料表與序列。要開始複寫，你必須手動建立複寫插槽、視需要啟用失效切換、啟用訂閱，並重新整理訂閱。範例請參閱[第 29.2.3 節](../../server-administration/logical-replication/logical-replication-subscription.md#logical-replication-subscription-examples-deferred-slot)。

<a id="SQL-CREATESUBSCRIPTION-PARAMS-WITH-CREATE-SLOT"></a>

## `create_slot` (`boolean`) [#](#sql-createsubscription-params-with-create-slot) <a href="#sql-createsubscription-params-with-create-slot" id="sql-createsubscription-params-with-create-slot"></a>

指定此命令是否應該在發佈者上建立複寫插槽。預設為 `true`。

若設為 `false`，你就必須負責以其他方式建立發佈者上的插槽。範例請參閱[第 29.2.3 節](../../server-administration/logical-replication/logical-replication-subscription.md#logical-replication-subscription-examples-deferred-slot)。

<a id="SQL-CREATESUBSCRIPTION-PARAMS-WITH-ENABLED"></a>

## `enabled` (`boolean`) [#](#sql-createsubscription-params-with-enabled) <a href="#sql-createsubscription-params-with-enabled" id="sql-createsubscription-params-with-enabled"></a>

指定訂閱應該主動進行複寫，或者只應該完成設定而尚不啟動。預設為 `true`。

<a id="SQL-CREATESUBSCRIPTION-PARAMS-WITH-SLOT-NAME"></a>

## `slot_name` (`string`) [#](#sql-createsubscription-params-with-slot-name) <a href="#sql-createsubscription-params-with-slot-name" id="sql-createsubscription-params-with-slot-name"></a>

要使用的發佈者複寫插槽名稱。預設是使用訂閱的名稱作為插槽名稱。名稱不能是 `pg_conflict_detection`，因為它保留給衝突偵測使用。

將 `slot_name` 設為 `NONE` 表示不會有任何複寫插槽與此訂閱相關聯。這類訂閱也必須將 `enabled` 與 `create_slot` 都設為 `false`。當你之後將手動建立複寫插槽時，請使用此設定。範例請參閱[第 29.2.3 節](../../server-administration/logical-replication/logical-replication-subscription.md#logical-replication-subscription-examples-deferred-slot)。

當 `slot_name` 設為有效的名稱且 `create_slot` 設為 `false` 時，所指名插槽的 `failover` 屬性值，可能與訂閱中所指定的對應 `failover` 參數不同。務必確保插槽屬性 `failover` 與訂閱的對應參數相符，反之亦然。否則，發佈者上的插槽行為可能與這些訂閱選項所述的不同：例如，即使訂閱的 `failover` 選項已停用，發佈者上的插槽仍可能被同步到備用伺服器；或者即使訂閱的 `failover` 選項已啟用，發佈者上的插槽也可能被停用同步。

下列參數控制訂閱建立之後的複寫行為：

<a id="SQL-CREATESUBSCRIPTION-PARAMS-WITH-BINARY"></a>

## `binary` (`boolean`) [#](#sql-createsubscription-params-with-binary) <a href="#sql-createsubscription-params-with-binary" id="sql-createsubscription-params-with-binary"></a>

指定訂閱是否要請求發佈者以二進位格式（而非文字格式）傳送資料。預設為 `false`。任何初始資料表同步複製（請參閱 `copy_data`）也會使用相同的格式。二進位格式可能比文字格式快，但在不同機器架構與 PostgreSQL 版本之間的可攜性較差。二進位格式與資料型別高度相關；例如，它不允許從 `smallint` 欄位複製到 `integer` 欄位，即使這在文字格式下可以正常運作。即使啟用此選項，也只有具備二進位傳送與接收函式的資料型別才會以二進位傳輸。請注意，初始同步要求所有資料型別都具備二進位傳送與接收函式，否則同步將會失敗（關於傳送／接收函式的更多資訊，請參閱 [CREATE TYPE](sql-createtype.md)）。此參數對序列沒有作用。

進行跨版本複寫時，可能會出現發佈者對某個資料型別具有二進位傳送函式，但訂閱者缺少該型別之二進位接收函式的情況。在這種情況下，資料傳輸將會失敗，且無法使用 `binary` 選項。

若發佈者是 PostgreSQL 16 之前的版本，則即使 `binary = true`，任何初始資料表同步都會使用文字格式。

<a id="SQL-CREATESUBSCRIPTION-PARAMS-WITH-COPY-DATA"></a>

## `copy_data` (`boolean`) [#](#sql-createsubscription-params-with-copy-data) <a href="#sql-createsubscription-params-with-copy-data" id="sql-createsubscription-params-with-copy-data"></a>

指定在複寫開始時，是否要複製所訂閱之發佈中既有的資料。預設為 `true`。

若發佈包含 `WHERE` 子句，將會影響要複製哪些資料。詳情請參閱[注意事項](sql-createsubscription.md#zhu-yi-shi-xiang)。

關於 `copy_data = true` 可能如何與 `origin` 參數交互作用的細節，請參閱[注意事項](sql-createsubscription.md#zhu-yi-shi-xiang)。

關於如何處理在 `copy_data = true` 時，可能出現的發佈者與訂閱者之間序列定義差異的警告，建議做法請參閱[第 29.7.1 節](../../server-administration/logical-replication/logical-replication-sequences.md#id-29.7.1.-sequence-definition-mismatches)。

<a id="SQL-CREATESUBSCRIPTION-PARAMS-WITH-STREAMING"></a>

## `streaming` (`enum`) [#](#sql-createsubscription-params-with-streaming) <a href="#sql-createsubscription-params-with-streaming" id="sql-createsubscription-params-with-streaming"></a>

指定是否為此訂閱啟用進行中交易的串流。預設值為 `parallel`，表示傳入的變更會在有可用的平行套用工作程序時，直接透過其中一個平行套用工作程序套用。若沒有空閒的平行套用工作程序可以處理串流交易，變更會先寫入暫存檔，並在交易提交之後才套用。請注意，若平行套用工作程序中發生錯誤，遠端交易的結束 LSN 可能不會被回報到伺服器日誌中。此參數對序列沒有作用。

<a id="id-1.9.3.84.6.2.4.2.5.3.2.2"></a>

### 注意 [#](#sql-createsubscription-streaming-caution) <a href="#sql-createsubscription-streaming-caution" id="sql-createsubscription-streaming-caution"></a>

{% hint style="warning" %}
當發佈者與訂閱者的綱要不同時，存在發生死結的風險，不過這種情況很少見。套用工作程序具備自動重試這些交易的能力。
{% endhint %}

若設為 `on`，傳入的變更會先寫入暫存檔，並且只在交易於發佈者上提交且被訂閱者接收之後才套用。

若設為 `off`，所有交易都會先在發佈者上完整解碼，然後才整體傳送給訂閱者。

<a id="SQL-CREATESUBSCRIPTION-PARAMS-WITH-SYNCHRONOUS-COMMIT"></a>

## `synchronous_commit` (`enum`) [#](#sql-createsubscription-params-with-synchronous-commit) <a href="#sql-createsubscription-params-with-synchronous-commit" id="sql-createsubscription-params-with-synchronous-commit"></a>

此參數的值會覆寫此訂閱之套用工作程序中的 [synchronous_commit](../../server-administration/runtime-config/runtime-config-wal/synchronous-commit.md#guc-synchronous-commit) 設定。預設值為 `off`。此參數對序列沒有作用。

對邏輯複寫使用 `off` 是安全的：若訂閱者因為缺少同步而遺失交易，資料會由發佈者再次傳送。

進行同步邏輯複寫時，其他設定可能較為合適。邏輯複寫工作程序會向發佈者回報寫入與刷寫的位置，而使用同步複寫時，發佈者會等待實際的刷寫。這表示當訂閱用於同步複寫時，將訂閱者的 `synchronous_commit` 設為 `off` 可能會增加發佈者上 `COMMIT` 的延遲。在這種情境下，將 `synchronous_commit` 設為 `local` 或更高可能較有利。

<a id="SQL-CREATESUBSCRIPTION-PARAMS-WITH-TWO-PHASE"></a>

## `two_phase` (`boolean`) [#](#sql-createsubscription-params-with-two-phase) <a href="#sql-createsubscription-params-with-two-phase" id="sql-createsubscription-params-with-two-phase"></a>

指定是否為此訂閱啟用兩階段提交。預設為 `false`。此參數對序列沒有作用。

啟用兩階段提交時，預備交易會在 `PREPARE TRANSACTION` 時傳送給訂閱者，並且在訂閱者上也以兩階段交易的方式處理。否則，預備交易只會在提交時才傳送給訂閱者，然後由訂閱者立即處理。

兩階段提交的實作要求複寫已成功完成初始資料表同步階段。因此，即使某個訂閱已啟用 `two_phase`，內部的兩階段狀態仍會暫時維持在「pending」，直到初始化階段完成為止。要得知實際的兩階段狀態，請參閱 [`pg_subscription`](../../internals/catalogs/catalog-pg-subscription.md) 的 `subtwophasestate` 欄位。

<a id="SQL-CREATESUBSCRIPTION-PARAMS-WITH-DISABLE-ON-ERROR"></a>

## `disable_on_error` (`boolean`) [#](#sql-createsubscription-params-with-disable-on-error) <a href="#sql-createsubscription-params-with-disable-on-error" id="sql-createsubscription-params-with-disable-on-error"></a>

指定在從發佈者複寫資料期間，若訂閱工作程序偵測到任何錯誤，是否應該自動停用該訂閱。預設為 `false`。

<a id="SQL-CREATESUBSCRIPTION-PARAMS-WITH-PASSWORD-REQUIRED"></a>

## `password_required` (`boolean`) [#](#sql-createsubscription-params-with-password-required) <a href="#sql-createsubscription-params-with-password-required" id="sql-createsubscription-params-with-password-required"></a>

若設為 `true`，因此訂閱而建立的發佈者連線必須使用密碼身分驗證，而且密碼必須作為連線字串的一部分來指定。當訂閱由超級使用者擁有時，此設定會被忽略。預設為 `true`。只有超級使用者可以將此值設為 `false`。

<a id="SQL-CREATESUBSCRIPTION-PARAMS-WITH-RUN-AS-OWNER"></a>

## `run_as_owner` (`boolean`) [#](#sql-createsubscription-params-with-run-as-owner) <a href="#sql-createsubscription-params-with-run-as-owner" id="sql-createsubscription-params-with-run-as-owner"></a>

若為 true，所有複寫動作都會以訂閱擁有者的身分執行。若為 false，複寫工作程序會以各資料表或序列擁有者的身分，對該關聯執行動作。後一種設定通常安全得多；詳情請參閱[第 29.12 節](../../server-administration/logical-replication/logical-replication-security.md)。預設為 `false`。

<a id="SQL-CREATESUBSCRIPTION-PARAMS-WITH-ORIGIN"></a>

## `origin` (`string`) [#](#sql-createsubscription-params-with-origin) <a href="#sql-createsubscription-params-with-origin" id="sql-createsubscription-params-with-origin"></a>

指定訂閱是要請求發佈者只傳送沒有來源（origin）的變更，還是不論來源都傳送變更。將 `origin` 設為 `none` 表示訂閱將請求發佈者只傳送沒有來源的變更。將 `origin` 設為 `any` 表示發佈者不論變更的來源為何都會傳送。預設為 `any`。此參數對序列沒有作用。

關於 `copy_data = true` 可能如何與 `origin` 參數交互作用的細節，請參閱[注意事項](sql-createsubscription.md#zhu-yi-shi-xiang)。

<a id="SQL-CREATESUBSCRIPTION-PARAMS-WITH-FAILOVER"></a>

## `failover` (`boolean`) [#](#sql-createsubscription-params-with-failover) <a href="#sql-createsubscription-params-with-failover" id="sql-createsubscription-params-with-failover"></a>

指定與此訂閱相關聯的複寫插槽是否啟用同步到備用伺服器，以便在失效切換之後，能從新的主要伺服器繼續進行邏輯複寫。預設為 `false`。

<a id="SQL-CREATESUBSCRIPTION-PARAMS-WITH-RETAIN-DEAD-TUPLES"></a>

## `retain_dead_tuples` (`boolean`) [#](#sql-createsubscription-params-with-retain-dead-tuples) <a href="#sql-createsubscription-params-with-retain-dead-tuples" id="sql-createsubscription-params-with-retain-dead-tuples"></a>

指定是否在訂閱端保留衝突偵測所需的資訊（例如死亡元組、提交時間戳記與來源）。預設為 `false`。若設為 `true`，就會啟用 [`update_deleted`](../../server-administration/logical-replication/logical-replication-conflicts.md#conflict-update-deleted) 衝突的偵測，並在訂閱端建立一個名為「`pg_conflict_detection`」的實體複寫插槽，以防止用來偵測衝突的資訊被移除。此參數對序列沒有作用。

請注意，有助於衝突偵測的資訊只有在建立此插槽之後才會開始保留。你可以查詢 [pg_replication_slots](../../internals/views/view-pg-replication-slots.md) 來確認此插槽是否存在。即使同一個節點上有多個訂閱啟用此選項，也只會建立一個複寫插槽。此外，`wal_level` 必須設為 `replica` 或更高，才能使用此複寫插槽。

### 注意

{% hint style="warning" %}
請注意，訂閱停用時，衝突偵測所需的資訊無法被清除；因此這些資訊會持續累積，直到訂閱被啟用為止。為了避免過度累積，若訂閱將長時間處於非作用中狀態，建議停用 `retain_dead_tuples`。訂閱雖已啟用、但其套用工作程序未在執行時（例如工作程序反覆套用某項變更失敗），也是同樣的情況。目前保留的最舊資訊，可以在 [pg_replication_slots](../../internals/views/view-pg-replication-slots.md) 中「`pg_conflict_detection`」插槽的 `xmin` 看到。

此外，在邏輯複寫中為了衝突偵測而啟用 `retain_dead_tuples` 時，務必將複寫拓撲設計成能在資料保留需求與整體系統效能之間取得平衡。只要使用得當，此選項帶來的效能負擔很小。下列情境說明了啟用此選項時的有效用法。

a. 雙向寫入的大型資料表：對於在發佈端與訂閱端節點上都會並行寫入的大型資料表，發佈端可以在建立發佈時定義資料列過濾條件來切分資料。這讓多個訂閱可以平行複寫資料表中互不重疊的子集，以最佳化吞吐量。

b. 可寫入的訂閱端：若預期訂閱端節點會執行寫入操作，可以使用多個發佈與訂閱來建構複寫。將資料表分散到這些發佈中，可以把工作負載分攤給數個套用工作程序，以提升並行度並減少競爭。

c. 唯讀的訂閱端：在單一或多個發佈端節點執行並行寫入的設定中，唯讀的訂閱端節點若是進行索引掃描，複寫變更時可能不會感受到效能影響。不過，若訂閱端因複寫延遲或掃描效能（例如循序掃描）而受到影響，就需要採用前述兩種策略之一，來分散訂閱端的工作負載。
{% endhint %}

若發佈端是實體待命伺服器，就無法啟用此選項。

啟用此選項時，只保證保留發佈端本地所發生之變更的衝突偵測資訊。對於源自其他來源的變更，無法保證可靠的衝突偵測。

偵測 [`update_deleted`](../../server-administration/logical-replication/logical-replication-conflicts.md#conflict-update-deleted) 也需要在訂閱端啟用 [`track_commit_timestamp`](https://www.postgresql.org/docs/19/runtime-config-replication.html#GUC-TRACK-COMMIT-TIMESTAMP)；若在它未啟用時啟用 `retain_dead_tuples`，會發出警告。若之後停用 `track_commit_timestamp`，衝突偵測所需的資訊仍會繼續保留，但衝突會改為回報為 [`update_missing`](https://www.postgresql.org/docs/19/logical-replication-conflicts.html#CONFLICT-UPDATE-MISSING)，因此這些保留已不再發揮作用。

<a id="SQL-CREATESUBSCRIPTION-PARAMS-WITH-MAX-RETENTION-DURATION"></a>

## `max_retention_duration` (`integer`) [#](#sql-createsubscription-params-with-max-retention-duration) <a href="#sql-createsubscription-params-with-max-retention-duration" id="sql-createsubscription-params-with-max-retention-duration"></a>

當 `retain_dead_tuples` 啟用時，此訂閱的套用工作程序可以保留有助於衝突偵測之資訊的最長時間（以毫秒為單位）。預設值為 `0`，表示資訊會一直保留到偵測不再需要它為止。

若所有啟用 `retain_dead_tuples` 之訂閱的套用工作程序，都確認保留時間已超過各自訂閱所設定的 `max_retention_duration`，就不再保留有助於衝突偵測的資訊。當至少一個套用工作程序確認保留時間在指定的限制之內，或建立了 `retain_dead_tuples = true` 的新訂閱時，保留會自動恢復。也可以重新啟用 `retain_dead_tuples` 來手動恢復保留。

請注意，若其他將此參數設為大於 0 的訂閱尚未超過其設定值，或有訂閱將此選項設為 0，整體的保留就不會停止。

此選項只在 `retain_dead_tuples` 已啟用，且與該訂閱相關聯的套用工作程序處於作用中時才有效。

### 注意

{% hint style="warning" %}
請注意，訂閱停用或其套用工作程序未在執行時，不會評估保留時間。因此，在訂閱被啟用或其套用工作程序恢復之前，為衝突偵測所保留的資訊會持續累積，不受此設定影響。為了避免過度累積，若訂閱將長時間處於非作用中狀態，請考慮停用 `retain_dead_tuples`。
{% endhint %}

### 警告

請注意，將此選項設為非零值，可能導致衝突偵測所需的資訊被提早移除，進而可能造成不正確的衝突偵測。

<a id="SQL-CREATESUBSCRIPTION-PARAMS-WITH-WAL-RECEIVER-TIMEOUT"></a>

## `wal_receiver_timeout` (`text`) [#](#sql-createsubscription-params-with-wal-receiver-timeout) <a href="#sql-createsubscription-params-with-wal-receiver-timeout" id="sql-createsubscription-params-with-wal-receiver-timeout"></a>

此參數的值會覆寫此訂閱之套用工作程序中的 [wal_receiver_timeout](https://www.postgresql.org/docs/19/runtime-config-replication.html#GUC-WAL-RECEIVER-TIMEOUT) 設定。預設值為 `-1`，表示不覆寫全域設定，也就是改用來自伺服器組態、命令列、角色或資料庫設定的值。

[返回 CREATE SUBSCRIPTION](sql-createsubscription.md)

---

本頁內容由父頁分出，沿用其原文版本與核對日期。

原文：[PostgreSQL 19.0 Documentation](https://www.postgresql.org/docs/19/sql-createsubscription.html)（原文版本：19.0；核對日期：2026-12-05）
