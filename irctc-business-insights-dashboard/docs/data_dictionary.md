# Data Dictionary

**Table:** `irctc_data` (fact table, one row = one booking) — 28 columns.

| # | Column | Type | Description |
|---|--------|------|-------------|
| 1 | Booking_ID | Text | Unique booking identifier |
| 2 | User_ID | Text | Identifier of the booking user (used for distinct user count) |
| 3 | Booking_Date | Date | Date the ticket was booked (linked to `Date Table`) |
| 4 | Booking_Time | Time | Time of booking |
| 5 | Travel_Date | Date | Date of journey (linked to auto `LocalDateTable`) |
| 6 | Train_Number | Whole number | Train number |
| 7 | Train_Name | Text | Train name |
| 8 | Train_Type | Text | Category of train |
| 9 | Railway_Zone | Text | Operating railway zone |
| 10 | Source_Station | Text | Origin station |
| 11 | Destination_Station | Text | Destination station |
| 12 | Route | Text | Origin – Destination pair (e.g. Delhi - Mumbai) |
| 13 | Distance_KM | Whole number | Journey distance in km |
| 14 | Travel_Class | Text | Class of travel |
| 15 | Booking_Type | Text | Reserved / Tatkal / Premium Tatkal |
| 16 | Booking_Channel | Text | IRCTC App / IRCTC Website / Authorised Partners |
| 17 | Partner_Platform | Text | Direct IRCTC, MakeMyTrip, Paytm Travel, EaseMyTrip, ConfirmTkt, RailYatri |
| 18 | Passenger_Count | Whole number | Passengers on the booking |
| 19 | Base_Fare_INR | Whole number | Base fare (₹) |
| 20 | Surge_Tatkal_Charges_INR | Whole number | Tatkal / surge charges (₹) |
| 21 | Catering_Charges_INR | Whole number | Catering charges (₹) |
| 22 | Taxes_And_Convenience_INR | Whole number | Taxes and convenience fee (₹) |
| 23 | Total_Revenue_INR | Whole number | Total revenue for the booking (₹) |
| 24 | Payment_Method | Text | Payment mode |
| 25 | Booking_Status | Text | Booking status |
| 26 | Train_Capacity | Whole number | Seat capacity of the train |
| 27 | Occupancy_Percentage | Decimal | Occupancy % of the train |
| 28 | On_Time_Delay_Mins | Whole number | Delay in minutes |

## Supporting tables

| Table | Purpose |
|-------|---------|
| `Date Table` | `CALENDAR(MIN(Booking_Date), MAX(Booking_Date))` with Year, Month Number, Month Name, Day Name, Day Number. Marked relationship: `irctc_data[Booking_Date]` → `Date Table[Date]` |
| `LocalDateTable_…` (hidden) | Auto date/time table on `Travel_Date` |
| `DateTableTemplate_…` (hidden) | Power BI auto-generated template |

## Relationships

| From | To | Cardinality |
|------|----|-------------|
| `irctc_data[Booking_Date]` | `Date Table[Date]` | Many-to-one |
| `irctc_data[Travel_Date]` | `LocalDateTable[Date]` | Many-to-one |
