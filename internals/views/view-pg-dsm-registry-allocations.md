<a id="VIEW-PG-DSM-REGISTRY-ALLOCATIONS"></a>

# 53.8. `pg_dsm_registry_allocations` [#](#id-53.8.-pg_dsm_registry_allocations) <a href="#id-53.8.-pg_dsm_registry_allocations" id="id-53.8.-pg_dsm_registry_allocations"></a>

<a id="id-1.10.5.12.2"></a>

檢視表 `pg_dsm_registry_allocations` 顯示由動態共享記憶體（DSM）登錄所追蹤的共享記憶體配置。這包含擴充功能使用[第 36.10.11.3 節](https://www.postgresql.org/docs/19/xfunc-c.html#XFUNC-SHARED-ADDIN-DYNAMIC "36.10.11.3. Allocating Dynamic Shared Memory after Startup")所詳述之機制配置的記憶體。

<a id="id-1.10.5.12.4"></a>

**表 53.8. `pg_dsm_registry_allocations` 欄位**

<table border="1" class="table" summary="pg_dsm_registry_allocations Columns"><colgroup><col/></colgroup><thead><tr><th class="catalog_table_entry"><p class="column_definition">
       欄位類型
      </p>
<p>
       說明
      </p></th></tr></thead><tbody><tr><td class="catalog_table_entry"><p class="column_definition">
<code class="structfield">name</code> <code class="type">text</code>
</p>
<p>
       該配置在 DSM 登錄中的名稱。
      </p></td></tr><tr><td class="catalog_table_entry"><p class="column_definition">
<code class="structfield">type</code> <code class="type">text</code>
</p>
<p>
       配置的類型。可能的值為 <code class="literal">segment</code>、<code class="literal">area</code> 及 <code class="literal">hash</code>，分別對應動態共享記憶體區段、區域及雜湊表。
      </p></td></tr><tr><td class="catalog_table_entry"><p class="column_definition">
<code class="structfield">size</code> <code class="type">int8</code>
</p>
<p>
       配置的大小（以位元組為單位）。初始化失敗的項目為 NULL。
      </p></td></tr></tbody></table>

<br>

預設情況下，只有超級使用者或具有 `pg_read_all_stats` 角色權限的角色可以讀取 `pg_dsm_registry_allocations` 檢視表。

---

原文：[PostgreSQL 19.0 Documentation](https://www.postgresql.org/docs/19/view-pg-dsm-registry-allocations.html)（原文版本：19.0；核對日期：2026-12-02）
