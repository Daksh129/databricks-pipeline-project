# FMCG Data Pipeline on Databricks

An end-to-end data engineering project built on Databricks (Free Edition). It ingests raw FMCG (fast-moving consumer goods) data, cleans it through a Bronze, Silver, Gold (medallion) architecture, and produces analytics-ready dimension and fact tables. A Databricks job keeps the Gold layer updated incrementally.

## Tech stack

- Databricks (notebooks, Jobs, Unity Catalog)
- Apache Spark / PySpark and Spark SQL
- Delta Lake tables
- Databricks Volumes for raw files
- GitHub for version control

## Architecture

```
Raw files (Volume)
      |
      v
  Bronze  -> raw data stored as Delta tables
      |
      v
  Silver  -> cleaned, typed, deduplicated data
      |
      v
   Gold   -> dimensions and facts ready for BI
              (customers, products, prices, orders)
```

## Data model

Gold layer (catalog: `fmcg`, schema: `gold`):

| Table | Type | Description |
|---|---|---|
| `sb_dim_customers` | Dimension | Customer details |
| `sb_dim_products` | Dimension | Product details |
| `sb_dim_gross_price` | Dimension | Product pricing |
| fact orders table | Fact | Order transactions, joined to the dimensions |

## Job: FMCG Incremental Update

A Databricks job with four tasks:

1. `dim_processing_customers`
2. `dim_processing_products`
3. `dim_processing_prices`
4. `fact_processing_orders`

The job is triggered when the Gold dimension tables are updated, and the fact task joins customer, product, and price dimensions. See `fmcg_incremental_update_job.yaml` for the exact configuration.

## Repository structure

```
.
├── README.md
├── notebooks/                          # Bronze, Silver, Gold notebooks
├── fmcg_incremental_update_job.yaml    # Exported job configuration
└── .gitignore
```

Adjust the folder names above to match your repository.

## How to run

1. Create a Databricks workspace (Free Edition works).
2. Clone this repository into a Databricks Git folder (Workspace, Create, Git folder).
3. Upload the source data files into a Volume, for example `/Volumes/workspace/default/raw_data/`.
4. Run the Bronze, Silver, and Gold notebooks in order to build the tables.
5. Create the job from `fmcg_incremental_update_job.yaml`, or recreate it manually with the four tasks above.
6. Replace `<your-email>` in the job file with your own Databricks email.

## Key concepts demonstrated

- Medallion architecture (Bronze, Silver, Gold)
- Incremental processing with Delta Lake
- Dimensional modeling (facts and dimensions)
- Job orchestration with task dependencies and table-update triggers
- Git-based workflow with Databricks Git folders

## Challenges and what I learned

- Fixing failed job runs with Repair run and reading task error messages
- Connecting to S3 from Databricks Free Edition: the external location stayed pending, so I switched to Volumes for raw data
- Add your own lessons here

## Future improvements

- Add data quality checks and tests
- Add a dashboard on the Gold tables
- Add alerts for failed runs

## Credits

Add links to any course, tutorial, or dataset you used.

## Author

Daksh Agrawal, [GitHub](https://github.com/Daksh129)
