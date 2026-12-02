<a id="VIEW-PG-DSM-REGISTRY-ALLOCATIONS"></a>

# 53.8. `pg_dsm_registry_allocations` [#](#id-53.8.-pg_dsm_registry_allocations)

<a id="id-1.10.5.12.2"></a>

The `pg_dsm_registry_allocations` view shows shared
memory allocations tracked in the dynamic shared memory (DSM) registry.
This includes memory allocated by extensions using the mechanisms detailed
in [Section 36.10.11.3](https://www.postgresql.org/docs/19/xfunc-c.html#XFUNC-SHARED-ADDIN-DYNAMIC "36.10.11.3. Allocating Dynamic Shared Memory after Startup").

<a id="id-1.10.5.12.4"></a>

**Table 53.8. `pg_dsm_registry_allocations` Columns**

<table border="1" class="table" summary="pg_dsm_registry_allocations Columns"><colgroup><col/></colgroup><thead><tr><th class="catalog_table_entry"><p class="column_definition">
       Column Type
      </p>
<p>
       Description
      </p></th></tr></thead><tbody><tr><td class="catalog_table_entry"><p class="column_definition">
<code class="structfield">name</code> <code class="type">text</code>
</p>
<p>
       The name of the allocation in the DSM registry.
      </p></td></tr><tr><td class="catalog_table_entry"><p class="column_definition">
<code class="structfield">type</code> <code class="type">text</code>
</p>
<p>
       The type of allocation.  Possible values are <code class="literal">segment</code>,
       <code class="literal">area</code>, and <code class="literal">hash</code>, which correspond
       to dynamic shared memory segments, areas, and hash tables, respectively.
      </p></td></tr><tr><td class="catalog_table_entry"><p class="column_definition">
<code class="structfield">size</code> <code class="type">int8</code>
</p>
<p>
       Size of the allocation in bytes.  NULL for entries that failed
       initialization.
      </p></td></tr></tbody></table>

<br>

By default, the `pg_dsm_registry_allocations` view
can be read only by superusers or roles with privileges of the
`pg_read_all_stats` role.

---

原文：[PostgreSQL 19.0 Documentation](https://www.postgresql.org/docs/19/view-pg-dsm-registry-allocations.html)（英文原文，待翻譯；擷取日期：2026-12-01）
