# Business Requirements Document (BRD)
## IRCTC Business Insights Dashboard (Power BI)

| | |
|---|---|
| **Project** | IRCTC Business Insights – Track Performance. Drive Growth. Deliver Excellence. |
| **Document version** | 1.0 |
| **Date** | 18 December 2026 |
| **Author** | Siddhesh Kapure |
| **Tool** | Microsoft Power BI Desktop (PBIR report format, Fluent 2 base theme) |
| **Status** | Draft for review |

---

## 1. Executive Summary
IRCTC operates one of the largest online rail ticketing platforms in the world. Booking, revenue, user and train-operations data sits in a flat transaction file and is hard for business teams to read at a glance. This project delivers an interactive Power BI dashboard that consolidates the key business KPIs, month-over-month movement, booking behaviour (type and channel), partner-platform performance and top routes into a single view for management.

## 2. Business Objectives
| ID | Objective |
|----|-----------|
| BO-1 | Give leadership a single-screen view of bookings, revenue, users, trains operated and occupancy. |
| BO-2 | Show month-over-month (MoM) change for every headline KPI. |
| BO-3 | Explain where revenue comes from: booking type (Reserved / Tatkal / Premium Tatkal) and channel (App / Website / Authorised Partners). |
| BO-4 | Identify the highest-contributing routes and partner platforms. |
| BO-5 | Auto-generate plain-language key insights from the numbers. |

## 3. Scope
### 3.1 In scope
- Import and model one CSV dataset of booking transactions (28 columns).
- Date dimension and time-intelligence (previous-month comparisons).
- Executive dashboard page, partner-platform tooltip page, filters (slicers).
- KPI cards with trend sparklines, booking trend chart, donut charts, top-routes bar chart, insight text boxes.
- Export of the report to PDF and distribution of the `.pbit` template.

### 3.2 Out of scope
- Live connection to IRCTC production systems.
- Row-level security, scheduled refresh and Power BI Service workspace governance.
- Predictive / forecasting analytics.
- Passenger PII handling (dataset is synthetic).

## 4. Stakeholders
| Stakeholder | Interest |
|-------------|----------|
| Senior management / Business heads | Performance monitoring and growth decisions |
| Revenue & Pricing team | Tatkal / Premium Tatkal contribution, fare components |
| Digital / Channel team | App vs Website vs Partner share |
| Partnerships team | Partner-platform user volumes |
| Operations / Planning | Trains operated, occupancy, route demand |
| BI developer (author) | Build, maintain, document |

## 5. Data Source
| Item | Detail |
|------|--------|
| Source file | `irctc_business_insights_synthetic_data.csv` |
| Format | CSV, comma-delimited, 28 columns, header row |
| Grain | One row per booking |
| Nature | Synthetic dataset |
| Load method | Power Query (`Csv.Document`) with explicit column typing |
| Full column list | See [`data_dictionary.md`](data_dictionary.md) |

## 6. Functional Requirements

### 6.1 KPI cards
| ID | Requirement | Logic (DAX) |
|----|-------------|-------------|
| FR-1 | Display **Total Bookings** with MoM % and sparkline | `COUNTROWS(irctc_data)` |
| FR-2 | Display **Total Revenue** (₹) with MoM % and sparkline | `SUM(Total_Revenue_INR)` |
| FR-3 | Display **Total Users** with MoM % and sparkline | `DISTINCTCOUNT(User_ID)` |
| FR-4 | Display **Trains Operated** with MoM % and sparkline | `DISTINCTCOUNT(Train_Number)` |
| FR-5 | Display **Average Occupancy** with MoM % and sparkline | `AVERAGE(Occupancy_Percentage)` |
| FR-6 | MoM % must compare to the previous calendar month | `DATEADD('Date Table'[Date], -1, MONTH)` |

### 6.2 Visuals
| ID | Visual | Requirement |
|----|--------|-------------|
| FR-7 | **Booking Trend** (line) | Monthly Total Booking vs Previous-Month Booking (Jan–Dec) with a reference/average line. |
| FR-8 | **Revenue by Booking Type** (donut) | Share of revenue: Reserved, Tatkal, Premium Tatkal. Total in centre. |
| FR-9 | **Revenue by Booking Channel** (donut) | Share of revenue: IRCTC Website, IRCTC App, Authorised Partners. Total in centre. |
| FR-10 | **Top Routes** (bar) | Top 5 routes ranked descending (Delhi–Mumbai, Delhi–Howrah, Lucknow–Delhi, Bengaluru–Chennai, Mumbai–Pune). |
| FR-11 | **Key Insights** panel | Three text callouts summarising Revenue, Bookings and Users with MoM change. |
| FR-12 | **Partner-platform tooltip page** | Column chart of Total Users by Partner_Platform (Direct IRCTC, MakeMyTrip, Paytm Travel, EaseMyTrip, ConfirmTkt, RailYatri) with total-user callout; shown as a tooltip. |

### 6.3 Interactivity
| ID | Requirement |
|----|-------------|
| FR-13 | A **Filters** button opens a slicer panel (via bookmarks) to slice by date and categorical fields. |
| FR-14 | Cross-filtering between visuals. |
| FR-15 | Hover on relevant visual shows the partner-platform tooltip page. |

## 7. Non-Functional Requirements
| ID | Requirement |
|----|-------------|
| NFR-1 | Canvas 1920 × 1080 (16:9); readable on standard desktop displays. |
| NFR-2 | Consistent IRCTC-style blue/red palette, IRCTC branding and a train hero graphic. |
| NFR-3 | Page load / interaction response under ~3 seconds for the current dataset size. |
| NFR-4 | Model follows star-schema principles: one fact table + date dimension. |
| NFR-5 | Numbers formatted consistently (K / M, % to two decimals, ₹ symbol for currency). |
| NFR-6 | Report is shareable as `.pbit` (template) and PDF. |

## 8. Data Model Summary
- **Fact:** `irctc_data` (28 columns, 15 measures).
- **Dimension:** `Date Table` (Calendar from min to max Booking_Date; Year, Month, Day attributes).
- **Relationships:** `Booking_Date → Date Table[Date]`; `Travel_Date → LocalDateTable[Date]` (auto date).
- Measures documented in [`dax_measures.md`](dax_measures.md).

## 9. Business Rules & Definitions
| Term | Definition |
|------|------------|
| Total Booking | Count of rows in `irctc_data` |
| Total Revenue | Sum of `Total_Revenue_INR` (base fare + surge/Tatkal + catering + taxes & convenience) |
| Total User | Distinct count of `User_ID` |
| Trains Operated | Distinct count of `Train_Number` |
| Average Occupancy | Mean of `Occupancy_Percentage` |
| MoM % | (Current − Previous month) ÷ Previous month; 0 if previous month is blank |

## 10. Dashboard Snapshot (as built, full-year view)
| KPI | Value | MoM |
|-----|-------|-----|
| Total Bookings | ~20K | +10.31% |
| Total Revenue | ₹53M | +10.72% |
| Total Users | ~19K | +10.12% |
| Trains Operated | 540 | 0.00% |
| Average Occupancy | 79.92 | +0.05% |

Revenue mix — Booking type: Reserved 67.23%, Tatkal 18.12%, Premium Tatkal 14.65%. Channel: IRCTC Website 53.98%, IRCTC App 34.29%, Authorised Partners 11.73%. Partner users: Direct IRCTC 13.8K vs ~0.4K for each partner platform.

![Dashboard](../images/dashboard_overview.png)

## 11. Assumptions
1. The CSV is the single source of truth and is refreshed manually.
2. Booking_Date drives all time-intelligence; Travel_Date is analysed through its auto date table only.
3. One calendar year of data is loaded (monthly trend Jan–Dec).
4. Currency is Indian Rupees (₹); no conversion required.

## 12. Constraints & Dependencies
- Power BI Desktop (Version with PBIR support) required to open the `.pbit`.
- The template's source path is a hard-coded local path and must be re-pointed on open.
- Dataset is synthetic and does not reflect real IRCTC figures.

## 13. Risks
| Risk | Impact | Mitigation |
|------|--------|-----------|
| Hard-coded file path breaks on other machines | Report fails to refresh | Use a Power Query parameter for the folder/file path |
| MoM measures depend on filter context | Misleading cards when no month is selected | Add a month slicer or default to latest month |
| Manual refresh | Stale numbers | Move to Power BI Service with gateway / scheduled refresh |

## 14. Observations & Recommended Improvements
Items found while reviewing the current build; recommended before publishing:

| # | Observation | Recommendation |
|---|-------------|----------------|
| 1 | KPI card shows **~20K** bookings and **~19K** users while Key Insights text says **18,131** and **17,652**. The insight text appears to be a different filter context or hard-coded. | Drive insight text from DAX measures (dynamic text) so cards and text always agree. |
| 2 | Revenue insight reads "₹ 47,919,55253M" — malformed formatting, and it does not match the 53M card. | Use a formatted measure, e.g. `FORMAT([Total Revenue]/1e6, "#,##0.0") & "M"`. |
| 3 | "Top Routes by Booking" bars are labelled 19M, 16M, 4M… which look like revenue, not booking counts. | Either rename the visual to "Top Routes by Revenue" or plot `Total Booking`. |
| 4 | Trains Operated shows 0.00% MoM — expected if the same trains run monthly, but looks static. | Consider showing "routes/services operated" or tooltips explaining it. |
| 5 | Typos: "FILLTERS" button, "Perv. Month Booking" legend. | Correct to "FILTERS" / "Prev. Month Booking". |
| 6 | Pages named "Page 1", "Page 2"; Page 2 is empty. | Rename to "Business Overview"; delete the empty page. |
| 7 | Occupancy MoM measure references measures with table prefix (`irctc_data[Total Operated]`). | Reference measures without table prefix; move measures to a dedicated `_Measures` table. |
| 8 | Average Occupancy shows 79.92 without a unit. | Format as `79.92%`. |
| 9 | Partner chart: Direct IRCTC dwarfs partners, so partner bars are indistinguishable. | Add a partner-only view or log scale / data labels with % share. |

## 15. Acceptance Criteria
- [ ] All five KPI cards reconcile with a row-level check of the CSV.
- [ ] MoM % matches manual calculation for at least two sample months.
- [ ] Donut percentages each sum to 100%.
- [ ] Top-5 routes match a pivot of the source data.
- [ ] Filters button opens/closes the slicer panel; slicers cross-filter every visual.
- [ ] Tooltip page renders on hover and honours the current filter context.
- [ ] Insight text values equal the KPI card values.
- [ ] `.pbit` opens cleanly and refreshes after re-pointing the data source.

## 16. Sign-off
| Role | Name | Date | Signature |
|------|------|------|-----------|
| Business Owner | | | |
| BI Developer | | | |
| Reviewer | | | |
