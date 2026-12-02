# PostgreSQL 手冊翻譯協作

以 `python scripts/pg_project.py` 確認版本及資料根目錄。目標版本取自 Git 分支或明確設定，目前是 PostgreSQL 19。現行資料根目錄固定為 `outputs/pg-translation`。清單、認領、送件、狀態及工具佇列均使用這個根目錄。舊版協定、審查成果及驗收記錄留在原有路徑。

依使用者 2026-12-02 指定，Claude 負責翻譯與送件，Codex 負責審稿、本地提交及 GitBook 公開驗證。使用者推送 Git 分支。

## Claude 取稿及送件

1. 在 [19 版翻譯清單](../pending-pages.md) 選一頁尚未勾選且無人認領的頁面。如果使用者指定範圍，從該範圍取頁。先認領，再讀取工作分支上的最新頁面作為底稿。
2. 對照 [PostgreSQL 19 官方手冊](https://www.postgresql.org/docs/19/)。依既有頁面最末的「原文」註記取得官方 HTML 檔名，至 `/docs/19/` 取同名頁面。GitBook 拆頁要依錨點找出實際對應小節。以擷取當天官方頁面顯示的版本和日期為準。
3. 「待核對」頁保留仍適用的既有譯文，補上 PostgreSQL 19 新增或改動的內容。「待翻譯」頁將已匯入的官方英文轉為正體中文。保留程式碼、識別字、表格結構、錨點與跨頁連結。涉及增刪範例、表格或小節等版本差異時，在自我核對紀錄列出官方依據與影響範圍。
4. 將完整 `page.md` 和 `meta.json` 放進 `agents/inbox/claude/<slug>/`。此路徑相對於 `python scripts/pg_project.py` 顯示的翻譯資料根目錄。在送件資料中填寫底稿及交件雜湊、`source_url`、`source_version`、`retrieved`、`submitted_at` 與 `self_review`。主手冊、目錄及翻譯清單由 Codex 維護。

## 認領、送件與狀態

- 有本機命令列時，使用 `python scripts/agent_handoff.py claim --agent claude --page <頁面路徑>`。檔案橋接環境先檢查現有有效認領，再在本目錄的 `claims/<slug>.json` 建立認領。將頁面路徑的 `/` 換為 `__` 取得 `<slug>`。
- 認領 JSON 包含 `page`、`agent`、`status`、`claimed_at`、`expires_at` 與選填的 `note`。開始時用 `active`，預設有效 12 小時。交稿後改用 `submitted` 並延長為 72 小時。時間採含時區的 ISO 8601 格式。
- 送件使用 UTF-8 與 LF。 `meta.json` 的欄位為 `page`、`agent`、`base_sha256`、`page_sha256`、`source_url`、`source_version`、`retrieved`、`submitted_at`、`self_review`。以 UTF-8 內容去除開頭 BOM、將 CRLF 正規化為 LF 後計算 SHA-256。時間採含時區的 ISO 8601 格式。
- 認領、交稿、狀態看板與代理訊息使用本目錄的 `claims/`、`inbox/`、`status/` 和 `messages/`。各自更新自己的看板。核對目前狀態可執行 `python scripts/agent_handoff.py status`。

## Codex 審稿與公開驗證

1. 對照 19 版官方原文審查整頁，核對技術語意、條件、例外、節號和術語，並檢查程式碼、HTML 表格、錨點與連結。沿用頁的 18 版頁尾只提供原文檔名線索。審稿採本次送件的 19 版來源及最新底稿。
2. 目前自動審稿會從底稿尋找固定主版本的來源 URL。對仍只有 18 版頁尾的底稿，或有官方版本差異而觸發結構檢查的頁面，由 Codex 逐頁對照 19 版原文與實際差異，再決定是否通過。舊版的快取或批准紀錄不能代替本次審稿。
3. 審稿通過後，由 Codex 整理對應目錄標題、更新清單狀態並本地提交。使用者推送後，確認 GitBook 載入新版頁面，檢查代表性連結跳轉、程式碼、表格及適用的桌面與窄版呈現。驗收範圍依本次實際送件及改動決定。
4. 13 個 19 版英文匯入頁已完成一次公開格式複驗。首批譯文可先選含表格、程式碼或頁內連結的少量代表頁，沿用先前已驗證的格式並確認譯文實際呈現。

18 版的處理紀錄與使用者裁決可查閱 [歷史協作協定](../../pg18-translation/agents/PROTOCOL.md)。
