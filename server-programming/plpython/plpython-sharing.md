<a id="PLPYTHON-SHARING"></a>

## 44.3. 共用資料 [#](#plpython-sharing) <a href="#plpython-sharing" id="plpython-sharing"></a>

全域字典 `SD` 可用來在同一工作階段內，儲存同一函式多次呼叫之間的私有資料。每個 PL/Python 函式都有自己的 `SD` 實例；不過觸發程序函式例外，它是每個函式針對每個觸發所在的關聯各有一個 `SD` 實例。

全域字典 `GD` 則儲存公開資料，工作階段中的所有 PL/Python 函式都能存取，請謹慎使用。<a id="id-1.8.11.11.2.3"></a>

每個函式在 Python 直譯器中都有自己的執行環境，因此 `myfunc` 的全域資料與函式引數無法供 `myfunc2` 使用。例外是前述 `GD` 字典中的資料。

---

原文：[PostgreSQL 19.0 Documentation](https://www.postgresql.org/docs/19/plpython-sharing.html)（原文版本：19.0；核對日期：2026-12-05）
