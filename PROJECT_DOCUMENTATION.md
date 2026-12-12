# Uber Trip Analysis --- Project Documentation

> **Project type:** Business Intelligence & Data Analytics\
> **Platform:** Microsoft Power BI\
> **Report file:** `uber_trip_Analysis(2).pbix`

------------------------------------------------------------------------

## 1. Project Overview

Uber Trip Analysis is an interactive Power BI report built to explore
trip bookings and related operational metrics. The report brings
together booking, vehicle, location, payment, date, and time information
so users can examine performance from different perspectives.

The report contains three pages:

1.  **Overview Analysis** --- high-level booking and revenue metrics.
2.  **Time Analysis** --- booking activity by day and pickup hour.
3.  **Details** --- trip-level records for more focused investigation.

The report is intended to help users explore patterns in the supplied
trip dataset. It is an analysis of the dataset used in this project, not
a representation of Uber's complete live business operations.

## 2. Project Objectives

-   Monitor key trip-booking and booking-amount measures.
-   Compare performance across vehicle categories.
-   Explore booking activity by city and location.
-   Examine booking amounts by payment type.
-   Compare booking amounts for day and night trips.
-   Identify how booking activity varies by day and pickup hour.
-   Provide a detailed trip-level view for further investigation.
-   Make report exploration easier through slicers and drill-through.

## 3. Tools and Technologies

  -----------------------------------------------------------------------
  Tool / feature                      How it is used
  ----------------------------------- -----------------------------------
  **Power BI Desktop**                Report creation and interactive
                                      data visualization

  **Power Query**                     Data preparation workflow within
                                      Power BI

  **DAX**                             Measures and calculated logic used
                                      in the report

  **Data modeling**                   Connecting trip, date, location,
                                      and metric-selection data

  **Slicers**                         Filtering by city, date, and
                                      selected metric

  **Drill-through**                   Moving from summary analysis to the
                                      Details page
  -----------------------------------------------------------------------

## 4. Data Model and Report Tables

The report references the following model tables:

  -----------------------------------------------------------------------
  Table                               Fields / role visible in the report
  ----------------------------------- -----------------------------------
  `Trip_detail`                       Trip ID, pickup date, pickup hour,
                                      vehicle, passenger count, trip
                                      distance, payment type, day/night
                                      trip classification, and booking
                                      measures

  `Location Table`                    Location and city fields used for
                                      geographical analysis and filtering

  `Calander Table`                    Date and day-name fields used for
                                      date and weekday analysis

  `Dynamic Measure`                   Metric selector used by report
                                      slicers to change the selected
                                      measure
  -----------------------------------------------------------------------

### Important trip fields

-   **Trip ID:** Identifier for a trip.
-   **Pickup Date:** Date associated with the trip pickup.
-   **Pickup Hour:** Pickup time or hour used for time analysis.
-   **Vehicle:** Vehicle category associated with a booking.
-   **Passenger Count:** Number of passengers recorded for a trip.
-   **Trip Distance:** Recorded trip distance.
-   **Payment Type:** Payment category associated with a booking.
-   **Trip Type (Day/Night):** Classification used to compare day and
    night booking amounts.
-   **Location / City:** Geographical fields used to analyze and filter
    bookings.

*Note: This documentation describes fields referenced by the report. It
does not assume additional source columns, row counts, or data-cleaning
steps that are not established by the report definition.*

## 5. Dashboard Walkthrough

### Page 1 --- Overview Analysis

**Purpose:** Provide a summary of booking activity and booking amount
across several business dimensions.

**KPI cards**

The page displays these measures:

-   Total Bookings
-   Total Booking Amount
-   Average Booking Amount
-   Total Trip Distance
-   Average Trip Distance
-   Average Trip Time
-   Most Frequent Pickup Point
-   Most Frequent Dropoff Point

**Visuals and analysis**

  -----------------------------------------------------------------------
  Visual                              Analysis
  ----------------------------------- -----------------------------------
  Bar chart                           Top five locations by Total
                                      Bookings

  Vehicle matrix                      Total Bookings, Total Booking
                                      Amount, Average Booking Amount, and
                                      Total Trip Distance by vehicle

  Pie chart                           Total Booking Amount by Trip Type
                                      (Day/Night)

  Pie chart                           Total Booking Amount by Payment
                                      Type

  Area chart                          Booking trend using Total Bookings

  Slicers                             City, date, and Dynamic Measure
                                      selection
  -----------------------------------------------------------------------

**Questions this page helps answer**

-   Which locations have the highest booking counts in the displayed
    top-five view?
-   How do booking and distance measures compare across vehicle
    categories?
-   How is booking amount divided between day and night trips?
-   How does booking amount vary by payment type?
-   How does booking activity change over the selected date range?

### Page 2 --- Time Analysis

**Purpose:** Explore when bookings occur and compare activity across
days and pickup hours.

**Visuals and analysis**

  -----------------------------------------------------------------------
  Visual                              Analysis
  ----------------------------------- -----------------------------------
  Matrix                              Total Bookings by day name and
                                      pickup hour

  Clustered bar chart                 Total Bookings by pickup hour

  Area chart                          Total Bookings by day name

  Area chart                          Total Bookings by pickup-hour bins

  KPI cards                           Booking, booking amount, distance,
                                      and trip-time measures

  Slicers                             City, date, and Dynamic Measure
                                      selection
  -----------------------------------------------------------------------

**Questions this page helps answer**

-   Which pickup hours show more or fewer bookings?
-   How does booking activity vary by weekday?
-   Which day-and-hour combinations have comparatively higher activity?
-   Does the pattern change when a different city or date range is
    selected?

### Page 3 --- Details

**Purpose:** Provide a more granular view of trip records.

The table includes:

-   Trip ID
-   Pickup Date
-   Pickup Hour
-   Vehicle
-   Passenger Count
-   Trip Distance
-   Total Booking Amount
-   Location
-   Total Bookings

The page is configured as a drill-through destination using the report's
booking, booking-amount, and trip-distance measures. This supports
further inspection from a summary context.

## 6. DAX Measures Referenced in the Report

The following measure names are referenced by report visuals and KPI
cards:

  -----------------------------------------------------------------------
  Measure                             Intended analytical use
  ----------------------------------- -----------------------------------
  `Total Bookings`                    Booking volume

  `Total Booking Amount`              Overall booking amount

  `Average Booking Amount`            Average booking amount

  `Total Trip Distance`               Combined trip distance

  `Avg Trip Distance`                 Average trip distance

  `Avg Trip Time`                     Average trip duration/time

  `Most Frequent Pickup Point`        Pickup location with the highest
                                      frequency

  `Most Frequent Dropoff Point`       Drop-off location with the highest
                                      frequency
  -----------------------------------------------------------------------

The report also uses a `Trip Type (Day/Night)` field and a
`Dynamic Measure` selector. The exact DAX expressions are not reproduced
here because the report definition inspected for this documentation
establishes the fields and measure references, but not their full
formula text.

## 7. Insights to Investigate

Use the report filters and visuals to validate findings such as:

-   **Location demand:** Compare the top locations by booking count.
-   **Vehicle mix:** Identify vehicle categories with higher booking
    volume, booking amount, or trip distance.
-   **Day/night mix:** Compare booking amount across day and night trip
    classifications.
-   **Payment mix:** Examine the contribution of each payment type to
    booking amount.
-   **Hourly demand:** Find pickup hours with relatively high or low
    booking activity.
-   **Weekday patterns:** Compare bookings across days of the week.
-   **City-level differences:** Change the city slicer and compare the
    patterns.

### Reporting your findings accurately

The PBIX report definition identifies the metrics and dimensions used,
but it does not provide verified chart totals or a written
interpretation of the displayed results. Therefore, add numerical
findings only after checking the report in Power BI Desktop.

For example, record: - The leading location and its booking count. - The
vehicle category with the highest booking count or booking amount. - The
largest payment-type contribution. - The busiest pickup hour and
weekday. - Any low-demand period that is consistently visible under the
selected filters.

Avoid stating that a particular day is underperforming, or giving a
reason for that pattern, unless the filtered report data supports it. A
chart can show a pattern; it does not by itself establish the cause.

## 8. Potential Business Applications

The analysis can support further investigation and operational planning:

-   Review driver availability in locations and time periods with higher
    booking activity.
-   Explore targeted offers during verified low-demand periods.
-   Compare vehicle-category performance before making fleet-allocation
    decisions.
-   Review payment-type distribution when evaluating payment experience.
-   Use trip-level records to investigate unusual distances, durations,
    or booking amounts.
-   Compare cities and date ranges to understand whether patterns are
    local or broader.

These are potential actions to evaluate, not measured outcomes of this
project.

## 9. How to Use the Report

1.  Open `uber_trip_Analysis(2).pbix` in **Power BI Desktop**.
2.  Start on **Overview Analysis** to review the KPI cards and summary
    visuals.
3.  Use the city and date slicers to narrow the analysis.
4.  Use the Dynamic Measure slicer where available to change the
    selected metric.
5.  Open **Time Analysis** to examine weekday and pickup-hour patterns.
6.  Use the report's drill-through interaction to open **Details** when
    you need trip-level records.
7.  Reset or clear filters when you want to return to the broader view.

## 10. Limitations and Scope

-   The report analyzes the dataset included in the supplied PBIX; it is
    not a live Uber data feed.
-   Results depend on the selected city, date range, and metric filters.
-   The report layout shows which measures and fields are used, but
    actual KPI values should be read from Power BI Desktop.
-   Observed patterns do not establish causation. Additional data and
    investigation are needed to explain why a trend occurs.
-   Dataset source, exact row and column counts, refresh frequency, and
    full DAX formulas are not documented here because they were not
    verifiable from the report definition inspected.

## 11. Conclusion

This project demonstrates the use of Power BI to organize trip data into
an interactive report covering overall booking performance, location and
vehicle comparisons, payment and day/night booking amounts, time-based
booking patterns, and trip-level details.

It brings together report design, data modeling, DAX-based metrics,
filtering, and drill-through to make trip information easier to explore
and investigate.

------------------------------------------------------------------------

## Project Structure

A suggested GitHub repository layout:

``` text
Uber-Trip-Analysis/
│
├── README.md
├── PROJECT_DOCUMENTATION.md
├── uber_trip_Analysis.pbix
└── assets/
    └── dashboard-screenshots/
```

Add dashboard screenshots to the `assets/dashboard-screenshots/` folder
if you want to include visual previews in the GitHub documentation.
