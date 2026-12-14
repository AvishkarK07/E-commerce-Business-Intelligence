# E-commerce Business Intelligence | Olist

**Portfolio project | SQL + Power BI + Excel + Python-ready workflow**

> Important: the included 500-row CSV and Excel are generated synthetic practice data. They are not the official Olist dataset. Use the official Kaggle data for final portfolio findings, and clearly disclose source and methodology.

## Business objective
Build an end-to-end BI solution that monitors marketplace sales, category performance, delivery reliability, customer experience and repeat purchasing. The project is designed to answer:
1. How are delivered orders and GMV trending monthly?
2. Which product categories contribute most to GMV?
3. How reliable are delivery promises?
4. How do delivery delays relate to review scores?
5. What proportion of customers make repeat purchases?
6. Which sellers/category groups need operational attention?

## Dataset
- Official: [Olist Brazilian E-Commerce Public Dataset (Kaggle)](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)
- Included demo: `data/olist_sample_orders_synthetic.csv` (synthetic, 500 rows)
- Data dictionary and source instructions: `data/DATASET_README.md`

Download the official dataset from Kaggle in your browser (login/accept terms may be required), unzip it, and place the original CSV files in a local `data/official/` folder. Do not commit large data files if repository limits or dataset terms discourage redistribution.

## Repository structure
```text
.
├── data/
│   ├── olist_sample_orders_synthetic.csv
│   └── DATASET_README.md
├── sql/
│   ├── 01_schema.sql
│   └── 02_analysis_queries.sql
├── powerbi/
│   ├── DAX_Measures.md
│   ├── Dashboard_Blueprint.md
│   └── Olist_Theme.json
├── excel/
│   └── Ecommerce_BI_Starter.xlsx
├── docs/
│   └── Step_by_Step_Guide.md
└── README.md
```

## Recommended stack
- PostgreSQL (recommended) or MySQL 8+
- Power BI Desktop
- Excel
- Optional: Python (Pandas, Matplotlib) for EDA and QA
- Git + GitHub

## Quick start
1. Download/unzip official Olist CSVs.
2. Create PostgreSQL database `ecommerce_bi`.
3. Execute `sql/01_schema.sql`.
4. Import source CSVs into matching tables (CSV header mapping; timestamp/numeric type validation).
5. Execute `sql/02_analysis_queries.sql` and export result sets if desired.
6. Connect Power BI to PostgreSQL; load dimension/fact tables and create relationships as specified in blueprint.
7. Add DAX measures from `powerbi/DAX_Measures.md`.
8. Build pages following `powerbi/Dashboard_Blueprint.md`.
9. Validate KPIs against SQL; document definitions and caveats.
10. Add screenshots and your own findings to README; publish repo.

## KPI definitions
- **Delivered GMV** = sum of `order_items.price` for orders with status delivered. Freight is excluded. This is item sales value, not accounting revenue.
- **Delivered orders** = distinct delivered order IDs.
- **Average order value (AOV)** = delivered GMV / delivered distinct orders.
- **On-time delivery rate** = delivered orders where customer delivery timestamp <= estimated timestamp / delivered orders with both timestamps.
- **Average delivery days** = average purchase-to-customer-delivery elapsed days.
- **Repeat customer rate** = distinct customer_unique_id with >1 delivered order / distinct delivered customer_unique_id.
- **Average review score** = average review_score (review records; avoid accidental item-level duplication).
- Exclude canceled/unavailable orders from delivered sales measures; show status mix separately if needed.

## Portfolio-quality deliverables
- Data source citation and a clear data dictionary
- SQL scripts with readable comments and reusable CTEs
- Power BI report (PBIX) created locally; include screenshots in GitHub
- Excel workbook for QA/reconciliation and quick summary
- README with business questions, KPI definitions, methodology, 5–8 validated insights, limitations and next steps
- Never claim findings from the synthetic starter file as real Olist findings.

## Limitations / interpretation
The Olist dataset is historical and Brazilian marketplace data, not a live feed. GMV definitions vary; this project explicitly defines GMV as item price only. Review records can be missing and review/order joins can multiply rows if not aggregated first. Customer ID in orders is not the same as persistent unique customer ID; use `customer_unique_id` for repeat-purchase analysis.
