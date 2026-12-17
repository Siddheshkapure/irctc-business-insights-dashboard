# Data

The dashboard is built on a single flat file:

`irctc_business_insights_synthetic_data.csv` (28 columns, one row per booking)

The dataset is **synthetic** and is not committed to this repo (see `.gitignore`).

To reproduce the report:
1. Place the CSV in this folder.
2. Open `dashboard/irctc_business_insights.pbit` in Power BI Desktop.
3. When prompted, point the source to your local CSV path (the template was authored against a hard-coded local path).

See `docs/data_dictionary.md` for the full column list.
