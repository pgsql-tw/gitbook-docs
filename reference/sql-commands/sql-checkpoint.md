<a id="SQL-CHECKPOINT"></a><a id="id-1.9.3.49.1"></a>

## CHECKPOINT

CHECKPOINT — 強制執行預寫式日誌檢查點

<a id="id-1.9.3.49.4"></a>

## 語法

```

CHECKPOINT [ ( option [, ...] ) ]

where option can be one of:

    FLUSH_UNLOGGED [ boolean ]
    MODE { FAST | SPREAD }
```

<a id="id-1.9.3.49.5"></a>

## 說明

檢查點是預寫式日誌序列中的一個時間點，在該點上，永久關聯的所有資料檔都已更新以反映日誌中的資訊。永久關聯檔案的所有資料都會被寫入（flush）到磁碟。除非指定了 `FLUSH_UNLOGGED`，否則不記錄日誌之關聯的髒緩衝區不會被寫入。關於檢查點期間會發生哪些事的更多細節，請參閱[第 28.5 節](../../server-administration/wal/wal-configuration.md)。

預設情況下，`CHECKPOINT` 命令會在下達命令時強制執行快速檢查點，而不等待系統排定的定期檢查點（由[第 19.5.2 節](../../server-administration/runtime-config/runtime-config-wal.md#runtime-config-wal-checkpoints)中的設定控制）。若要請求將檢查點分散在較長的時間內進行，請將 `MODE` 選項設為 `SPREAD`。`CHECKPOINT` 並非設計給正常運作期間使用。

伺服器可能會合併同時提出的多個檢查點請求。這類合併後的請求會包含所有選項的組合。例如，若一個工作階段請求快速檢查點，而另一個工作階段請求分散式檢查點，伺服器可能會合併這兩個請求，並執行一次快速檢查點。

若在復原期間執行，`CHECKPOINT` 命令會強制執行重新啟動點（請參閱[第 28.5 節](../../server-administration/wal/wal-configuration.md)），而不是寫入新的檢查點。

只有超級使用者或擁有 [pg_checkpoint](../../server-administration/user-manag/predefined-roles.md#PREDEFINED-ROLE-PG-CHECKPOINT) 角色權限的使用者，才能呼叫 `CHECKPOINT`。

## 參數

`FLUSH_UNLOGGED`
:   一般情況下，`CHECKPOINT` 不會寫入不記錄日誌之關聯的髒緩衝區。此選項預設為停用，啟用後會將不記錄日誌的關聯寫入磁碟。

`MODE`
:   設為預設值 `FAST` 時，所請求的檢查點會盡快完成，這可能使檢查點期間的 I/O 速率大幅升高。`MODE` 也可以設為 `SPREAD`，請求將檢查點分散在較長的時間內進行（由[第 19.5.2 節](../../server-administration/runtime-config/runtime-config-wal.md#runtime-config-wal-checkpoints)中的設定控制），就像系統排定的定期檢查點一樣。這可以降低檢查點期間的 I/O 速率。

*`boolean`*
:   指定所選選項應開啟或關閉。你可以寫 `TRUE`、`ON` 或 `1` 來啟用該選項，寫 `FALSE`、`OFF` 或 `0` 來停用它。*`boolean`* 值也可以省略，此時會假定為 `TRUE`。

<a id="id-1.9.3.49.6"></a>

## 相容性

`CHECKPOINT` 命令是 PostgreSQL 的語言擴充。

---

原文：[PostgreSQL 19.0 Documentation](https://www.postgresql.org/docs/19/sql-checkpoint.html)（原文版本：19.0；核對日期：2026-12-05）
