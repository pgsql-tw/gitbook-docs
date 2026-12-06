<a id="OAUTH-VALIDATOR-HBA"></a>

## 50.4. 自訂 HBA 選項 [#](#id-50.4.-custom-hba-options) <a href="#id-50.4.-custom-hba-options" id="id-50.4.-custom-hba-options"></a>

<dl class="toc"><dt><span class="sect2"><a href="#id-50.4.1.-options-api">50.4.1. 選項 API</a></span></dt><dt><span class="sect2"><a href="#id-50.4.2.-limitations">50.4.2. 限制</a></span></dt><dt><span class="sect2"><a href="#id-50.4.3.-example-usage">50.4.3. 使用範例</a></span></dt></dl>

如同其他預先載入的程式庫，驗證器模組可以定義[自訂 GUC 參數](../../server-administration/runtime-config/runtime-config-custom.md "19.16. Customized Options")，讓使用者在 `postgresql.conf` 中設定。然而，有時會希望以更細的粒度設定行為（例如針對特定發行者或一組使用者），而不是全域設定。

從 PostgreSQL 19 開始，驗證器的實作可以定義在 `pg_hba.conf` 中使用的自訂選項。這些選項接著會以 `validator.option` 的形式[提供給](../../server-administration/client-authentication/auth-oauth.md#auth-oauth-validator-option)使用者。註冊及取得自訂選項的 API 說明如下。

<a id="OAUTH-VALIDATOR-HBA-API"></a>

### 50.4.1. 選項 API [#](#id-50.4.1.-options-api) <a href="#id-50.4.1.-options-api" id="id-50.4.1.-options-api"></a>

模組在 `startup_cb` 回呼期間，使用 `RegisterOAuthHBAOptions()` 註冊自訂 HBA 選項名稱：

```

/*
 * Register a list of custom option names for use in pg_hba.conf. For each name
 * "foo" registered here, that option will be provided as "validator.foo" in
 * the HBA.
 *
 * Valid option names consist of alphanumeric ASCII, underscore (_), and hyphen
 * (-). Invalid option names will be ignored with a WARNING logged at
 * connection time.
 *
 * This function may only be called during the startup_cb callback. Multiple
 * calls are permitted, which will append to the existing list of registered
 * options; options cannot be unregistered.
 *
 * Parameters:
 *
 * - state: the state pointer passed to the startup_cb callback
 * - num:   the number of options in the opts array
 * - opts:  an array of null-terminated option names to register
 *
 * The list of option names is copied internally, and the opts array is not
 * required to remain valid after the call.
 */
void RegisterOAuthHBAOptions(ValidatorModuleState *state, int num,
                             const char *opts[]);
```

每個選項的值若有設定，之後可以使用 `GetOAuthHBAOption()` 取得：

```

/*
 * Retrieve the string value of an HBA option which was registered via
 * RegisterOAuthHBAOptions(). Usable only during validate_cb or shutdown_cb.
 *
 * If the user has set the corresponding option in pg_hba.conf, this function
 * returns that value as a null-terminated string, which must not be modified
 * or freed. NULL is returned instead if the user has not set this option, if
 * the option name was not registered, or if this function is incorrectly called
 * during the startup_cb.
 *
 * Parameters:
 *
 * - state:   the state pointer passed to the validate_cb/shutdown_cb callback
 * - optname: the name of the option to retrieve
 */
const char *GetOAuthHBAOption(const ValidatorModuleState *state,
                              const char *optname);
```

使用範例請參閱[第 50.4.3 節](#id-50.4.3.-example-usage "50.4.3. Example Usage")。

<a id="OAUTH-VALIDATOR-HBA-LIMITATIONS"></a>

### 50.4.2. 限制 [#](#id-50.4.2.-limitations) <a href="#id-50.4.2.-limitations" id="id-50.4.2.-limitations"></a>

* 選項名稱僅限 ASCII 英數字元、底線（`_`）及連字號（`-`）。
* 選項值一律是自由格式的字串（自訂 GUC 則不同，支援數值、布林值及列舉）。
* 伺服器在重新載入設定時，無法檢查選項名稱與選項值。`pg_hba.conf` 中任何未註冊的選項，會改為導致連線失敗。各模組有責任視需要說明並驗證選項值的語法。<a id="id-1.8.17.9.5.2.1.3.1.2"></a>[\[18\]](#oauth-validator-hba-footnote-18)

<a id="OAUTH-VALIDATOR-HBA-EXAMPLE-USAGE"></a>

### 50.4.3. 使用範例 [#](#id-50.4.3.-example-usage) <a href="#id-50.4.3.-example-usage" id="id-50.4.3.-example-usage"></a>

對於一個假想的模組，可以如下註冊 `foo` 與 `bar` 兩個選項：

```

static void
validator_startup(ValidatorModuleState *state)
{
    static const char *opts[] = {
        "foo",      /* description of access privileges */
        "bar",      /* magic URL for additional administrator powers */
    };

    RegisterOAuthHBAOptions(state, lengthof(opts), opts);

    /* ...other setup... */
}
```

接著，`pg_hba.conf` 中的下列範例項目便可以使用這些選項：

```

# TYPE   DATABASE   USER   ADDRESS    METHOD
hostssl  postgres   admin  0.0.0.0/0  oauth issuer=https://admin.example.com \
                                            scope="pg-admin openid email" \
                                            map=oauth-email \
                                            validator.foo="admin access" \
                                            validator.bar=https://magic.example.com

hostssl  postgres   all    0.0.0.0/0  oauth issuer=https://www.example.com \
                                            scope="pg-user openid email" \
                                            map=oauth-email \
                                            validator.foo="user access"
```

模組可以在驗證期間從 HBA 取得選項設定：

```

static bool
validate_token(const ValidatorModuleState *state,
               const char *token, const char *role,
               ValidatorModuleResult *res)
{
    const char *foo = GetOAuthHBAOption(state, "foo"); /* "admin access" or "user access" */
    const char *bar = GetOAuthHBAOption(state, "bar"); /* "https://magic.example.com" or NULL */

    if (bar && !is_valid_url(bar))
    {
        res->error_detail = psprintf("validator.bar (\"%s\") is not a valid URL.", bar);
        return false;
    }

    /* proceed to validate token */
}
```

使用多個驗證器時，各自註冊的選項清單彼此獨立：

```

in postgresql.conf:
oauth_validator_libraries = 'example_org, my_validator'

in pg_hba.conf:
# TYPE   DATABASE   USER   ADDRESS    METHOD
hostssl  postgres   admin  0.0.0.0/0  oauth issuer=https://admin.example.com \
                                            scope="pg-admin openid email" \
                                            map=oauth-email \
                                            validator=my_validator \
                                            validator.foo="admin access" \
                                            validator.bar=https://magic.example.com

hostssl  postgres   all    0.0.0.0/0  oauth issuer=https://www.example.org \
                                            scope="pg-user openid profile" \
                                            validator=example_org \
                                            delegate_ident_mapping=1 \
                                            validator.magic=on \
                                            validator.more_magic=off
```

<br>

---

<a id="ftn.id-1.8.17.9.5.2.1.3.1.2"></a>

### 註腳 [#](#oauth-validator-hba-footnote-18) <a href="#oauth-validator-hba-footnote-18" id="oauth-validator-hba-footnote-18"></a>

[<sup class="para">[18] </sup>](https://www.postgresql.org/docs/19/oauth-validator-hba.html#id-1.8.17.9.5.2.1.3.1.2) 如果模組在 `validate_cb` 期間發現無效的選項值，建議將 `result->error_detail` 設為問題的說明並回傳 `false`，以[發出內部錯誤](https://www.postgresql.org/docs/19/oauth-validator-callbacks.html#OAUTH-VALIDATOR-CALLBACK-VALIDATE "50.3.2. Validate Callback")。

---

原文：[PostgreSQL 19.0 Documentation](https://www.postgresql.org/docs/19/oauth-validator-hba.html)（原文版本：19.0；核對日期：2026-12-02）
