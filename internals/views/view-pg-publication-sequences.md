<a id="VIEW-PG-PUBLICATION-SEQUENCES"></a>

# 53.19. `pg_publication_sequences` [#](#id-53.19.-pg_publication_sequences) <a href="#id-53.19.-pg_publication_sequences" id="id-53.19.-pg_publication_sequences"></a>

<a id="id-1.10.5.23.2"></a>

檢視表 `pg_publication_sequences` 提供發佈與序列之間對應關係的資訊。

<a id="id-1.10.5.23.4"></a>

**表 53.19. `pg_publication_sequences` 欄位**

<table border="1" class="table" summary="pg_publication_sequences Columns"><colgroup><col/></colgroup><thead><tr><th class="catalog_table_entry"><p class="column_definition">
       欄位類型
      </p>
<p>
       說明
      </p></th></tr></thead><tbody><tr><td class="catalog_table_entry"><p class="column_definition">
<code class="structfield">pubname</code> <code class="type">name</code>（參照 <a class="link" href="../catalogs/catalog-pg-publication.md" title="52.40. pg_publication"><code class="structname">pg_publication</code></a>.<code class="structfield">pubname</code>）
      </p>
<p>
       發佈名稱
      </p></td></tr><tr><td class="catalog_table_entry"><p class="column_definition">
<code class="structfield">schemaname</code> <code class="type">name</code>（參照 <a class="link" href="../catalogs/catalog-pg-namespace.md" title="52.32. pg_namespace"><code class="structname">pg_namespace</code></a>.<code class="structfield">nspname</code>）
      </p>
<p>
       包含序列之綱要的名稱
      </p></td></tr><tr><td class="catalog_table_entry"><p class="column_definition">
<code class="structfield">sequencename</code> <code class="type">name</code>（參照 <a class="link" href="../catalogs/catalog-pg-class.md" title="52.11. pg_class"><code class="structname">pg_class</code></a>.<code class="structfield">relname</code>）
      </p>
<p>
       序列名稱
      </p></td></tr></tbody></table>

<br>

---

原文：[PostgreSQL 19.0 Documentation](https://www.postgresql.org/docs/19/view-pg-publication-sequences.html)（原文版本：19.0；核對日期：2026-12-02）
