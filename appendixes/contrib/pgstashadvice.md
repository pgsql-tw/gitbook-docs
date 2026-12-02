<a id="PGSTASHADVICE"></a>

# F.33. pg_stash_advice — store and automatically apply plan advice [#](#f.33.-pg_stash_advice-store-and-automatically-apply-plan-advice)

<dl class="toc"><dt><span class="sect2"><a href="#f.33.1.-functions">F.33.1. Functions</a></span></dt><dt><span class="sect2"><a href="#f.33.2.-configuration-parameters">F.33.2. Configuration Parameters</a></span></dt><dt><span class="sect2"><a href="#f.33.3.-author">F.33.3. Author</a></span></dt></dl>

<a id="id-1.11.7.43.2"></a>

The `pg_stash_advice` extension allows you to stash
[plan advice](pgplanadvice.md "F.30. pg_plan_advice — help the planner get the right plan") strings in dynamic
shared memory where they can be automatically applied. An
`advice stash` is a mapping from
[query identifiers](https://www.postgresql.org/docs/19/runtime-config-statistics.html#GUC-COMPUTE-QUERY-ID) to plan advice
strings. Whenever a session is asked to plan a query whose query ID appears
in the relevant advice stash, the plan advice string is automatically applied
to guide planning. Note that advice stashes are stored in dynamically
allocated shared memory. This means that it is important to be mindful
of memory consumption when deciding how much plan advice to stash.
Optionally, advice stashes and their contents can automatically be persisted
to disk and reloaded from disk; see
`pg_stash_advice.persist`, below.

In order to use this module, you will need to execute
`CREATE EXTENSION pg_stash_advice` in at least
one database, so that you have access to the SQL functions to manage
advice stashes. You will also need the `pg_stash_advice`
module to be loaded in all sessions where you want this module to
automatically apply advice. It will usually be best to do this by adding
`pg_stash_advice` to
[shared_preload_libraries](https://www.postgresql.org/docs/19/runtime-config-client.html#GUC-SHARED-PRELOAD-LIBRARIES) and restarting the server.

Once you have met the above criteria, you can create advice stashes
using the `pg_create_advice_stash` function described
below and set the plan advice for a given query ID in a given stash using
the `pg_set_stashed_advice` function. Then, you need
only configure `pg_stash_advice.stash_name` to point
to the chosen advice stash name. For some use cases, rather than setting
this on a system-wide basis, you may find it helpful to use
`ALTER DATABASE ... SET` or
`ALTER ROLE ... SET` to configure values that will apply
only to a database or only to a certain role. Likewise, it may sometimes
be better to set the stash name in a particular session using
`SET`.

Because `pg_stash_advice` works on the basis of query
identifiers, you will need to determine the query identifier for each query
whose plan you wish to control. You will also need to determine the advice
string that you wish to store for each query. One way to do this is to use
`EXPLAIN`: the `VERBOSE` option will
show the query ID, and the `PLAN_ADVICE` option will
show plan advice. Query identifiers can also be obtained through tools
such as [pg_stat_statements](pgstatstatements.md "F.34. pg_stat_statements — track statistics of SQL planning and execution") or
[Section 27.2.3](https://www.postgresql.org/docs/19/monitoring-stats.html#MONITORING-PG-STAT-ACTIVITY-VIEW "27.2.3. pg_stat_activity"), but these tools
will not provide plan advice strings. Note that
[compute_query_id](https://www.postgresql.org/docs/19/runtime-config-statistics.html#GUC-COMPUTE-QUERY-ID) must be enabled for query
identifiers to be computed; if set to `auto`, loading
`pg_stash_advice` will enable it automatically.

Stashed advice is applied only when a query is planned. Adding, replacing,
or removing a stash entry, or changing
`pg_stash_advice.stash_name`, does not affect plans that
have already been cached. See
[Section F.30.7](https://www.postgresql.org/docs/19/pgplanadvice.html#PGPLANADVICE-LIMITATIONS "F.30.7. Limitations").

Generally, the fact that the planner is able to change query plans as
the underlying distribution of data changes is a feature, not a bug.
Moreover, applying plan advice can have a noticeable performance cost even
when it does not result in a change to the query plan. Therefore, it is
a good idea to use this feature only when and to the extent needed.
Plan advice strings can be trimmed down to mention only those aspects
of the plan that need to be controlled, and used only for queries where
there is believed to be a significant risk of planner error.

Note that `pg_stash_advice` currently lacks a sophisticated
security model. Only the superuser, or a user to whom the superuser has
granted `EXECUTE` permission on the relevant functions,
may create advice stashes or alter their contents, but any user may set
`pg_stash_advice.stash_name` for their session, and this
may reveal the contents of any advice stash with that name. Users should
assume that information embedded in stashed advice strings may become visible
to non-privileged users.

<a id="PGSTASHADVICE-FUNCTIONS"></a>

### F.33.1. Functions [#](#f.33.1.-functions)

<dl class="variablelist"><dt><span class="term">
<code class="function">pg_create_advice_stash(stash_name text) returns void</code>
<a class="indexterm" id="id-1.11.7.43.10.2.1.1.2"></a>
</span></dt><dd><p>
      Creates a new, empty advice stash with the given name.
     </p></dd><dt><span class="term">
<code class="function">pg_drop_advice_stash(stash_name text) returns void</code>
<a class="indexterm" id="id-1.11.7.43.10.2.2.1.2"></a>
</span></dt><dd><p>
      Drops the named advice stash and all of its entries.
     </p></dd><dt><span class="term">
<code class="function">pg_set_stashed_advice(stash_name text, query_id bigint,
       advice_string text) returns void</code>
<a class="indexterm" id="id-1.11.7.43.10.2.3.1.2"></a>
</span></dt><dd><p>
      Stores an advice string in the named advice stash, associated with
      the given query identifier. If an entry for that query identifier
      already exists in the stash, it is replaced. If
      <em class="parameter"><code>advice_string</code></em> is <code class="literal">NULL</code>,
      any existing entry for that query identifier is removed.
     </p></dd><dt><span class="term">
<code class="function">pg_get_advice_stashes() returns setof (stash_name text,
       num_entries bigint)</code>
<a class="indexterm" id="id-1.11.7.43.10.2.4.1.2"></a>
</span></dt><dd><p>
      Returns one row for each advice stash, showing the stash name and
      the number of entries it contains.
     </p></dd><dt><span class="term">
<code class="function">pg_get_advice_stash_contents(stash_name text) returns setof
       (stash_name text, query_id bigint, advice_string text)</code>
<a class="indexterm" id="id-1.11.7.43.10.2.5.1.2"></a>
</span></dt><dd><p>
      Returns one row for each entry in the named advice stash. If
      <em class="parameter"><code>stash_name</code></em> is <code class="literal">NULL</code>, returns
      entries from all stashes.
     </p></dd><dt><span class="term">
<code class="function">pg_start_stash_advice_worker() returns void</code>
<a class="indexterm" id="id-1.11.7.43.10.2.6.1.2"></a>
</span></dt><dd><p>
      Starts the background worker, so that advice stash contents can be
      automatically persisted to disk.  If this module is included in
      <a class="xref" href="https://www.postgresql.org/docs/19/runtime-config-client.html#GUC-SHARED-PRELOAD-LIBRARIES">shared_preload_libraries</a> at startup time with
      <code class="literal">pg_stash_advice.persist = true</code>, the worker will be
      started automatically. When started manually, the worker will not load
      anything from disk, but it will still persist data to disk. You can then
      configure the server to start the worker automatically after the next
      restart, preserving any stashed advice you add now.
     </p></dd></dl>

<a id="PGSTASHADVICE-CONFIG-PARAMS"></a>

### F.33.2. Configuration Parameters [#](#f.33.2.-configuration-parameters)

<dl class="variablelist"><dt><span class="term">
<code class="varname">pg_stash_advice.persist</code> (<code class="type">boolean</code>)
     <a class="indexterm" id="id-1.11.7.43.11.2.1.1.3"></a>
</span></dt><dd><p>
      Controls whether the advice stashes and stash entries should be
      persisted to disk. This is on by default. If any stashes are persisted,
      a file named <code class="literal">pg_stash_advice.tsv</code> will be created in
      the data directory. Stashes are loaded and saved using a background
      worker process.  This parameter can only be set at server start.
     </p></dd><dt><span class="term">
<code class="varname">pg_stash_advice.persist_interval</code> (<code class="type">integer</code>)
     <a class="indexterm" id="id-1.11.7.43.11.2.2.1.3"></a>
</span></dt><dd><p>
      Specifies the interval, in seconds, between checks for changes that
      need to be written to <code class="literal">pg_stash_advice.tsv</code>. If set to
      zero, changes are only written when the server shuts down. The default
      value is <code class="literal">30</code>. This parameter can only be set in the
      <code class="filename">postgresql.conf</code> file or on the server command line.
     </p></dd><dt><span class="term">
<code class="varname">pg_stash_advice.stash_name</code> (<code class="type">string</code>)
     <a class="indexterm" id="id-1.11.7.43.11.2.3.1.3"></a>
</span></dt><dd><p>
      Specifies the name of the advice stash to consult during query
      planning. The default value is the empty string, which disables
      this module.
     </p></dd></dl>

<a id="PGSTASHADVICE-AUTHOR"></a>

### F.33.3. Author [#](#f.33.3.-author)

Robert Haas `<rhaas@postgresql.org>`

---

原文：[PostgreSQL 19.0 Documentation](https://www.postgresql.org/docs/19/pgstashadvice.html)（英文原文，待翻譯；擷取日期：2026-12-01）
