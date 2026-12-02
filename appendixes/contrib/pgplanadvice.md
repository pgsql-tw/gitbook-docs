<a id="PGPLANADVICE"></a>

# F.30. pg_plan_advice — 協助規劃器取得正確的計畫 [#](#f.30.-pg_plan_advice-help-the-planner-get-the-right-plan) <a href="#f.30.-pg_plan_advice-help-the-planner-get-the-right-plan" id="f.30.-pg_plan_advice-help-the-planner-get-the-right-plan"></a>

<dl class="toc"><dt><span class="sect2"><a href="#f.30.1.-getting-started">F.30.1. 入門</a></span></dt><dt><span class="sect2"><a href="#f.30.2.-how-it-works">F.30.2. 運作方式</a></span></dt><dt><span class="sect2"><a href="#f.30.3.-advice-targets">F.30.3. 建議目標</a></span></dt><dt><span class="sect2"><a href="#f.30.4.-advice-tags">F.30.4. 建議標籤</a></span></dt><dt><span class="sect2"><a href="#f.30.5.-advice-feedback">F.30.5. 建議回饋</a></span></dt><dt><span class="sect2"><a href="#f.30.6.-configuration-parameters">F.30.6. 設定參數</a></span></dt><dt><span class="sect2"><a href="#f.30.7.-limitations">F.30.7. 限制</a></span></dt><dt><span class="sect2"><a href="#f.30.8.-author">F.30.8. 作者</a></span></dt></dl>

<a id="id-1.11.7.40.2"></a>

`pg_plan_advice` 模組可以使用一種專用的「計畫建議」（plan advice）迷你語言，描述、重現及改變規劃器的關鍵決策。它的用意是讓使用者能夠穩定自己認為良好的計畫選擇，也能試驗規劃器認為並非最佳的計畫。

請注意，由於規劃器通常會做出良好的決策，推翻它的判斷很容易適得其反。舉例來說，如果底層資料的分布改變，規劃器通常可以調整計畫，以設法維持良好的效能。如果計畫建議阻止了這一點，就可能會選出非常差的計畫。只有在限制規劃器選擇所帶來的好處大於風險時，才應使用計畫建議，這一點非常重要。

<a id="PGPLANADVICE-GETTING-STARTED"></a>

### F.30.1. 入門 [#](#f.30.1.-getting-started) <a href="#f.30.1.-getting-started" id="f.30.1.-getting-started"></a>

首先，你必須安排載入 `pg_plan_advice` 模組。你可以將 `pg_plan_advice` 加入 [shared_preload_libraries](https://www.postgresql.org/docs/19/runtime-config-client.html#GUC-SHARED-PRELOAD-LIBRARIES) 並重新啟動伺服器，在全系統層級載入；也可以將它加入 [session_preload_libraries](https://www.postgresql.org/docs/19/runtime-config-client.html#GUC-SESSION-PRELOAD-LIBRARIES) 並啟動新的工作階段；或使用 [`LOAD`](../../reference/sql-commands/sql-load.md "LOAD") 指令將它載入個別工作階段。

載入 `pg_plan_advice` 模組後，[`EXPLAIN`](../../reference/sql-commands/sql-explain.md "EXPLAIN") 就會支援 `PLAN_ADVICE` 選項。你可以使用此選項查看所選計畫的計畫建議字串。例如：

```

EXPLAIN (COSTS OFF, PLAN_ADVICE)
        SELECT * FROM join_fact f JOIN join_dim d ON f.dim_id = d.id;
             QUERY PLAN
------------------------------------
 Hash Join
   Hash Cond: (f.dim_id = d.id)
   ->  Seq Scan on join_fact f
   ->  Hash
         ->  Seq Scan on join_dim d
 Generated Plan Advice:
   JOIN_ORDER(f d)
   HASH_JOIN(d)
   SEQ_SCAN(f d)
   NO_GATHER(f d)
```

在此範例中，使用者並未指定任何建議；規劃器可以自由做出它認為最好的決策，而這些決策會以建議字串的形式記錄下來。`JOIN_ORDER(f d)` 表示 `f` 應為驅動資料表，而它第一個要聯結的資料表是 `d`。`HASH_JOIN(d)` 表示 `d` 應出現在雜湊聯結的內側。`SEQ_SCAN(f d)` 表示 `f` 與 `d` 都應透過循序掃描存取。`NO_GATHER(f d)` 表示 `f` 與 `d` 都不應出現在 `Gather` 或 `Gather Merge` 節點之下。關於計畫建議迷你語言的更多詳細資訊，請參閱下文關於[建議目標](#f.30.3.-advice-targets "F.30.3. Advice Targets")與[建議標籤](#f.30.4.-advice-tags "F.30.4. Advice Tags")的說明。

取得某個查詢的建議字串後，你就可以用它來控制該查詢的規劃方式。做法是將 `pg_plan_advice.advice` 設為你選定的建議字串。這可以是系統產生的建議字串，也可以是你自己撰寫的。建立自己的建議字串的一個好方法，是取系統產生的字串，只挑出你想強制的元素。在上面的範例中，`pg_plan_advice` 針對聯結順序、聯結方法、掃描方法及平行處理的使用輸出了建議，但你可能只想控制聯結順序：

```

SET pg_plan_advice.advice = 'JOIN_ORDER(f d)';
EXPLAIN (COSTS OFF)
        SELECT * FROM join_fact f JOIN join_dim d ON f.dim_id = d.id;
             QUERY PLAN
------------------------------------
 Hash Join
   Hash Cond: (f.dim_id = d.id)
   ->  Seq Scan on join_fact f
   ->  Hash
         ->  Seq Scan on join_dim d
 Supplied Plan Advice:
   JOIN_ORDER(f d) /* matched */
```

由於沒有指定 `EXPLAIN` 的 `PLAN_ADVICE` 選項，系統不會為此計畫產生建議字串。不過，所提供的計畫建議仍會顯示出來，讓任何查看 `EXPLAIN` 輸出的人都知道所選的計畫受到了計畫建議的影響。如果不需要所提供計畫建議的相關資訊，可以設定 `pg_plan_advice.always_explain_supplied_advice = false` 來隱藏。對於所提供的每一項建議，輸出都會顯示[建議回饋](#f.30.5.-advice-feedback "F.30.5. Advice Feedback")，指出該建議是否成功套用到查詢上。在這個例子中，回饋為 `/* matched */`，表示在查詢中找到了 `f` 與 `d`，且產生的查詢計畫符合指定的建議。

<a id="PGPLANADVICE-HOW-IT-WORKS"></a>

### F.30.2. 運作方式 [#](#f.30.2.-how-it-works) <a href="#f.30.2.-how-it-works" id="f.30.2.-how-it-works"></a>

計畫建議以命令式撰寫；也就是說，它指定應該做什麼。然而在實作層面，`pg_plan_advice` 的運作方式是告訴核心規劃器不應該做什麼。換句話說，它是透過限制規劃器的選擇來運作，而不是取代規劃器。因此，無論你提供什麼建議，得到的永遠只會是核心規劃器原本就會為該查詢考慮的計畫。如果你試圖提供建議字串來強制你認為正確的計畫，但規劃器仍然無法產生想要的計畫，這表示你的建議字串有錯誤，或者核心規劃器認為該計畫不可行。這通常出於兩個原因之一。第一，規劃器可能認為你試圖強制的計畫在語意上不正確，也就是會產生錯誤的結果，因此沒有考慮它。第二，規劃器可能基於成本以外的理由，排除了你希望產生的計畫。例如，對於像 `SELECT * FROM some_table` 這樣非常簡單的查詢，查詢規劃器會在進行任何成本計算之前，就判定在此使用索引毫無價值。即使你設定 `enable_seqscan = false`，也無法強制它為這個查詢使用索引，用計畫建議同樣無法強制。

指定計畫建議絕不應導致規劃器失敗。不過，如果你指定的計畫建議要求不可能的事，你可能會得到一個在 `EXPLAIN` 輸出中有某些計畫節點被標示為 `Disabled: true` 的計畫。在某些情況下，這樣的計畫基本上會與完全沒有提供建議時得到的計畫相同，但在其他情況下，它們可能會差很多。例如：

```

SET pg_plan_advice.advice = 'JOIN_ORDER(x f d)';
EXPLAIN (COSTS OFF)
        SELECT * FROM join_fact f JOIN join_dim d ON f.dim_id = d.id;
                     QUERY PLAN
----------------------------------------------------
 Nested Loop
   Disabled: true
   ->  Seq Scan on join_fact f
   ->  Index Scan using join_dim_pkey on join_dim d
         Index Cond: (id = f.dim_id)
 Supplied Plan Advice:
   JOIN_ORDER(x f d) /* partially matched */
```

由於 `f` 與 `d` 都不是 `JOIN_ORDER()` 規格中的第一個資料表，規劃器會停用它們兩者之間所有的直接聯結，因為它認為應該先與 `x` 聯結。由於規劃不允許失敗，兩個關係之間被停用的計畫最終仍會被選出，但這裡用的是 `Nested Loop`，而不是上面未指定建議的範例中所選的 `Hash Join`。這類情況可能以數種不同的方式發生；一旦發生，產生的計畫通常會比完全未指定建議時更差。因此，最好確認你指定的建議確實適用於它所套用的查詢，且結果符合預期。

<a id="PGPLANADVICE-TARGETS"></a>

### F.30.3. 建議目標 [#](#f.30.3.-advice-targets) <a href="#f.30.3.-advice-targets" id="f.30.3.-advice-targets"></a>

*建議目標*（advice target）唯一識別特定查詢中所涉及之特定關係的特定實例。在簡單的情況下，例如上面所示的範例，建議目標就只是關係的別名。然而，當使用子查詢、資料表有分割，或同一個關係別名在同一個子查詢中被提及多次時（例如 `(foo JOIN bar ON foo.a = bar.a) x JOIN foo ON x.b = foo.b`），就需要更複雜的語法。這三種情況的任意組合都可能同時發生：一個關係可能被提及多次、有分割，並且在子查詢內使用。

因此，關係識別碼的一般語法為：

```

alias_name#occurrence_number/partition_schema.partition_name@plan_name
```

除了 `alias_name` 之外，所有組成部分都是選用的，只在需要時才會包含。省略某個組成部分時，其前面的標點也必須一併省略。對於某個關係在指定子查詢中的第一次出現，產生的建議會省略出現次數編號，但如有需要，寫成 `#1` 也是合法的。對於分割資料表的子資料表，分割區的綱要與分割區名稱是必要的；否則兩者都會省略。最上層計畫的計畫名稱會省略，任何子計畫則必須包含計畫名稱。

僅檢視查詢並不一定容易判斷正確的建議目標。例如，如果規劃器將子查詢提升到上層查詢層級，其中的所有內容都會成為上層查詢層級的一部分，並使用上層查詢的子計畫名稱（如果提升到最上層，則沒有子計畫名稱）。此外，正確的子查詢名稱有時並不明顯。例如，當兩個查詢使用 `UNION` 或 `INTERSECT` 等運算結合時，SQL 語法中並沒有子查詢的名稱；系統會改為每個分支指派一個系統產生的名稱。找出正確建議目標最簡單的方法，是使用 `EXPLAIN (PLAN_ADVICE)` 並檢查產生的建議。

<a id="PGPLANADVICE-TAGS"></a>

### F.30.4. 建議標籤 [#](#f.30.4.-advice-tags) <a href="#f.30.4.-advice-tags" id="f.30.4.-advice-tags"></a>

*建議標籤*（advice tag）指定應對查詢的某個部分強制執行的特定行為，例如特定的聯結順序或聯結方法。所有建議標籤都以[建議目標](#f.30.3.-advice-targets "F.30.3. Advice Targets")作為引數，許多標籤允許建議目標的清單，在某些情況下清單還可以巢狀多層。建議標籤分為數種不同類別，各自控制查詢規劃的不同面向。

<a id="PGPLANADVICE-SCAN-METHOD"></a>

#### F.30.4.1. 掃描方法建議 [#](#f.30.4.1.-scan-method-advice) <a href="#f.30.4.1.-scan-method-advice" id="f.30.4.1.-scan-method-advice"></a>

```

SEQ_SCAN(target [ ... ])
TID_SCAN(target [ ... ])
INDEX_SCAN(target index_name [ ... ])
INDEX_ONLY_SCAN(target index_name [ ... ])
FOREIGN_JOIN((target [ ... ]) [ ... ])
BITMAP_HEAP_SCAN(target [ ... ])
DO_NOT_SCAN(target [ ... ])
```

`SEQ_SCAN` 指定每個目標應使用 `Seq Scan` 掃描。`TID_SCAN` 指定每個目標應使用 `TID Scan` 或 `TID Range Scan` 掃描。`BITMAP_HEAP_SCAN` 指定每個目標應使用 `Bitmap Heap Scan` 掃描。

`INDEX_SCAN` 指定每個目標應在指定名稱的索引上使用 `Index Scan` 掃描。`INDEX_ONLY_SCAN` 類似，但指定使用 `Index Only Scan`。無論哪一種，索引名稱都可以加上綱要限定，但並非必要。

`FOREIGN_JOIN` 指定兩個以上外部資料表之間的聯結應下推到遠端伺服器，使其能以單一 `Foreign Scan` 實作。對單一外部資料表指定 `FOREIGN_JOIN` 既不必要也不允許：無論如何都必須使用 `Foreign Scan`。如果你想防止某個聯結被下推，可以考慮為此使用 `JOIN_ORDER` 標籤。

`DO_NOT_SCAN` 指定某個特定目標完全不應出現在最終計畫中。在大多數情況下，這是不可能的，只會使目標關係的掃描被標示為停用。不過在某些情況下，規劃器會考慮一些最佳化，將計畫樹的一部分複製並變動後，作為原始部分的替代方案加以考慮。在這些情況下，可以使用 `DO_NOT_SCAN` 排除不偏好的替代方案。

規劃器支援的掃描類型遠不只這裡列出的幾種；然而在大多數其他情況下，並沒有有意義的決策需要做，因此也不需要建議。例如，出現在 `FROM` 子句中的集合回傳函式，其輸出只能使用 `Function Scan` 掃描，因此建議沒有任何可以改變的空間。

<a id="PGPLANADVICE-JOIN-ORDER"></a>

#### F.30.4.2. 聯結順序建議 [#](#f.30.4.2.-join-order-advice) <a href="#f.30.4.2.-join-order-advice" id="f.30.4.2.-join-order-advice"></a>

```

JOIN_ORDER(join_order_item [ ... ])

where join_order_item is:

advice_target |
( join_order_item [ ... ] ) |
{ join_order_item [ ... ] }
```

使用不含任何子清單的 `JOIN_ORDER` 時，它指定一個外層深度（outer-deep）聯結，以第一個建議目標作為驅動資料表，並依指定的順序依次與後續每個建議目標聯結。例如，`JOIN_ORDER(a b c)` 表示 `a` 應為驅動資料表，且應先與 `b` 聯結，再與 `c` 聯結。如果查詢中除了 `a`、`b` 與 `c` 之外還有其他關係，其餘的關係之後可以用任何方式聯結。

如果 `JOIN_ORDER` 清單包含以小括號括住的子清單，它指定的是非外層深度聯結。子清單中的關係必須先彼此聯結，就如同該子清單是最上層的 `JOIN_ORDER` 清單一樣，而產生的聯結結果接著必須在聯結順序的適當位置出現在聯結的內側。例如，`JOIN_ORDER(a (b c) d)` 要求以下形式的計畫：

```

Join
  ->  Join
        -> Scan on a
        -> Join
             -> Scan on b
             -> Scan on c
  ->  Scan on d
```

如果 `JOIN_ORDER` 清單包含以大括號括住的子清單，同樣指定非外層深度聯結。不過，子清單內的聯結順序不受限制。例如，指定 `JOIN_ORDER(a {b c} d)` 會允許在前一個範例中交換 `b` 與 `c` 的掃描，而使用小括號時則不允許。

以小括號括住的子清單可以任意巢狀，但以大括號括住的子清單本身不能包含子清單。

有時需要多個 `JOIN_ORDER()` 實例，才能完全限制聯結順序。當規劃器分別最佳化多個聯結問題時就會發生這種情況。這可能是因為存在子查詢，或因為有分割區感知聯結。在後者的情況下，分割區感知聯結的每個分支都可以有自己的聯結順序，與其他分支互相獨立。

<a id="PGPLANADVICE-JOIN-METHOD"></a>

#### F.30.4.3. 聯結方法建議 [#](#f.30.4.3.-join-method-advice) <a href="#f.30.4.3.-join-method-advice" id="f.30.4.3.-join-method-advice"></a>

```

join_method_name(join_method_item [ ... ])

where join_method_name is:

{ MERGE_JOIN_MATERIALIZE | MERGE_JOIN_PLAIN | NESTED_LOOP_MATERIALIZE | NESTED_LOOP_MEMOIZE | NESTED_LOOP_PLAIN | HASH_JOIN }

and join_method_item is:

{ advice_target |
( advice_target [ ... ] ) }
```

聯結方法建議指定應出現在使用指定聯結方法之聯結內側的關係或關係集合。例如，`HASH_JOIN(a b)` 表示 `a` 與 `b` 各自都應出現在雜湊聯結的內側；符合要求的計畫必須至少包含兩個雜湊聯結，其中一個的內側只有 `a`，另一個的內側只有 `b`。另一方面，`HASH_JOIN((a b))` 表示 `a` 與 `b` 的聯結結果應一起出現在單一雜湊聯結的內側。

請注意，聯結方法建議隱含著一項否定性的聯結順序限制。由於指定的關係必須位於使用指定方法之聯結的內側，它們都不能作為整個聯結問題的驅動資料表。此外，在集合內的所有關係彼此聯結完成之前，集合內的任何關係都不應與集合外的任何關係聯結。例如，如果建議指定了 `HASH_JOIN((a b))`，而系統一開始就將其中任一個與第三個關係 `c` 聯結，產生的計畫就永遠無法符合「將恰好這兩個關係放在雜湊聯結內側」的要求。對同一個查詢同時使用聯結順序建議與聯結方法建議時，最好確認兩者不會要求互不相容的聯結順序。

<a id="PGPLANADVICE-PARTITIONWISE"></a>

#### F.30.4.4. 分割區感知建議 [#](#f.30.4.4.-partitionwise-advice) <a href="#f.30.4.4.-partitionwise-advice" id="f.30.4.4.-partitionwise-advice"></a>

```

PARTITIONWISE(partitionwise_item [ ... ])

where partitionwise_item is:

{ advice_target |
( advice_target [ ... ] ) }
```

套用於單一目標時，`PARTITIONWISE` 指定該資料表不應屬於任何分割區感知聯結。套用於目標清單時，`PARTITIONWISE` 指定恰好該組關係應以分割區感知的方式聯結。請注意，無論指定了什麼建議，若 `enable_partitionwise_join = off`，都不可能進行分割區感知聯結。

<a id="PGPLANADVICE-SEMIJOIN-UNIQUE"></a>

#### F.30.4.5. 半聯結唯一性建議 [#](#f.30.4.5.-semijoin-uniqueness-advice) <a href="#f.30.4.5.-semijoin-uniqueness-advice" id="f.30.4.5.-semijoin-uniqueness-advice"></a>

```

SEMIJOIN_UNIQUE(sj_unique_item [ ... ])
SEMIJOIN_NON_UNIQUE(sj_unique_item [ ... ])

where sj_unique_item is:

{ advice_target |
( advice_target [ ... ] ) }
```

規劃器有時可以選擇直接實作半聯結，或是先讓可為 null 的一側變成唯一，再執行內部聯結來實作半聯結。`SEMIJOIN_UNIQUE` 指定後一種策略，`SEMIJOIN_NON_UNIQUE` 則指定前一種策略。無論哪一種，引數都是出現在聯結可為 null 一側之下的單一關係或關係清單。

<a id="PGPLANADVICE-PARALLEL-QUERY"></a>

#### F.30.4.6. 平行查詢建議 [#](#f.30.4.6.-parallel-query-advice) <a href="#f.30.4.6.-parallel-query-advice" id="f.30.4.6.-parallel-query-advice"></a>

```

GATHER(gather_item [ ... ])
GATHER_MERGE(gather_item [ ... ])
NO_GATHER(advice_target [ ... ])

where gather_item is:

{ advice_target |
( advice_target [ ... ] ) }
```

`GATHER` 或 `GATHER_MERGE` 分別指定應將 `Gather` 或 `Gather Merge` 放在指定為目標的單一關係之上，或放在指定為目標之關係清單間的聯結之上。這表示 `GATHER(a b c)` 是要求三個不同的 `Gather` 節點，而 `GATHER((a b c))` 則是要求在三方聯結之上放置單一 `Gather` 節點。

`NO_GATHER` 指定任何目標之上都不應出現 `Gather` 或 `Gather Merge` 節點，但它只限制指定聯結問題內的規劃，上層資料表或外層子查詢層級仍可使用平行查詢。例如，`NO_GATHER(inner_example@any_1)` 排除了在 `any_1` 子查詢中使用 `Parallel Seq Scan` 存取 `inner_example` 資料表，但並不阻止規劃器將 `SubPlan any_1` 放在 `Gather` 或 `Gather Merge` 節點之下。下列計畫與 `NO_GATHER(inner_example@any_1)` 相容，但與 `NO_GATHER(outer_example)` 不相容：

```

Finalize Aggregate
  ->  Gather
        ->  Partial Aggregate
              ->  Parallel Seq Scan on outer_example
                    Filter: (something = (hashed SubPlan any_1).col1)
                    SubPlan any_1
                      ->  Seq Scan on inner_example
                            Filter: (something_else > 100)
```

以下是相反的情況，也就是與 `NO_GATHER(outer_example)` 相容、但與 `NO_GATHER(inner_example@any_1)` 不相容的計畫：

```

Aggregate
  ->  Seq Scan on outer_example
        Filter: (something = (hashed SubPlan any_1).col1)
        SubPlan any_1
          ->  Gather
                -> Parallel Seq Scan on inner_example
                     Filter: (something_else > 100)
```

同樣地，將 `NO_GATHER` 套用於個別分割區時，它會排除對該特定分割區的平行掃描，但 `Parallel Append` 節點仍可能對該分割區使用非平行掃描。若要排除這種可能，請對上層資料表而非子資料表使用 `NO_GATHER`。

<a id="PGPLANADVICE-FEEDBACK"></a>

### F.30.5. 建議回饋 [#](#f.30.5.-advice-feedback) <a href="#f.30.5.-advice-feedback" id="f.30.5.-advice-feedback"></a>

`EXPLAIN` 會以註解的形式，針對所提供的每一項建議，回饋該建議是否成功套用到查詢上。例如：

```

SET pg_plan_advice.advice = 'hash_join(f g) join_order(f g) index_scan(f no_such_index)';
EXPLAIN (COSTS OFF)
    SELECT * FROM jo_fact f
    LEFT JOIN jo_dim1 d1 ON f.dim1_id = d1.id
    LEFT JOIN jo_dim2 d2 ON f.dim2_id = d2.id
    WHERE val1 = 1 AND val2 = 1;
                            QUERY PLAN
-------------------------------------------------------------------
 Hash Join
   Hash Cond: ((d1.id = f.dim1_id) AND (d2.id = f.dim2_id))
   ->  Nested Loop
         ->  Seq Scan on jo_dim2 d2
               Filter: (val2 = 1)
         ->  Materialize
               ->  Seq Scan on jo_dim1 d1
                     Filter: (val1 = 1)
   ->  Hash
         ->  Seq Scan on jo_fact f
 Supplied Plan Advice:
   INDEX_SCAN(f no_such_index) /* matched, inapplicable, failed */
   HASH_JOIN(f) /* matched */
   HASH_JOIN(g) /* not matched */
   JOIN_ORDER(f g) /* partially matched */
```

對於此查詢，`f` 是有效的建議目標，但 `g` 不是。因此，將 `f` 放在雜湊聯結內側的要求會列為 `matched`，而將 `g` 放在雜湊聯結內側的要求則列為 `not matched`。`JOIN_ORDER` 建議標籤涉及一個有效目標與一個無效目標，因此列為 `partially matched`。請注意，`HASH_JOIN(f g)` 實際上是兩個在邏輯上各自獨立之行為的要求，因此在回饋中會被拆解為 `HASH_JOIN(f)` 與 `HASH_JOIN(g)`。相較之下，`JOIN_ORDER(f g)` 是單一要求，會原樣顯示。

建議回饋可能包含下列任何一項：

* `matched` 表示在查詢規劃期間，於可以強制執行建議的時間點，同時觀察到所有指定的建議目標。
* `partially matched` 表示在查詢規劃期間只觀察到部分（而非全部）指定的建議目標，或觀察到了所有建議目標，但並非同時觀察到。例如，如果 `JOIN_ORDER` 建議的所有目標各自都符合查詢，但提議的聯結順序不合法，就可能發生這種情況。
* `not matched` 表示在查詢規劃期間沒有觀察到任何指定的建議目標。這可能是因為建議根本不符合查詢，也可能是因為查詢的相關部分沒有被規劃，或許是因為它受一個被簡化為常數 false 的條件所限制。
* `inapplicable` 表示該建議標籤因故無法套用到建議目標上。例如，要求使用不存在的索引，或試圖對非半聯結控制半聯結唯一性時，就會發生這種情況。
* `conflicting` 表示兩項以上的建議要求了互不相容的行為。例如，如果你對同一個資料表同時建議循序掃描與索引掃描，這兩項要求都會被標示為衝突。當聯結方法建議或半聯結唯一性建議所隱含的聯結順序，與明確指定的聯結順序不相容時，也經常會發生這種情況；請參閱[第 F.30.4.3 節](#f.30.4.3.-join-method-advice "F.30.4.3. Join Method Advice")。
* `failed` 表示查詢計畫不符合該建議。這只會發生在同時顯示為 `matched` 的項目上。它經常發生在同時被標示為 `conflicting` 或 `inapplicable` 的項目上。不過，當 `pg_plan_advice` 所能判斷的範圍內建議是有效的，但規劃器無法建構出符合該建議的合法計畫時，也可能發生。須特別注意的是，`pg_plan_advice` 所執行的合理性檢查相當表面，主要著重於找出建議字串中的邏輯矛盾；只有規劃器才知道什麼實際上可行。

所有建議都應被標示為 `matched`、`partially matched` 或 `not matched` 其中恰好一項。

<a id="PGPLANADVICE-CONFIG-PARAMS"></a>

### F.30.6. 設定參數 [#](#f.30.6.-configuration-parameters) <a href="#f.30.6.-configuration-parameters" id="f.30.6.-configuration-parameters"></a>

<dl class="variablelist"><dt><span class="term">
<code class="varname">pg_plan_advice.advice</code> (<code class="type">string</code>)
     <a class="indexterm" id="id-1.11.7.40.10.2.1.1.3"></a>
</span></dt><dd><p>
<code class="varname">pg_plan_advice.advice</code> 是查詢規劃期間要使用的建議字串。
     </p></dd><dt><span class="term">
<code class="varname">pg_plan_advice.always_explain_supplied_advice</code> (<code class="type">boolean</code>)
     <a class="indexterm" id="id-1.11.7.40.10.2.2.1.3"></a>
</span></dt><dd><p>
<code class="varname">pg_plan_advice.always_explain_supplied_advice</code> 會使 <code class="literal">EXPLAIN</code> 一律顯示所提供的任何建議及相關的<a class="link" href="#f.30.5.-advice-feedback" title="F.30.5. Advice Feedback">建議回饋</a>。預設值為 <code class="literal">true</code>。若設為 <code class="literal">false</code>，則只有在使用 <code class="literal">EXPLAIN (PLAN_ADVICE)</code> 時才會顯示這些資訊。
     </p></dd><dt><span class="term">
<code class="varname">pg_plan_advice.always_store_advice_details</code> (<code class="type">boolean</code>)
     <a class="indexterm" id="id-1.11.7.40.10.2.3.1.3"></a>
</span></dt><dd><p>
<code class="varname">pg_plan_advice.always_store_advice_details</code> 讓 <code class="literal">EXPLAIN</code> 即使在使用預備查詢時，也能顯示與計畫建議相關的細節。預設值為 <code class="literal">false</code>。規劃預備查詢時，無法得知之後是否會使用 <code class="literal">EXPLAIN</code>，因此為了降低額外負擔，<code class="literal">pg_plan_advice</code> 預設不會產生計畫建議，也不會對所提供的建議產生回饋。這表示如果對預備查詢使用 <code class="literal">EXPLAIN EXECUTE</code>，將無法顯示這些資訊。將此設定改為 <code class="literal">true</code> 可以避免這個問題，但會增加額外負擔。比較好的做法或許是只在需要的工作階段中啟用此選項，而不是在全系統層級啟用。
     </p></dd><dt><span class="term">
<code class="varname">pg_plan_advice.feedback_warnings</code> (<code class="type">boolean</code>)
     <a class="indexterm" id="id-1.11.7.40.10.2.4.1.3"></a>
</span></dt><dd><p>
      設為 true 時，每當所提供的計畫建議未能成功強制執行，<code class="varname">pg_plan_advice.feedback_warnings</code> 就會發出警告。預設值為 <code class="literal">false</code>。
     </p></dd><dt><span class="term">
<code class="varname">pg_plan_advice.trace_mask</code> (<code class="type">boolean</code>)
     <a class="indexterm" id="id-1.11.7.40.10.2.5.1.3"></a>
</span></dt><dd><p>
      當 <code class="varname">pg_plan_advice.trace_mask</code> 為 <code class="literal">true</code> 時，每當 <code class="literal">pg_plan_advice</code> 因應所提供的計畫建議而變更允許的查詢計畫類型遮罩，<code class="literal">pg_plan_advice</code> 就會在查詢規劃期間輸出訊息。預設值為 <code class="literal">false</code>。此設定輸出的訊息，預期除了用於除錯此模組之外並無其他用途。
     </p></dd></dl>

<a id="PGPLANADVICE-LIMITATIONS"></a>

### F.30.7. 限制 [#](#f.30.7.-limitations) <a href="#f.30.7.-limitations" id="f.30.7.-limitations"></a>

目前無法控制規劃器在彙總方面的任何行為。這包括彙總是以排序或雜湊計算，以及是否使用[積極彙總](https://www.postgresql.org/docs/19/runtime-config-query.html#GUC-ENABLE-EAGER-AGGREGATE)或[分割區感知彙總](https://www.postgresql.org/docs/19/runtime-config-query.html#GUC-ENABLE-PARTITIONWISE-AGGREGATE)等策略。

目前同樣無法控制規劃器在 `UNION` 或 `INTERSECT` 等集合運算方面的任何行為。

如上文[運作方式](#f.30.2.-how-it-works "F.30.2. How It Works")所述，使用計畫建議只能影響規劃器從它認為可行的計畫中選擇哪一個，永遠無法強制選擇規劃器一開始就拒絕考慮的計畫。

前一段所述限制的一個後果是，使用 [GEQO](../../internals/geqo/README.md "Chapter 61. Genetic Query Optimizer") 時，計畫建議只能以機率方式發揮作用。即使存在與所提供建議相容的計畫，也無法保證其中任何一個會出現在隨機產生的候選集合中。若沒有出現，規劃器會產生一個不符合所提供建議的計畫，並將該計畫的某些部分標示為停用。如果你提供的建議只是輕微限制聯結規劃，GEQO 通常能找到符合建議的計畫；但如果你希望更大幅度地限制它，可能需要停用 GEQO 才能得到令人滿意的結果。請注意，掃描建議不受此限制影響，因為它不會限制聯結順序。

計畫建議只會在規劃查詢時參考。如果預備陳述式在不同的 `pg_plan_advice.advice` 值下重新執行，或由其他模組（例如 [pg_stash_advice](pgstashadvice.md "F.33. pg_stash_advice — store and automatically apply plan advice")）提供不同的建議，它仍可能使用先前快取的計畫。在 PL/pgSQL 區塊中重新執行陳述式時也可能發生相同情況，因為那裡的計畫同樣可能被快取。不希望重用先前快取之計畫的工作階段，可以使用 [`DISCARD PLANS`](../../reference/sql-commands/sql-discard.md "DISCARD")。

<a id="PGPLANADVICE-AUTHOR"></a>

### F.30.8. 作者 [#](#f.30.8.-author) <a href="#f.30.8.-author" id="f.30.8.-author"></a>

Robert Haas `<rhaas@postgresql.org>`

---

原文：[PostgreSQL 19.0 Documentation](https://www.postgresql.org/docs/19/pgplanadvice.html)（原文版本：19.0；核對日期：2026-12-02）
