# Sales Performance Dashboard & Power Query ETL (Power BI)

## 📊 Project Overview

Reliable executive dashboards depend on clean, repeatable data preparation before a single visual is built. In this end-to-end Business Intelligence project, multi-year raw transactional order workbooks (`2022` and `2023`) and granular product line items were extracted, profiled, cleaned, combined in **Power Query**, modeled relationally, and visualized in an interactive **Power BI** Sales Performance Dashboard.

### Key Objectives
* **Automated ETL Pipeline (Power Query):** Ingest and standardize three source Excel files (`Order2022.xlsx`, `Order2023.xlsx`, and `OrderDetails.xlsx`), enforce strict column data types, prune unnecessary fields, and filter extreme pricing anomalies.
* **Table Consolidation & Referential Integrity:** Vertically append `2022` and `2023` orders into a unified `Orders` fact table (`1,001` records) and execute an Inner Join merge with `Order Details` (`997` verified rows) to confirm zero orphan line items.
* **Relational Modeling & Dynamic DAX:** Establish a clean many-to-one (`*:1`) single-direction relationship on `SalesOrderID`, hide raw staging queries, and author dynamic DAX measures for revenue, volume, average order value, and freight.

---

## 🗂️ Repository Contents

| File | Description |
| :--- | :--- |
| `Sales_Dashboard_Project_Presentation.pdf` | 20-slide portfolio walkthrough covering all 5 stages (Load, Clean, Combine, Model, and Report) |
| `Project_ETL.pdf` | High-resolution export of the final interactive Sales Performance Dashboard |
| `Project_ETL.pbix` | Complete Power BI Desktop file containing Power Query M scripts, relationships, DAX measures, and report visuals |
| `Order2022.xlsx` | Raw `2022` sales order header dataset (`500` orders, `26` columns) |
| `Order2023.xlsx` | Raw `2023` sales order header dataset (`501` orders, `26` columns) |
| `OrderDetails.xlsx` | Raw order line-item dataset (`1,000` initial rows across `50` products) |

---

## 🔄 ETL & Data Preparation Pipeline (Power Query)

1. **Schema Standardization & Column Pruning:** Promoted headers and enforced explicit types (`Int64.Type`, `Decimal.Type`, `DateTime`) across all queries. Reduced `Order Details` from `11` columns down to `4` core analytical fields (`SalesOrderID`, `OrderQty`, `ProductID`, `UnitPrice`).
2. **Data Profiling & Outlier Remediation:** Column statistics on `UnitPrice` revealed three extreme pricing errors (`1,000,000.5`, `1,250,000`, and `1,500,000.6`) skewing the distribution. Filtered these anomalies out via a documented `Table.SelectRows` step, leaving `997` clean line items.
3. **Multi-Year Append (`Orders`):** Stacked `Order2022` (`500` rows) and `Order2023` (`501` rows) using `Table.Combine({Order2022, Order2023})` to enable seamless year-over-year slicing.
4. **Inner Join Merge (`Order Details`):** Merged `Order Details` with `Orders` on `SalesOrderID` (`JoinKind.Inner`), confirming `997 of 997` line items matched a valid order, then expanded and renamed `OrderDate`.

```powerquery
// Power Query M — Outlier Filtering & Inner Join on Order Details
#"Filtered Rows" = Table.SelectRows(#"Removed Columns", each ([UnitPrice] <> 1000000.5 and [UnitPrice] <> 1250000 and [UnitPrice] <> 1500000.6)),
#"Merged Queries" = Table.NestedJoin(#"Filtered Rows", {"SalesOrderID"}, Orders, {"SalesOrderID"}, "Orders", JoinKind.Inner),
#"Expanded Orders" = Table.ExpandTableColumn(#"Merged Queries", "Orders", {"OrderDate"}, {"Orders.OrderDate"}),
#"Renamed Columns" = Table.RenameColumns(#"Expanded Orders", {{"Orders.OrderDate", "OrderDate"}})

