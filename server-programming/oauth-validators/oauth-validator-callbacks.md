<a id="OAUTH-VALIDATOR-CALLBACKS"></a>
## 50.3. OAuth 驗證器回呼函式 [#](#oauth-validator-callbacks) <a href="#oauth-validator-callbacks" id="oauth-validator-callbacks"></a>

[50.3.1. 啟動回呼](oauth-validator-callbacks.md#oauth-validator-callback-startup)

[50.3.2. 驗證回呼](oauth-validator-callbacks.md#oauth-validator-callback-validate)

[50.3.3. 關閉回呼](oauth-validator-callbacks.md#oauth-validator-callback-shutdown)

OAuth 驗證器模組透過定義一組回呼函式來實作其功能。伺服器會依需要呼叫這些回呼函式，以處理來自使用者的驗證請求。

<a id="OAUTH-VALIDATOR-CALLBACK-STARTUP"></a>

### 50.3.1. 啟動回呼 [#](#oauth-validator-callback-startup) <a href="#oauth-validator-callback-startup" id="oauth-validator-callback-startup"></a>

`startup_cb` 回呼函式會在載入模組後立即執行。此回呼函式可用來設定本地狀態、定義[自訂 HBA 選項](oauth-validator-hba.md)，並視需要執行額外的初始化。若驗證器模組有狀態需要保存，可使用 `state->private_data` 來儲存。

```

typedef void (*ValidatorStartupCB) (ValidatorModuleState *state);
```

<a id="OAUTH-VALIDATOR-CALLBACK-VALIDATE"></a>

### 50.3.2. 驗證回呼 [#](#oauth-validator-callback-validate) <a href="#oauth-validator-callback-validate" id="oauth-validator-callback-validate"></a>

`validate_cb` 回呼函式會在使用者嘗試以 OAuth 進行驗證時，於 OAuth 交換過程中執行。先前呼叫中設定的任何狀態，都可以在 `state->private_data` 中取得。

```

typedef bool (*ValidatorValidateCB) (const ValidatorModuleState *state,
                                     const char *token, const char *role,
                                     ValidatorModuleResult *result);
```

*`token`* 將包含待驗證的持有者權杖。PostgreSQL 已確保該權杖在語法上格式正確，但尚未執行其他驗證。*`role`* 將包含使用者請求登入所使用的角色。此回呼函式必須在 `result` 結構中設定輸出參數，其定義如下：

```

typedef struct ValidatorModuleResult
{
    bool        authorized;
    char       *authn_id;
    char       *error_detail;
} ValidatorModuleResult;
```

只有當模組將 `result->authorized` 設為 `true` 時，連線才會繼續進行。若要驗證使用者身分，應將（依權杖判斷出的）已驗證使用者名稱以 palloc 配置後，回傳於 `result->authn_id` 欄位中。或者，若權杖有效但無法判斷相關聯的使用者身分，`result->authn_id` 可設為 NULL。若驗證器回傳 `true` 並設定了 `result->authn_id`，則當 [log_connections](https://www.postgresql.org/docs/19/runtime-config-logging.html#GUC-LOG-CONNECTIONS) 包含 `authentication` 時，該身分就會出現在伺服器日誌中。這發生在授權之前，因此即使連線之後因授權而被拒絕，仍會記錄這次身分驗證。

驗證器可回傳 `false` 以表示發生內部錯誤，此時連線將會失敗。否則驗證器應回傳 `true`，表示它已處理該權杖並做出授權決策。

在上述任一種失敗情況（驗證錯誤或內部錯誤）下，模組都可以在 `result->error_detail` 中存放一段使用者可讀的失敗原因。這段內容會以該次身分驗證失敗的 `DETAIL` 項目寫入伺服器日誌（不會傳送給用戶端）。`error_detail` 所指向的記憶體可以是以 palloc 配置的，也可以是靜態存續期間的。驗證成功時會忽略 `error_detail`。

`validate_cb` 回傳後的行為，取決於實際的 HBA 設定。正常情況下，`result->authn_id` 使用者名稱必須與使用者登入所使用的角色完全相符（此行為可透過使用者對應調整）。但當依據啟用 `delegate_ident_mapping` 的 HBA 規則進行驗證時，PostgreSQL 完全不會對 `result->authn_id` 的值執行任何檢查；此時便須由驗證器自行確保該權杖具備足夠的權限，讓使用者能以所指定的 *`role`* 登入。

<a id="OAUTH-VALIDATOR-CALLBACK-SHUTDOWN"></a>

### 50.3.3. 關閉回呼 [#](#oauth-validator-callback-shutdown) <a href="#oauth-validator-callback-shutdown" id="oauth-validator-callback-shutdown"></a>

`shutdown_cb` 回呼函式會在伺服器後端完成該連線的權杖驗證後執行。若驗證器模組配置了任何狀態，此回呼函式應將其釋放，以避免資源洩漏。

```

typedef void (*ValidatorShutdownCB) (ValidatorModuleState *state);
```

---

原文：[PostgreSQL 19.0 Documentation](https://www.postgresql.org/docs/19/oauth-validator-callbacks.html)（原文版本：19.0；核對日期：2026-12-05）
