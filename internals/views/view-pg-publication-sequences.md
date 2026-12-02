<a id="VIEW-PG-PUBLICATION-SEQUENCES"></a>

# 53.19. `pg_publication_sequences` [#](#id-53.19.-pg_publication_sequences)

<a id="id-1.10.5.23.2"></a>

The view `pg_publication_sequences` provides
information about the mapping between publications and sequences.

<a id="id-1.10.5.23.4"></a>

**Table 53.19. `pg_publication_sequences` Columns**

<table border="1" class="table" summary="pg_publication_sequences Columns"><colgroup><col/></colgroup><thead><tr><th class="catalog_table_entry"><p class="column_definition">
       Column Type
      </p>
<p>
       Description
      </p></th></tr></thead><tbody><tr><td class="catalog_table_entry"><p class="column_definition">
<code class="structfield">pubname</code> <code class="type">name</code>
       (references <a class="link" href="../catalogs/catalog-pg-publication.md" title="52.40. pg_publication"><code class="structname">pg_publication</code></a>.<code class="structfield">pubname</code>)
      </p>
<p>
       Name of publication
      </p></td></tr><tr><td class="catalog_table_entry"><p class="column_definition">
<code class="structfield">schemaname</code> <code class="type">name</code>
       (references <a class="link" href="../catalogs/catalog-pg-namespace.md" title="52.32. pg_namespace"><code class="structname">pg_namespace</code></a>.<code class="structfield">nspname</code>)
      </p>
<p>
       Name of schema containing sequence
      </p></td></tr><tr><td class="catalog_table_entry"><p class="column_definition">
<code class="structfield">sequencename</code> <code class="type">name</code>
       (references <a class="link" href="../catalogs/catalog-pg-class.md" title="52.11. pg_class"><code class="structname">pg_class</code></a>.<code class="structfield">relname</code>)
      </p>
<p>
       Name of sequence
      </p></td></tr></tbody></table>

<br>

---

原文：[PostgreSQL 19.0 Documentation](https://www.postgresql.org/docs/19/view-pg-publication-sequences.html)（英文原文，待翻譯；擷取日期：2026-12-01）
