<a id="LOGICALDECODING-WRITER"></a>

## 47.8. 邏輯解碼輸出寫入器 [#](#logicaldecoding-writer) <a href="#logicaldecoding-writer" id="logicaldecoding-writer"></a>

可為邏輯解碼新增更多輸出方法。詳細資訊請參閱 `src/backend/replication/logical/logicalfuncs.c`。基本上需要提供三個函式：一個讀取 WAL、一個準備寫入輸出，另一個則寫入輸出（請參閱[第 47.7.5 節](logicaldecoding-output-plugin-writing.md#id-47.7.5.-functions-for-producing-output)）。

---

原文：[PostgreSQL 19.0 Documentation](https://www.postgresql.org/docs/19/logicaldecoding-writer.html)（原文版本：19.0；核對日期：2026-12-05）
