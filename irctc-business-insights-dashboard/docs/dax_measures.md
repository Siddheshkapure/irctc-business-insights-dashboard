# DAX Measures

All measures live in `irctc_data`. "PM" = previous month, computed over `'Date Table'[Date]`.

```DAX
-- Bookings
Total Booking = COUNTROWS(irctc_data)
PM Booking    = CALCULATE([Total Booking], DATEADD('Date Table'[Date], -1, MONTH))
MoM Booking % = DIVIDE([Total Booking] - [PM Booking], [PM Booking], 0)

-- Revenue
Total Revenue = SUM(irctc_data[Total_Revenue_INR])
PM Revenue    = CALCULATE([Total Revenue], DATEADD('Date Table'[Date], -1, MONTH))
MoM Revenue % = DIVIDE([Total Revenue] - [PM Revenue], [PM Revenue], 0)

-- Users
Total User  = DISTINCTCOUNT(irctc_data[User_ID])
PM User     = CALCULATE([Total User], DATEADD('Date Table'[Date], -1, MONTH))
MoM User %  = DIVIDE([Total User] - [PM User], [PM User], 0)

-- Trains operated
Total Operated  = DISTINCTCOUNT(irctc_data[Train_Number])
pm train_op     = CALCULATE(irctc_data[Total Operated], DATEADD('Date Table'[Date], -1, MONTH))
MoM train_op %  = DIVIDE(irctc_data[Total Operated] - [pm train_op], [pm train_op], 0)

-- Occupancy
Avg Occupancy   = AVERAGE(irctc_data[Occupancy_Percentage])
pm train_oc     = CALCULATE(irctc_data[Avg Occupancy], DATEADD('Date Table'[Date], -1, MONTH))
MoM train_oc %  = DIVIDE([Avg Occupancy] - [pm train_oc], [pm train_oc], 0)
```

## Notes
- MoM measures return meaningful values only when the filter context resolves to month(s) on `'Date Table'`.
- Suggested clean-up: rename `pm train_op` / `pm train_oc` to `PM Trains Operated` / `PM Avg Occupancy`, and reference measures without the table prefix (`[Total Operated]`).
