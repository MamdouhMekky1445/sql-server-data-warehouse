# SQL Server Data Warehouse

A data warehouse in SQL Server with Bronze, Silver and Gold layers, built from CRM and ERP data.

I'm building this while following the Udemy course *Building a Modern Data Warehouse - Data Engineering Bootcamp*
by Baraa Khatib Salkini (Data With Baraa). Scripts are added here as I finish each part.

## Goal

Combine sales data from two source systems into one clean model that is ready for analysis.
Only the latest data is kept, not its history.

## Architecture

```mermaid
flowchart LR
    CRM[CRM<br/>3 CSV files] --> B
    ERP[ERP<br/>3 CSV files] --> B
    subgraph DW[DataWarehouse in SQL Server]
        B[Bronze<br/>raw data] --> S[Silver<br/>clean data]
        S --> G[Gold<br/>star schema]
    end
    G --> R[Analysis and reports]
```

| Layer | What it holds | Object type |
|-------|---------------|-------------|
| Bronze | Raw data, as it is in the source files | Tables |
| Silver | Cleaned and standardized data | Tables |
| Gold | `dim_customers`, `dim_products`, `fact_sales` | Views |

## Progress

| Part | Status |
|------|--------|
| 1. Setup and ETL concepts | Done (Dec 2026) |
| 2. Data architecture | Not started |
| 3. Database and schemas | Not started |
| 4. Bronze layer | Not started |
| 5. Silver layer | Not started |
| 6. Gold layer | Not started |

## Notes

- [ETL methods](docs/etl-methods.md): extraction, transformation and load methods, with examples

## Tools

SQL Server 2022, SQL Server Management Studio 20, Draw.io, Git, Notion

## Credits

The project idea, source data and course material are by
[Data With Baraa](https://github.com/DataWithBaraa/sql-data-warehouse-project), shared under the MIT License.
