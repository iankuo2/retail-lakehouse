# retail-lakehouse
Databricks project that turn messy source files ( 4 CSV files attached: loyalty_members.csv, product catalog.csv, store_locations.csv, and store_receipts.csv) into clean, governed tables:
1. Generate or download realistic retail tables: store receipts, product catalog, store locations, and loyalty member sign-ups (mimicking a points program like More Rewards).
2. Load the raw CSV or JSON files into a Bronze layer (bronze_ingest.ipynb)as Delta Lake tables, preserving original columns so you can inspect bad records and handle schema changes.
3. Clean duplicates, standardize dates and prices, and apply data-quality expectations (such as flagging or dropping null member IDs) to create a Silver layer (silver_clean.ipynb).
4. Model a Gold layer (gold_star_schema.ipynb) as a star schema (one sales fact table linked to store, product, date, and loyalty-member dimension tables) with automatic liquid clustering enabled.
5. Automate the steps as a scheduled Lakeflow Job with retries and run-history checks, then put permissions in Unity Catalog (GRANT / REVOKE, plus row filters or column masks for member contact fields).
6. Connect Power BI to the Gold tables to build a dashboard tracking repeat-visit rate, basket size with vs. without loyalty points, and category trends. Publish the code, architecture diagram, and screenshots in a clean GitHub repository
