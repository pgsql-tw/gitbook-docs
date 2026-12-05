<a id="XFUNC-OPTIMIZATION"></a>
## 36.11. 函式最佳化資訊 [#](#xfunc-optimization) <a href="#xfunc-optimization" id="xfunc-optimization"></a>

<a id="id-1.8.3.14.2"></a>

在預設情況下，函式只是一個資料庫系統對其行為所知甚少的「黑箱」。然而，這也意味著使用該函式的查詢，其執行效率可能遠低於原本可以達到的程度。您可以提供額外的資訊，協助規劃器最佳化函式呼叫。

一些基本事實可以透過 [`CREATE FUNCTION`](../../reference/sql-commands/sql-createfunction.md) 命令中提供的宣告式標註來提供。其中最重要的是函式的[揮發性
類別](xfunc-volatility.md)（`IMMUTABLE`、`STABLE`
或 `VOLATILE`）；在定義函式時，應務必謹慎正確地指定此項屬性。
若您希望在平行化查詢中使用該函式，也必須指定其平行安全性
屬性（`PARALLEL
UNSAFE`、`PARALLEL RESTRICTED` 或
`PARALLEL SAFE`）。
指定函式估計的執行成本，以及／或傳回集合函式估計傳回的資料列數，也可能有所幫助。不過，以宣告方式指定這兩項事實，只能指定一個常數值，這往往並不足夠。

您也可以為某個 SQL 可呼叫函式或彙總函式（稱為其*目標函式*）附加一個*規劃器支援函式*，藉此提供關於該目標函式、但過於複雜而無法以宣告方式表達的資訊。規劃器支援函式必須以 C 撰寫（儘管其目標函式不一定要以 C 撰寫），因此這是一項相對少數人會使用的進階功能。

規劃器支援函式的 SQL 簽章必須為

```

supportfn(internal) returns internal
```

在建立目標函式時，透過指定 `SUPPORT` 子句，即可將此支援函式附加至該目標函式。

關於規劃器支援函式 API 的詳情，可在 PostgreSQL 原始碼中的
`src/include/nodes/supportnodes.h` 檔案中找到。此處我們僅
概略介紹規劃器支援函式可以執行的動作。
支援函式可能收到的請求種類本身是可擴充的，
因此未來版本中可能會支援更多功能。

某些函式呼叫可以根據該函式特有的屬性，在規劃期間加以簡化。舉例來說，
`int4mul(n, 1)` 可以簡化為
單純的 `n`。這類轉換可以透過規劃器支援函式來執行，
方式是讓它實作 `SupportRequestSimplify` 請求類型。
針對查詢剖析樹中每一處出現的目標函式，都會呼叫該支援函式。若它發現該特定
呼叫可以簡化為其他形式，便可以建立並傳回代表該運算式的剖析樹。這對於以該函式為基礎的運算子也同樣自動適用——在
剛才的範例中，`n * 1` 也會被簡化為
`n`。
（但請注意這只是一個範例；這項特定的
最佳化，標準 PostgreSQL 實際上並未
執行。）
我們不保證 PostgreSQL 在支援函式可以簡化的情況下，絕對不會
呼叫目標函式。請確保簡化後的運算式，與實際執行目標函式的結果嚴格等價。

`SupportRequestSimplify` 不會用於[回傳集合的函式](https://www.postgresql.org/docs/19/queries-table-expressions.html#QUERIES-TABLEFUNCTIONS)。支援函式可以改為實作 `SupportRequestInlineInFrom` 請求，以展開出現在查詢 `FROM` 子句中的函式呼叫。（不回傳集合的函式也可以支援這個請求，不過通常 `SupportRequestSimplify` 就足夠了。）對於這種請求類型，成功的結果必須是一個 `SELECT` 查詢樹（Query tree），它會取代該 `FROM` 項目，如同原本寫的是一個子查詢。這個查詢樹必須呈現經過剖析分析與重寫處理後的樣子。確保這一點的方法之一，是先建立 SQL 字串，再將其交給 `pg_parse_query` 與 `pg_analyze_and_rewrite` 或相關函式處理。查詢樹中可以出現 `PARAM_EXTERN` `Param` 節點來代表函式的引數；它們會被替換為實際的引數運算式。與 `SupportRequestSimplify` 相同，支援函式必須負責確保取代後的查詢樹與正常執行目標函式的結果等價。

彙總函式呼叫也可以在規劃期間加以簡化。舉例來說，當已知 *`x`* 不會是 null 時，`COUNT(x)` 可以替換為 `COUNT(*)`。這可以透過實作 `SupportRequestSimplifyAggref` 請求類型的支援函式來完成。針對查詢剖析樹中每一處出現的目標彙總函式，都會呼叫該支援函式。若它發現該特定呼叫可以被替換，便可以建立並傳回一個新節點（通常是另一個彙總函式呼叫），且不修改傳入的節點。與 `SupportRequestSimplify` 相同，支援函式必須負責確保替換結果與正常執行目標彙總函式的結果等價。

對於傳回 `boolean` 的目標函式，估計 `WHERE` 子句使用該
函式時會選出的資料列比例，通常會很有幫助。這可以透過實作
`SupportRequestSelectivity` 請求類型的支援函式來完成。

若目標函式的執行時間高度取決於其輸入，
提供非常數的成本估計值可能會很有幫助。
這可以透過實作 `SupportRequestCost` 請求類型的支援函式來完成。

對於傳回集合的目標函式，提供
非常數的傳回資料列數估計值，通常會很有幫助。
這可以透過實作 `SupportRequestRows` 請求類型的支援函式來完成。

對於傳回 `boolean` 的目標函式，或許可以將出現在
`WHERE` 中的函式呼叫，轉換為可用索引的運算子條件式（一個或多個）。轉換後的條件式，可能與該函式的條件完全等價，也可能稍弱一些（也就是說，它們可能會接受一些該函式條件所不接受的值）。在後者的情況下，該索引條件稱為
*有損（lossy）*；它仍然可以用來掃描索引，
但仍必須針對索引所傳回的每一列執行該函式呼叫，以確認該列是否真的通過
`WHERE` 條件。若要建立這類條件式，支援函式必須實作
`SupportRequestIndexCondition` 請求類型。

---

原文：[PostgreSQL 19.0 Documentation](https://www.postgresql.org/docs/19/xfunc-optimization.html)（原文版本：19.0；核對日期：2026-12-05）
