
# DBT DataWarehouse - WideWorldImporters DWH

I used **dbt** to build a full ETL pipeline—raw replica, staging, and warehouse layers for Microsoft’s Wide World Importers sample database.

## Why this repo exists
* Learn how a `dbt_project.yml` controls models, seeds, snapshots, and tests at the project root 
* Practise incremental models so tables load only new or changed rows 
* Use seeds for static reference data and snapshots for SCD history 
* Keep credentials out of Git by replacing `profiles.yml` with a redacted `profiles-example.yml` 

## Project layout
```
root/
|-- dbt_project.yml
|-- packages.yml
|-- models/
    |-- 0_mrr/
        |-- *.sql    -- raw replicas from source
    |-- 1_stg/
        |-- *.sql    -- cleaned staging models
    |-- 2_dwh/
        |-- *.sql    -- fact & dimension models
|-- snapshots/
    |-- *.sql        -- SCD snapshots
|-- seeds/
    |-- *.csv        -- static seed data
|-- tests/  
|-- macros/
|-- docs/
    |-- sales_etl_docs.xlsx
    |-- warehouse_mart_docs.xlsx
|-- profiles-example.yml    
````

## How to run

```bash
# install dbt core (or adapter package you need)
pip install dbt-core dbt-sqlserver  

# build everything: models, tests, snapshots
dbt build
````

Key commands:

* `dbt seed` loads CSVs in `seeds/` to the warehouse 
* `dbt run` (or `dbt build`) runs the sql models
* `dbt test` runs generic and custom tests in `tests/`

## Layers in more detail

| Layer      | Purpose                                                                                             |
| ---------- | --------------------------------------------------------------------------------------------------- |
| **0\_mrr** | Straight replicas from the OLTP source; no transforms.                                              |
| **1\_stg** | Rename columns, cast types, basic filters; each staging model points to one source table.           |
| **2\_dwh** | Star schema facts and dimensions. All models here use `materialized = incremental` for daily loads. |

---
