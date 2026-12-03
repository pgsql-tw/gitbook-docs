<a id="DDL-TEMPORAL-TABLES"></a>

# 5.7. 時態資料表 [#](#id-5.7.-temporal-tables) <a href="#id-5.7.-temporal-tables" id="id-5.7.-temporal-tables"></a>

<dl class="toc"><dt><span class="sect2"><a href="#id-5.7.1.-application-time">5.7.1. 應用程式時間</a></span></dt><dt><span class="sect2"><a href="#id-5.7.2.-system-time">5.7.2. 系統時間</a></span></dt></dl>

<a id="id-1.5.4.9.2"></a>

*時態資料表*（temporal table）讓使用者追蹤不同維度的歷史。*應用程式時間*（application time）追蹤現實世界中某個事物的歷史，*系統時間*（system time）則追蹤資料庫本身的歷史。（兩者皆有的資料庫也稱為*雙時態*（bitemporal）資料庫。）本節說明如何在時態資料表中表達及管理這類歷史。

<a id="DDL-APPLICATION-TIME"></a>

### 5.7.1. 應用程式時間 [#](#id-5.7.1.-application-time) <a href="#id-5.7.1.-application-time" id="id-5.7.1.-application-time"></a>

<a id="id-1.5.4.9.4.2"></a>

*應用程式時間*是指資料表所描述之實體的歷史。在典型的非時態資料表中，每個實體只有一列。在時態資料表中，一個實體可以有多列，只要這些列描述的是其歷史中互不重疊的時段即可。應用程式時間要求每一列都有開始時間與結束時間，用來表示該列適用的時間。

下列 SQL 建立一個可以儲存應用程式時間的時態資料表：

```

CREATE TABLE products (
    product_no integer,
    price numeric,
    valid_at daterange
);
```

時態資料表中的記錄可以想像成位於一條時間軸上，如[圖 5.1](https://www.postgresql.org/docs/19/ddl-temporal-tables.html#TEMPORAL-ENTITIES-FIGURE "Figure 5.1. Application Time Example")所示。這裡顯示了描述兩項產品的三筆記錄。每筆記錄都是一個具有三個屬性的元組：產品編號、價格及應用程式時間。因此，產品 5 從 2020 年 1 月 1 日起首次以 5.00 的價格提供，之後從 2022 年 1 月 1 日起變為 8.00。它的第二筆記錄沒有指定結束時間，表示該記錄無限期成立，也就是適用於未來的所有時間。最後一筆記錄顯示產品 6 於 2021 年 1 月 1 日以 9.00 推出，之後於 2024 年 1 月 1 日停售。

<a id="TEMPORAL-ENTITIES-FIGURE"></a>

**圖 5.1. 應用程式時間範例**

<figure><img src="../../.gitbook/assets/temporal-entities.svg" alt="圖 5.1. 應用程式時間範例：時間軸（2020 至 2024 年）上的三筆 products 記錄。產品 5 有兩筆：2020 年 1 月 1 日至 2022 年 1 月 1 日價格 5.00，2022 年 1 月 1 日起價格 8.00 且無結束時間；產品 6 於 2021 年 1 月 1 日至 2024 年 1 月 1 日價格 9.00。"><figcaption></figcaption></figure>

在資料表中，這些記錄會是：

```

 product_no | price |        valid_at
------------+-------+-------------------------
          5 |  5.00 | [2020-01-01,2022-01-01)
          5 |  8.00 | [2022-01-01,)
          6 |  9.00 | [2021-01-01,2024-01-01)
```

我們以範圍型別的表示法來顯示應用程式時間，因為它儲存在單一欄位中（範圍或多重範圍）。範圍包含其起點但不包含終點。如此一來，兩個相鄰的範圍便能涵蓋所有時間點而不重疊。關於範圍型別的更多資訊，請參閱[第 8.17 節](../datatype/rangetypes.md "8.17. Range Types")。

原則上，具有應用程式時間範圍／多重範圍的資料表，等同於儲存應用程式時間「時刻」的資料表：每秒、每毫秒、每奈秒，或任何可用的最細粒度各有一筆。但這樣的資料表會包含過多的資料列，因此範圍／多重範圍提供了一種最佳化，以精簡的形式表示相同的資訊。此外，對於典型的時態操作，範圍與多重範圍提供了更方便的介面；在這類操作中，記錄的變更頻率夠低，使得各個獨立的「版本」會維持相當長的一段時間。

<a id="DDL-APPLICATION-TIME-PRIMARY-KEYS"></a>

#### 5.7.1.1. 時態主鍵與唯一限制條件 [#](#id-5.7.1.1.-temporal-primary-keys-and-unique-constraints) <a href="#id-5.7.1.1.-temporal-primary-keys-and-unique-constraints" id="id-5.7.1.1.-temporal-primary-keys-and-unique-constraints"></a>

具有應用程式時間的資料表，其實體唯一性的概念與非時態資料表不同。時態實體的唯一性可以透過時態主鍵來強制。一般主鍵至少有一個欄位，所有欄位都是 `NOT NULL`，且所有欄位的組合值是唯一的。時態主鍵同樣至少有一個這樣的欄位，但另外還有一個最後的欄位，其型別為範圍型別或多重範圍型別，用來表示該列適用的時間。鍵的一般部分在任何時間點都必須是唯一的，但如果非唯一的資料列其應用程式時間互不重疊，則允許存在。

建立時態主鍵的語法如下：

```

CREATE TABLE products (
    product_no integer,
    price numeric,
    valid_at daterange,
    PRIMARY KEY (product_no, valid_at WITHOUT OVERLAPS)
);
```

在此範例中，`product_no` 是鍵的非時態部分，`valid_at` 則是包含應用程式時間的範圍欄位。

`WITHOUT OVERLAPS` 欄位隱含為 `NOT NULL`（與鍵的其他部分相同）。此外，它不能包含空的值，也就是 `'empty'` 範圍或 `{}` 多重範圍。空的應用程式時間沒有任何意義。

也可以建立不是主鍵的時態唯一限制條件。語法類似：

```

CREATE TABLE products (
    product_no integer,
    price numeric,
    valid_at daterange,
    UNIQUE (product_no, valid_at WITHOUT OVERLAPS)
);
```

時態唯一限制條件同樣禁止其應用程式時間為空的範圍／多重範圍，但該欄位允許為 null（與唯一限制條件的其他欄位相同）。

時態主鍵與唯一限制條件是以 GiST 索引（請參閱[第 65.2 節](../../internals/indextypes/gist.md "65.2. GiST Indexes")）而非 B-Tree 索引作為支撐。實務上，建立時態主鍵或限制條件需要安裝 [btree_gist](../../appendixes/contrib/btree-gist.md "F.8. btree_gist — GiST operator classes with B-tree behavior") 擴充功能，讓資料庫具備用於鍵之非時態部分的 GiST 運算子類別。

時態主鍵與唯一限制條件的行為與排除限制條件（請參閱[第 5.5.6 節](https://www.postgresql.org/docs/19/ddl-constraints.html#DDL-CONSTRAINTS-EXCLUSION "5.5.6. Exclusion Constraints")）相同：鍵的每個一般部分以相等比較，應用程式時間則以重疊比較，例如 `EXCLUDE USING gist (id WITH =, valid_at WITH &&)`。唯一的差別是它們還禁止空的應用程式時間。

<a id="DDL-APPLICATION-TIME-FOREIGN-KEYS"></a>

#### 5.7.1.2. 時態外鍵 [#](#id-5.7.1.2.-temporal-foreign-keys) <a href="#id-5.7.1.2.-temporal-foreign-keys" id="id-5.7.1.2.-temporal-foreign-keys"></a>

時態外鍵是從一個應用程式時間資料表到另一個應用程式時間資料表的參照。正如非時態參照要求被參照的鍵存在，時態參照也要求被參照的鍵存在，但必須（至少）在該參照存在的整段歷史期間都存在。因此，如果 `products` 資料表被 `variants` 資料表參照，而產品 5 的某個款式其應用程式時間為 `[2020-01-01,2026-01-01)`，那麼產品 5 必須在整段期間內都存在。

我們可以用下列結構建立 `variants` 資料表（暫時還不含外鍵）：

```

CREATE TABLE variants (
  id         integer,
  product_no integer,
  name       text,
  valid_at   daterange,
  PRIMARY KEY (id, valid_at WITHOUT OVERLAPS)
);
```

我們依照最佳實務加入了時態主鍵，但外鍵並不嚴格要求這一點。

[圖 5.2](https://www.postgresql.org/docs/19/ddl-temporal-tables.html#TEMPORAL-REFERENCES-FIGURE "Figure 5.2. Temporal Foreign Key Example")在同一條時間軸上標出產品 5（綠色）以及參照它的兩個款式（黃色）。款式 8（Medium）先推出，接著是款式 9（XXL）。兩者都滿足外鍵限制條件，因為被參照的產品在它們的整段歷史中都存在。

<a id="TEMPORAL-REFERENCES-FIGURE"></a>

**圖 5.2. 時態外鍵範例**

<figure><img src="../../.gitbook/assets/temporal-references.svg" alt="圖 5.2. 時態外鍵範例：時間軸（2020 至 2024 年）上以綠色表示產品 5 的兩筆 products 記錄（2020 年 1 月 1 日至 2022 年 1 月 1 日價格 5.00；2022 年 1 月 1 日起價格 8.00），以黃色表示參照它的兩個 variants：款式 8（Medium，2021 年 1 月 1 日至 2023 年 6 月 1 日）與款式 9（XXL，2022 年 3 月 1 日至 2024 年 6 月 1 日），兩者的期間都落在產品 5 的歷史之內。"><figcaption></figcaption></figure>

在資料表中，這些記錄會是：

```

 id | product_no |  name  |        valid_at
----+------------+--------+-------------------------
  8 |          5 | Medium | [2021-01-01,2023-06-01)
  9 |          5 | XXL    | [2022-03-01,2024-06-01)
```

請注意，時態參照不一定要由被參照資料表中的單一資料列來滿足。產品 5 在款式 8 的歷史中途改過價格，但參照仍然有效。系統會以所有相符資料列的組合，檢驗被參照的歷史是否涵蓋參照端的資料列。

為我們的資料表加入時態外鍵的語法如下：

```

CREATE TABLE variants (
  id         integer,
  product_no integer,
  name       text,
  valid_at   daterange,
  PRIMARY KEY (id, valid_at WITHOUT OVERLAPS),
  FOREIGN KEY (product_no, PERIOD valid_at) REFERENCES products (product_no, PERIOD valid_at)
);
```

請注意，參照資料表與被參照資料表中的應用程式時間欄位，都必須使用關鍵字 `PERIOD`。

被參照資料表上必須存在與被參照欄位相符的時態主鍵或唯一限制條件。

PostgreSQL 支援動作為 `NO ACTION` 的時態外鍵，但不支援 `RESTRICT`、`CASCADE`、`SET NULL` 或 `SET DEFAULT`。

<a id="DDL-SYSTEM-TIME"></a>

### 5.7.2. 系統時間 [#](#id-5.7.2.-system-time) <a href="#id-5.7.2.-system-time" id="id-5.7.2.-system-time"></a>

<a id="id-1.5.4.9.5.2"></a>

*系統時間*是指資料庫資料表的歷史，而不是其所描述之實體的歷史。它記錄每一列何時被插入、更新或刪除。

PostgreSQL 目前不支援系統時間，但可以使用觸發程序模擬，也有外部擴充功能提供這類功能。

---

原文：[PostgreSQL 19.0 Documentation](https://www.postgresql.org/docs/19/ddl-temporal-tables.html)（原文版本：19.0；核對日期：2026-12-02）
