<a id="FUNCTIONS-TID"></a>

# 9.14. TID Functions [#](#id-9.14.-tid-functions)

<a id="id-1.5.8.20.2"></a><a id="id-1.5.8.20.3"></a><a id="id-1.5.8.20.4"></a>

[Table 9.45](https://www.postgresql.org/docs/19/functions-tid.html#FUNCTIONS-TID-TABLE "Table 9.45. TID Functions") lists functions for
the `tid` data type (tuple identifier).

<a id="FUNCTIONS-TID-TABLE"></a>

**Table 9.45. TID Functions**

<table border="1" class="table" summary="TID Functions"><colgroup><col/></colgroup><thead><tr><th class="func_table_entry"><p class="func_signature">
       Function
      </p>
<p>
       Description
      </p>
<p>
       Example(s)
      </p></th></tr></thead><tbody><tr><td class="func_table_entry"><p class="func_signature">
<code class="function">tid_block</code> ( <code class="type">tid</code> )
       → <code class="returnvalue">bigint</code>
</p>
<p>
       Extracts the block number from a tuple identifier.
      </p>
<p>
<code class="literal">tid_block('(42,7)'::tid)</code>
       → <code class="returnvalue">42</code>
</p></td></tr><tr><td class="func_table_entry"><p class="func_signature">
<code class="function">tid_offset</code> ( <code class="type">tid</code> )
       → <code class="returnvalue">integer</code>
</p>
<p>
       Extracts the tuple offset within the block from a tuple identifier.
      </p>
<p>
<code class="literal">tid_offset('(42,7)'::tid)</code>
       → <code class="returnvalue">7</code>
</p></td></tr></tbody></table>

<br>

---

原文：[PostgreSQL 19.0 Documentation](https://www.postgresql.org/docs/19/functions-tid.html)（英文原文，待翻譯；擷取日期：2026-12-01）
