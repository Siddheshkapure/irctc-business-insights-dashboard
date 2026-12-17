# irctc-business-insights-dashboard
Power BI dashboard analysing IRCTC bookings, revenue, users, occupancy, top routes and partner platforms, with BRD, data dictionary and DAX measures.

# 🚆 IRCTC Business Insights Dashboard (Power BI)

An executive Power BI dashboard that tracks **bookings, revenue, users, trains operated and occupancy** for IRCTC, with month-over-month trends, revenue split by booking type and channel, top routes and partner-platform user analysis.

![Dashboard](https://github.com/Siddheshkapure/irctc-business-insights-dashboard/blob/main/irctc-business-insights-dashboard/images/dashboard_overview.png)

## Key metrics (full-year view)
| Bookings | Revenue | Users | Trains Operated | Avg Occupancy |
|---------:|--------:|------:|----------------:|--------------:|
| ~20K | ₹53M | ~19K | 540 | 79.92 |

## Features
- 5 KPI cards with MoM % and sparklines
- Booking trend: current vs previous month
- Revenue by booking type (Reserved / Tatkal / Premium Tatkal)
- Revenue by channel (Website / App / Authorised Partners)
- Top 5 routes
- Partner-platform users tooltip (MakeMyTrip, Paytm Travel, EaseMyTrip, ConfirmTkt, RailYatri)
- Filter panel via bookmarks, key-insight callouts

![Partner tooltip](https://github.com/Siddheshkapure/irctc-business-insights-dashboard/blob/main/irctc-business-insights-dashboard/images/partner_platform_tooltip.png)

## Tech
Power BI Desktop · Power Query (M) · DAX · Data modelling (fact + date dimension)

## Repository structure
```
irctc-business-insights-dashboard/
├── README.md
├── .gitignore
├── dashboard/
│   ├── irctc_business_insights.pbit          # Power BI template
│   └── irctc_business_insights_export.pdf    # PDF export of the report
├── docs/
│   ├── BRD.md                                # Business Requirements Document
│   ├── data_dictionary.md
│   └── dax_measures.md
├── data/
│   └── README.md                             # How to get / place the dataset
└── images/
    ├── dashboard_overview.png
    └── partner_platform_tooltip.png
```

## How to use
1. Download `dashboard/irctc_business_insights.pbit`.
2. Open it in **Power BI Desktop**.
3. When asked for the data source, select your local copy of `irctc_business_insights_synthetic_data.csv` (see `data/README.md`).
4. Click **Load / Refresh**.

## Documentation
- 📄 [Business Requirements Document](https://github.com/Siddheshkapure/irctc-business-insights-dashboard/blob/main/irctc-business-insights-dashboard/docs/BRD.md)
- 🗂️ [Data dictionary](https://github.com/Siddheshkapure/irctc-business-insights-dashboard/blob/main/irctc-business-insights-dashboard/docs/data_dictionary.md)
- 🧮 [DAX measures](https://github.com/Siddheshkapure/irctc-business-insights-dashboard/blob/main/irctc-business-insights-dashboard/docs/dax_measures.md)

## Data
Synthetic dataset (28 columns, one row per booking). Not real IRCTC data.

## Author
Siddhesh Kapure · 
