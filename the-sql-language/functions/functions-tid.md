<a id="FUNCTIONS-TID"></a>

# 9.14. TID 函式 [#](#id-9.14.-tid-functions) <a href="#id-9.14.-tid-functions" id="id-9.14.-tid-functions"></a>

<a id="id-1.5.8.20.2"></a><a id="id-1.5.8.20.3"></a><a id="id-1.5.8.20.4"></a>

[表 9.45](https://www.postgresql.org/docs/19/functions-tid.html#FUNCTIONS-TID-TABLE "Table 9.45. TID Functions")列出了用於 `tid` 資料型別（元組識別碼，tuple identifier）的函式。

<a id="FUNCTIONS-TID-TABLE"></a>

**表 9.45. TID 函式**

<table border="1" class="table" summary="TID Functions"><colgroup><col/></colgroup><thead><tr><th class="func_table_entry"><p class="func_signature">
       函式
      </p>
<p>
       說明
      </p>
<p>
       範例
      </p></th></tr></thead><tbody><tr><td class="func_table_entry"><p class="func_signature">
<code class="function">tid_block</code> ( <code class="type">tid</code> )
       → <code class="returnvalue">bigint</code>
</p>
<p>
       從元組識別碼中取出區塊編號。
      </p>
<p>
<code class="literal">tid_block('(42,7)'::tid)</code>
       → <code class="returnvalue">42</code>
</p></td></tr><tr><td class="func_table_entry"><p class="func_signature">
<code class="function">tid_offset</code> ( <code class="type">tid</code> )
       → <code class="returnvalue">integer</code>
</p>
<p>
       從元組識別碼中取出該元組在區塊內的位移量。
      </p>
<p>
<code class="literal">tid_offset('(42,7)'::tid)</code>
       → <code class="returnvalue">7</code>
</p></td></tr></tbody></table>

<br>

---

原文：[PostgreSQL 19.0 Documentation](https://www.postgresql.org/docs/19/functions-tid.html)（原文版本：19.0；核對日期：2026-12-02）
