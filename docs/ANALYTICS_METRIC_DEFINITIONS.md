# Analytics Metric Definitions

This document defines the booking and ride measures used across the Ola Ride Insights dashboard, SQL queries, and Power BI kit. The definitions follow the repository ETL and data-quality checks.

## Booking outcomes

| Term | Definition |
|---|---|
| Booking | One row identified by a unique `Booking_ID`. |
| Successful booking (`Is_Success = 1`) | `Booking_Status = 'Success'`. This means a driver was found and the booking passed the dataset's success status; it does **not** guarantee that the ride was completed. |
| Completed ride (`Is_Completed = 1`) | A successful booking with `Incomplete_Rides = 'No'`. |
| Incomplete ride | A successful booking with `Incomplete_Rides = 'Yes'`. Keep it distinct from a cancellation. |
| Cancelled / unsuccessful booking | A booking whose status is not `Success`. The source distinguishes customer cancellation, driver cancellation, and driver not found. |

## Core measures

| Measure | Definition / interpretation |
|---|---|
| Total bookings | Count of distinct `Booking_ID` values in the selected filter context. |
| Successful bookings | Count of rows where `Is_Success = 1`. |
| Completed rides | Count of rows where `Is_Completed = 1`. |
| Success rate | Successful bookings divided by total bookings. State the denominator and filter context when reporting it. |
| Completion rate | Completed rides divided by total bookings. Do not label this as success rate. |
| Booking value | Source `Booking_Value`. For cancelled bookings this is the intended booking fare, not collected revenue. |
| Successful booking value | Sum of `Booking_Value` for successful bookings. This is still not necessarily recognised revenue if successful bookings can be incomplete. |
| Completed ride value | Sum of `Booking_Value` for strictly completed rides. |
| Average booking value | Mean `Booking_Value` over the explicitly stated booking population. |
| Ride distance | Source `Ride_Distance`; non-successful bookings have zero distance in this dataset. |
| Fare per kilometre | `Booking_Value / Ride_Distance`; undefined when distance is zero and therefore retained as NULL. |

## Cancellation analysis

- `Cancel_Party` identifies Customer, Driver, or No Driver for non-successful bookings.
- `Cancel_Reason` combines the source customer- and driver-cancellation reason fields. It is not populated for every unsuccessful outcome.
- Cancellation rate should use a clearly stated numerator (for example, customer + driver cancellations) and denominator (usually all bookings). Driver-not-found may be reported separately.

## Time dimensions

The ETL derives `Booking_Timestamp`, `Booking_Date`, `Booking_Time`, `Booking_Hour`, `Day_Name`, `Day_Of_Week`, `Week_Of_Month`, `Is_Weekend`, and `Time_Band`.

- `Day_Of_Week` uses Monday = 1 through Sunday = 7.
- `Is_Weekend` is 1 for Saturday and Sunday.
- `Time_Band` is derived from booking hour; use the ETL implementation as the source of truth if band boundaries change.

## Data interpretation cautions

1. **Do not treat all successful bookings as completed rides.** The data-quality report identifies successful bookings that are marked incomplete.
2. **Do not call booking value revenue for cancelled bookings.** It is an intended fare, not a payment collected.
3. **Do not impute structural NULLs.** Ratings, payment method, turnaround time, and fare-per-kilometre are undefined for the relevant unsuccessful / zero-distance records.
4. **Do not infer a causal explanation from correlations or anomaly flags.** Same-location trips and fare-per-kilometre outliers are review candidates, not proof of fraud.
5. **Always state the denominator.** Rates can differ materially depending on whether the population is all bookings, successful bookings, or completed rides.

## Source of truth

- ETL and derived fields: `src/etl.py`
- Validation checks and observed structural NULLs: `docs/DATA_QUALITY_REPORT.md`
- SQL dialect and query interpretation notes: `docs/SQL_NOTES.md`
- Dashboard definitions: `app/`
- Power BI measures: `powerbi/measures.dax`

When a calculation differs between the dashboard, SQL, and Power BI, resolve it against the ETL definitions and document the denominator and population used.
