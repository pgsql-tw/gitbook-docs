<a id="LOGICAL-REPLICATION-SEQUENCES"></a>

# 29.7. Replicating Sequences [#](#id-29.7.-replicating-sequences)

<dl class="toc"><dt><span class="sect2"><a href="#id-29.7.1.-sequence-definition-mismatches">29.7.1. Sequence Definition Mismatches</a></span></dt><dt><span class="sect2"><a href="#id-29.7.2.-refreshing-out-of-sync-sequences">29.7.2. Refreshing Out-of-Sync Sequences</a></span></dt><dt><span class="sect2"><a href="#id-29.7.3.-examples">29.7.3. Examples</a></span></dt></dl>

To synchronize sequences from a publisher to a subscriber, first publish
them using [`CREATE PUBLICATION ... FOR ALL SEQUENCES`](https://www.postgresql.org/docs/19/sql-createpublication.html#SQL-CREATEPUBLICATION-PARAMS-FOR-ALL-SEQUENCES) and then
on the subscriber:

* use [`CREATE SUBSCRIPTION`](../../reference/sql-commands/sql-createsubscription.md "CREATE SUBSCRIPTION")
  with [`copy_data = true`](https://www.postgresql.org/docs/19/sql-createsubscription.html#SQL-CREATESUBSCRIPTION-PARAMS-WITH-COPY-DATA) (the default) to copy the
  initial sequence values from the publisher.
* use [`ALTER SUBSCRIPTION ... REFRESH PUBLICATION`](https://www.postgresql.org/docs/19/sql-altersubscription.html#SQL-ALTERSUBSCRIPTION-PARAMS-REFRESH-PUBLICATION)
  to synchronize only newly added sequences.
* use [`ALTER SUBSCRIPTION ... REFRESH SEQUENCES`](https://www.postgresql.org/docs/19/sql-altersubscription.html#SQL-ALTERSUBSCRIPTION-PARAMS-REFRESH-SEQUENCES)
  to re-synchronize all sequences currently known to the subscription.

A *sequence synchronization worker* will be started
after executing any of the above subscriber commands, and will exit once the
sequences are synchronized.

The ability to launch a sequence synchronization worker is limited by the
[`max_sync_workers_per_subscription`](https://www.postgresql.org/docs/19/runtime-config-replication.html#GUC-MAX-SYNC-WORKERS-PER-SUBSCRIPTION)
configuration.

### Note

Sequence synchronization requires the publisher to be running
PostgreSQL 19 or later.

<a id="SEQUENCE-DEFINITION-MISMATCHES"></a>

### 29.7.1. Sequence Definition Mismatches [#](#id-29.7.1.-sequence-definition-mismatches)

The sequence synchronization worker validates that sequence definitions
match between publisher and subscriber. If mismatches exist, the worker
logs an error identifying them and exits. The apply worker continues
respawning the sequence synchronization worker until synchronization
succeeds. See also
[`wal_retrieve_retry_interval`](https://www.postgresql.org/docs/19/runtime-config-replication.html#GUC-WAL-RETRIEVE-RETRY-INTERVAL).

To resolve this, use
[`ALTER SEQUENCE`](../../reference/sql-commands/sql-altersequence.md "ALTER SEQUENCE")
to align the subscriber's sequence parameters with those of the publisher.

<a id="SEQUENCES-OUT-OF-SYNC"></a>

### 29.7.2. Refreshing Out-of-Sync Sequences [#](#id-29.7.2.-refreshing-out-of-sync-sequences)

Subscriber sequence values will become out of sync as the publisher
advances them.

To detect this, compare the
[pg_subscription_rel](../../internals/catalogs/catalog-pg-subscription-rel.md "52.55. pg_subscription_rel").`srsublsn`
on the subscriber with the `page_lsn` obtained
from the [`pg_get_sequence_data`](https://www.postgresql.org/docs/19/functions-sequence.html#FUNC-PG-GET-SEQUENCE-DATA)
function for the sequence on the publisher. Then run
[`ALTER SUBSCRIPTION ... REFRESH SEQUENCES`](https://www.postgresql.org/docs/19/sql-altersubscription.html#SQL-ALTERSUBSCRIPTION-PARAMS-REFRESH-SEQUENCES) to
re-synchronize if necessary.

### Warning

Each sequence caches a block of values (typically 32) in memory before
generating a new WAL record, so its LSN advances only after the entire
cached batch has been consumed. As a result, sequence value drift cannot
be detected by LSN comparison when sequence increments fall within the
same cached block (typically 32 values).

<a id="LOGICAL-REPLICATION-SEQUENCES-EXAMPLES"></a>

### 29.7.3. Examples [#](#id-29.7.3.-examples)

Create some sequences on the publisher.

```

/* pub # */ CREATE SEQUENCE s1 START WITH 10 INCREMENT BY 1;
/* pub # */ CREATE SEQUENCE s2 START WITH 100 INCREMENT BY 10;
```

Create the same sequences on the subscriber.

```

/* sub # */ CREATE SEQUENCE s1 START WITH 10 INCREMENT BY 1;
/* sub # */ CREATE SEQUENCE s2 START WITH 100 INCREMENT BY 10;
```

Advance the sequences on the publisher a few times.

```

/* pub # */ SELECT nextval('s1');
 nextval
---------
      10
(1 row)
/* pub # */ SELECT nextval('s1');
 nextval
---------
      11
(1 row)
/* pub # */ SELECT nextval('s2');
 nextval
---------
     100
(1 row)
/* pub # */ SELECT nextval('s2');
 nextval
---------
     110
(1 row)
```

Check the sequence page LSNs on the publisher.

```

/* pub # */ SELECT * FROM pg_get_sequence_data('s1');
 last_value | is_called |  page_lsn
------------+-----------+------------
         11 | t         | 0/0178F9E0
(1 row)
/* pub # */ SELECT * FROM pg_get_sequence_data('s2');
 last_value | is_called |  page_lsn
------------+-----------+------------
        110 | t         | 0/0178FAB0
(1 row)
```

Create a publication for the sequences.

```

/* pub # */ CREATE PUBLICATION pub1 FOR ALL SEQUENCES;
```

Subscribe to the publication.

```

/* sub # */ CREATE SUBSCRIPTION sub1
/* sub - */ CONNECTION 'host=localhost dbname=test_pub application_name=sub1'
/* sub - */ PUBLICATION pub1;
```

Verify that the initial sequence values are synchronized.

```

/* sub # */ SELECT last_value, is_called FROM s1;
 last_value | is_called
------------+-----------
         11 | t
(1 row)

/* sub # */ SELECT last_value, is_called FROM s2;
 last_value | is_called
------------+-----------
        110 | t
(1 row)
```

Confirm that the sequence page LSNs on the publisher have been recorded
on the subscriber.

```

/* sub # */ SELECT srrelid::regclass, srsublsn FROM pg_subscription_rel;
 srrelid |  srsublsn
---------+------------
 s1      | 0/0178F9E0
 s2      | 0/0178FAB0
(2 rows)
```

Advance the sequences on the publisher 50 more times.

```

/* pub # */  SELECT nextval('s1') FROM generate_series(1,50);
/* pub # */  SELECT nextval('s2') FROM generate_series(1,50);
```

Check the sequence page LSNs on the publisher.

```

/* pub # */ SELECT * FROM pg_get_sequence_data('s1');
 last_value | is_called |  page_lsn
------------+-----------+------------
         61 | t         | 0/017CED28
(1 row)

/* pub # */ SELECT * FROM pg_get_sequence_data('s2');
 last_value | is_called |  page_lsn
------------+-----------+------------
        610 | t         | 0/017CEDF8
(1 row)
```

The difference between the sequence page LSNs on the publisher and the
sequence page LSNs on the subscriber indicates that the sequences are out
of sync. Re-synchronize all sequences known to the subscriber using
[`ALTER SUBSCRIPTION ... REFRESH SEQUENCES`](https://www.postgresql.org/docs/19/sql-altersubscription.html#SQL-ALTERSUBSCRIPTION-PARAMS-REFRESH-SEQUENCES).

```

/* sub # */ ALTER SUBSCRIPTION sub1 REFRESH SEQUENCES;
```

Recheck the sequences on the subscriber.

```

/* sub # */ SELECT last_value, is_called FROM s1;
 last_value | is_called
------------+-----------
         61 | t
(1 row)

/* sub # */ SELECT last_value, is_called FROM s2;
 last_value | is_called
------------+-----------
        610 | t
(1 row)
```

---

原文：[PostgreSQL 19.0 Documentation](https://www.postgresql.org/docs/19/logical-replication-sequences.html)（英文原文，待翻譯；擷取日期：2026-12-01）
