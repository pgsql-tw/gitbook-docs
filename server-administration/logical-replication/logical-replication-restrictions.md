<a id="LOGICAL-REPLICATION-RESTRICTIONS"></a>

## 29.9. 限制 [#](#logical-replication-restrictions) <a href="#logical-replication-restrictions" id="logical-replication-restrictions"></a>

邏輯複寫目前有以下限制或尚未提供的功能。這些項目未來版本可能會加以改善。

* 資料庫綱要與 DDL 指令不會被複寫。初始綱要可以使用
  `pg_dump --schema-only` 手動複製。後續的綱要變更
  則需要手動保持同步。（不過請注意，兩端的綱要並不需要
  完全相同。）當即時運作中的資料庫綱要定義發生變更時，
  邏輯複寫仍能穩健運作：當發布端的綱要變更，而複寫的資料
  開始送達訂閱端，但卻無法對應到資料表綱要時，複寫會持續
  出現錯誤，直到綱要更新為止。在許多情況下，只要先對
  訂閱端套用新增式的綱要變更，就能避免這種間歇性的錯誤。
* 序列的增量變更不會被複寫。雖然由序列支援的 serial 或 identity
  欄位中的資料會隨著資料表一起被複寫，但序列本身不會複寫持續發生的變更。
  在訂閱端，序列會保留它最後一次從發布端同步得到的值。如果訂閱端是作為唯讀資料庫使用，
  這通常不會造成問題。但如果打算將訂閱端資料庫用於某種
  切換或容錯移轉情境，那麼序列就需要被更新到最新的值，
  可以透過執行 [`ALTER SUBSCRIPTION ... REFRESH SEQUENCES`](https://www.postgresql.org/docs/19/sql-altersubscription.html#SQL-ALTERSUBSCRIPTION-PARAMS-REFRESH-SEQUENCES)、從發布端複製目前的資料（或許可使用
  `pg_dump`），或是從資料表本身判斷出一個
  足夠高的值來達成。請注意，[`ALTER SUBSCRIPTION ... REFRESH SEQUENCES`](https://www.postgresql.org/docs/19/sql-altersubscription.html#SQL-ALTERSUBSCRIPTION-PARAMS-REFRESH-SEQUENCES) 只會重新同步訂閱已經知道的序列（見[第 29.7 節](logical-replication-sequences.md)）；特別是，它要求發布端執行 PostgreSQL 19 或更新的版本。在依賴它為切換或容錯移轉做準備之前，請先確認發布端的版本支援序列複寫，且所需的序列已為訂閱所知。
* 系統支援複寫 `TRUNCATE` 指令，但在截斷以
  外鍵相連的資料表群組時，必須格外小心。在複寫截斷動作時，
  訂閱端會截斷發布端上被截斷的同一個資料表群組，
  無論這個群組是明確指定的，還是透過 `CASCADE`
  隱含收集而來，但會排除不屬於該訂閱的資料表。如果所有受
  影響的資料表都屬於同一個訂閱，這樣就能正確運作。但如果
  訂閱端上要被截斷的某些資料表，與不屬於同一個（或任何）
  訂閱的資料表之間存在外鍵連結，那麼在訂閱端套用截斷動作
  就會失敗。
* 大型物件（見[第 33 章](../../client-interfaces/largeobjects/README.md)）不會被複寫。
  除了將資料存放在一般資料表中之外，沒有其他變通方法。
* 複寫僅支援資料表，包括分區資料表。若嘗試複寫其他類型的
  關聯，例如檢視表、實體化檢視表或外部資料表，則會導致錯誤。
* 在分區資料表之間進行複寫時，實際的複寫預設是從發布端的
  葉分區發起，因此發布端的分區，也必須以有效目標資料表的
  形式存在於訂閱端。（它們可以本身就是葉分區，也可以進一步
  被再分區，甚至可以是獨立的資料表。）發布也可以指定改為
  依照分區根資料表的識別與綱要來複寫異動，而不是依照實際
  發生異動的個別葉分區（詳見 `CREATE PUBLICATION` 的
  [`publish_via_partition_root`](../../reference/sql-commands/sql-createpublication-parameters.md#sql-createpublication-params-with-publish-via-partition-root)
  參數）。
* 在已發布的資料表上使用
  [`REPLICA IDENTITY FULL`](../../reference/sql-commands/sql-altertable-replica-identity.md#sql-altertable-replica-identity-full)
  時，必須注意一點：如果資料表中含有沒有 B-tree 或 Hash
  預設運算子類別的資料型別（例如 point 或 box）的屬性，
  則 `UPDATE` 與 `DELETE` 操作將無法套用到
  訂閱端。不過，只要確保該資料表已定義主鍵或複寫識別，
  就能克服這項限制。

---

原文：[PostgreSQL 19.0 Documentation](https://www.postgresql.org/docs/19/logical-replication-restrictions.html)（原文版本：19.0；核對日期：2026-12-06）
