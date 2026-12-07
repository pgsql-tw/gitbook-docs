<a id="FUNCTIONS-SUBQUERY"></a>

## 9.25. 子查詢運算式 [#](#functions-subquery) <a href="#functions-subquery" id="functions-subquery"></a>

[9.25.1. `EXISTS`](functions-subquery.md#functions-subquery-exists)

[9.25.2. `IN`](functions-subquery.md#functions-subquery-in)

[9.25.3. `NOT IN`](functions-subquery.md#functions-subquery-notin)

[9.25.4. `ANY`/`SOME`](functions-subquery.md#functions-subquery-any-some)

[9.25.5. `ALL`](functions-subquery.md#functions-subquery-all)

[9.25.6. 單列比較](functions-subquery.md#functions-subquery-single-row-comp)

<a id="id-1.5.8.30.2"></a><a id="id-1.5.8.30.3"></a><a id="id-1.5.8.30.4"></a><a id="id-1.5.8.30.5"></a><a id="id-1.5.8.30.6"></a><a id="id-1.5.8.30.7"></a><a id="id-1.5.8.30.8"></a>

本節說明 PostgreSQL 中可用的、符合 SQL 標準的子查詢運算式。本節所記載的所有運算式形式，都會回傳布林（true／false）結果。

<a id="FUNCTIONS-SUBQUERY-EXISTS"></a>

### 9.25.1. `EXISTS` [#](#functions-subquery-exists) <a href="#functions-subquery-exists" id="functions-subquery-exists"></a>

```

EXISTS (subquery)
```

`EXISTS` 的引數是任意的 `SELECT` 陳述式，也就是*子查詢*（subquery）。系統會評估子查詢，以判斷它是否回傳任何資料列。如果它至少回傳一筆資料列，`EXISTS` 的結果就是「true」；如果子查詢沒有回傳任何資料列，`EXISTS` 的結果就是「false」。

子查詢可以參照外圍查詢的變數，在子查詢的每一次評估中，這些變數都會作為常數。

子查詢通常只會執行到足以判斷是否至少回傳一筆資料列為止，而不會一路執行到完成。撰寫具有副作用（例如呼叫序列函式）的子查詢是不明智的；副作用是否會發生可能無法預測。

由於結果只取決於是否回傳任何資料列，而不取決於這些資料列的內容，因此子查詢的輸出清單通常並不重要。一種常見的撰寫慣例，是將所有 `EXISTS` 測試寫成 `EXISTS(SELECT * FROM ... WHERE ...)` 的形式；另一種常見的慣例是寫成 `EXISTS(SELECT 1 FROM ... WHERE ...)` 或其他虛設常數。這些慣例在 PostgreSQL 中實際上是等價的，當子查詢的輸出清單不會影響回傳的資料列數時，PostgreSQL 會完全省略對它的求值。（無法省略的一個例子，是包含集合回傳函式的輸出清單，因為該函式可能回傳零筆資料列。）

這個簡單的範例類似於在 `col2` 上的內部聯結，但即使有好幾筆相符的 `tab2` 資料列，它對每一筆 `tab1` 資料列最多也只會產生一筆輸出資料列：

```

SELECT col1
FROM tab1
WHERE EXISTS (SELECT 1 FROM tab2 WHERE col2 = tab1.col2);
```

<a id="FUNCTIONS-SUBQUERY-IN"></a>

### 9.25.2. `IN` [#](#functions-subquery-in) <a href="#functions-subquery-in" id="functions-subquery-in"></a>

```

expression IN (subquery)
```

右側是一個加上括號的子查詢，它必須正好回傳一個欄位。左側運算式會被評估，並與子查詢結果的每一筆資料列比較。如果找到任何相等的子查詢資料列，`IN` 的結果就是「true」。如果沒有找到相等的資料列（包括子查詢沒有回傳任何資料列的情況），結果就是「false」。

請注意，如果左側運算式產生 null，或者右側沒有相等的值且至少有一筆右側資料列產生 null，`IN` 結構的結果就會是 null，而不是 false。這符合 SQL 對 null 值進行布林組合的一般規則。

與 `EXISTS` 一樣，假設子查詢會被完整地評估是不明智的。

```

row_constructor IN (subquery)
```

這種形式的 `IN` 的左側是一個資料列建構子，如[第 4.2.13 節](../sql-syntax/sql-expressions.md#sql-syntax-row-constructors)所述。右側是一個加上括號的子查詢，它回傳的欄位數必須與左側資料列中的運算式數量完全相同。左側的運算式會被評估，並逐列與子查詢結果的每一筆資料列比較。如果找到任何相等的子查詢資料列，`IN` 的結果就是「true」。如果沒有找到相等的資料列（包括子查詢沒有回傳任何資料列的情況），結果就是「false」。

和平常一樣，資料列中的 null 值會依照 SQL 布林運算式的一般規則組合。如果兩筆資料列所有對應的成員都非 null 且相等，它們就被視為相等；如果有任何對應的成員非 null 且不相等，它們就不相等；否則該資料列比較的結果是未知（null）。如果所有逐列的結果都是不相等或 null，且至少有一個 null，那麼 `IN` 的結果就是 null。

<a id="FUNCTIONS-SUBQUERY-NOTIN"></a>

### 9.25.3. `NOT IN` [#](#functions-subquery-notin) <a href="#functions-subquery-notin" id="functions-subquery-notin"></a>

```

expression NOT IN (subquery)
```

右側是一個加上括號的子查詢，它必須正好回傳一個欄位。左側運算式會被評估，並與子查詢結果的每一筆資料列比較。如果只找到不相等的子查詢資料列（包括子查詢沒有回傳任何資料列的情況），`NOT IN` 的結果就是「true」。如果找到任何相等的資料列，結果就是「false」。

請注意，如果左側運算式產生 null，或者右側沒有相等的值且至少有一筆右側資料列產生 null，`NOT IN` 結構的結果就會是 null，而不是 true。這符合 SQL 對 null 值進行布林組合的一般規則。

與 `EXISTS` 一樣，假設子查詢會被完整地評估是不明智的。

```

row_constructor NOT IN (subquery)
```

這種形式的 `NOT IN` 的左側是一個資料列建構子，如[第 4.2.13 節](../sql-syntax/sql-expressions.md#sql-syntax-row-constructors)所述。右側是一個加上括號的子查詢，它回傳的欄位數必須與左側資料列中的運算式數量完全相同。左側的運算式會被評估，並逐列與子查詢結果的每一筆資料列比較。如果只找到不相等的子查詢資料列（包括子查詢沒有回傳任何資料列的情況），`NOT IN` 的結果就是「true」。如果找到任何相等的資料列，結果就是「false」。

和平常一樣，資料列中的 null 值會依照 SQL 布林運算式的一般規則組合。如果兩筆資料列所有對應的成員都非 null 且相等，它們就被視為相等；如果有任何對應的成員非 null 且不相等，它們就不相等；否則該資料列比較的結果是未知（null）。如果所有逐列的結果都是不相等或 null，且至少有一個 null，那麼 `NOT IN` 的結果就是 null。

<a id="FUNCTIONS-SUBQUERY-ANY-SOME"></a>

### 9.25.4. `ANY`/`SOME` [#](#functions-subquery-any-some) <a href="#functions-subquery-any-some" id="functions-subquery-any-some"></a>

```

expression operator ANY (subquery)
expression operator SOME (subquery)
```

右側是一個加上括號的子查詢，它必須正好回傳一個欄位。左側運算式會被評估，並使用給定的 *`operator`* 與子查詢結果的每一筆資料列比較，而該運算子必須產生布林結果。如果得到任何 true 結果，`ANY` 的結果就是「true」。如果沒有找到任何 true 結果（包括子查詢沒有回傳任何資料列的情況），結果就是「false」。

`SOME` 是 `ANY` 的同義詞。`IN` 等價於 `= ANY`。

請注意，如果沒有任何成功的比較，而且至少有一筆右側資料列使運算子的結果為 null，`ANY` 結構的結果就會是 null，而不是 false。這符合 SQL 對 null 值進行布林組合的一般規則。

與 `EXISTS` 一樣，假設子查詢會被完整地評估是不明智的。

```

row_constructor operator ANY (subquery)
row_constructor operator SOME (subquery)
```

這種形式的 `ANY` 的左側是一個資料列建構子，如[第 4.2.13 節](../sql-syntax/sql-expressions.md#sql-syntax-row-constructors)所述。右側是一個加上括號的子查詢，它回傳的欄位數必須與左側資料列中的運算式數量完全相同。左側的運算式會被評估，並使用給定的 *`operator`* 逐列與子查詢結果的每一筆資料列比較。如果比較對任何一筆子查詢資料列回傳 true，`ANY` 的結果就是「true」。如果比較對每一筆子查詢資料列都回傳 false（包括子查詢沒有回傳任何資料列的情況），結果就是「false」。如果與子查詢資料列的比較都沒有回傳 true，而且至少有一次比較回傳 NULL，結果就是 NULL。

關於資料列建構子比較之意義的細節，請參閱[第 9.26.5 節](functions-comparisons.md#row-wise-comparison)。

<a id="FUNCTIONS-SUBQUERY-ALL"></a>

### 9.25.5. `ALL` [#](#functions-subquery-all) <a href="#functions-subquery-all" id="functions-subquery-all"></a>

```

expression operator ALL (subquery)
```

右側是一個加上括號的子查詢，它必須正好回傳一個欄位。左側運算式會被評估，並使用給定的 *`operator`* 與子查詢結果的每一筆資料列比較，而該運算子必須產生布林結果。如果所有資料列都產生 true（包括子查詢沒有回傳任何資料列的情況），`ALL` 的結果就是「true」。如果發現任何 false 結果，結果就是「false」。如果與子查詢資料列的比較都沒有回傳 false，而且至少有一次比較回傳 NULL，結果就是 NULL。

`NOT IN` 等價於 `<> ALL`。

與 `EXISTS` 一樣，假設子查詢會被完整地評估是不明智的。

```

row_constructor operator ALL (subquery)
```

這種形式的 `ALL` 的左側是一個資料列建構子，如[第 4.2.13 節](../sql-syntax/sql-expressions.md#sql-syntax-row-constructors)所述。右側是一個加上括號的子查詢，它回傳的欄位數必須與左側資料列中的運算式數量完全相同。左側的運算式會被評估，並使用給定的 *`operator`* 逐列與子查詢結果的每一筆資料列比較。如果比較對所有子查詢資料列都回傳 true（包括子查詢沒有回傳任何資料列的情況），`ALL` 的結果就是「true」。如果比較對任何一筆子查詢資料列回傳 false，結果就是「false」。如果與子查詢資料列的比較都沒有回傳 false，而且至少有一次比較回傳 NULL，結果就是 NULL。

關於資料列建構子比較之意義的細節，請參閱[第 9.26.5 節](functions-comparisons.md#row-wise-comparison)。

<a id="FUNCTIONS-SUBQUERY-SINGLE-ROW-COMP"></a>

### 9.25.6. 單列比較 [#](#functions-subquery-single-row-comp) <a href="#functions-subquery-single-row-comp" id="functions-subquery-single-row-comp"></a>

<a id="id-1.5.8.30.15.2"></a>

```

row_constructor operator (subquery)
```

左側是一個資料列建構子，如[第 4.2.13 節](../sql-syntax/sql-expressions.md#sql-syntax-row-constructors)所述。右側是一個加上括號的子查詢，它回傳的欄位數必須與左側資料列中的運算式數量完全相同。此外，子查詢回傳的資料列不能超過一筆。（如果它回傳零筆資料列，結果就視為 null。）左側會被評估，並逐列與子查詢的單一結果資料列比較。

關於資料列建構子比較之意義的細節，請參閱[第 9.26.5 節](functions-comparisons.md#row-wise-comparison)。

---

原文：[PostgreSQL 19.0 Documentation](https://www.postgresql.org/docs/19/functions-subquery.html)（原文版本：19.0；核對日期：2026-12-07）
