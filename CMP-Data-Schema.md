*Reference the [CMP Data Assessment](https://github.com/sfcta/warehouse/wiki/Data-Assessment---CMP-data)*

---

SQL best practice involves separating "dimensions" from "facts".

**Dimensions** are the more stable aspects of Things: they're the nouns. So CMP segment definitions make sense as a dimension table.

**Facts** are the ledger entries in your database; like the rows in your spreadsheet or checkbook ledger. Thus the speeds and levels of service recorded on each segment will be in Fact tables.

---
## Initial Proposal: dimensions and facts

- We will need to reformat some excel tables to make a common format across all years 2001-2015.
- And then we can write SQL or Python scripts which import the data into PostGIS.

| Table type | Description|
| --- | --- |
| **Dimension** | CMP segment definitions as seen in [CMP Data Assessment](https://github.com/sfcta/warehouse/wiki/Data-Assessment---CMP-data) |
|**Fact** | Auto speed data, by year, by segment (details to be added) |
|**Fact** | Transit speed data, by year, by segment (details to be added) |


