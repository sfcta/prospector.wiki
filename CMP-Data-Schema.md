*Reference the [CMP Data Assessment](https://github.com/sfcta/warehouse/wiki/Data-Assessment---CMP-data)*

---

SQL best practice involves separating "dimensions" from "facts".

**Dimensions** are the more stable aspects of Things: they're the nouns. So CMP segment definitions make sense as a dimension table.

**Facts** are the ledger entries in your database; like the rows in your spreadsheet or checkbook ledger. Thus the speeds recorded on each segment will be in Fact tables.

