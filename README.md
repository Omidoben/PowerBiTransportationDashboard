
# Public Transportation Analytics Dashboard (Power BI)

## Problem Statement

Urban transportation systems generate large volumes of operational and passenger data, yet many stakeholders still lack clear insights into ridership patterns, route performance, bus utilization, and peak commuting behavior. Without data-driven visibility, decision-makers struggle with issues such as inefficient route planning, poorly utilized buses, inconsistent service delivery, and changing commuter trends.

This project aims to solve that challenge by building a Power BI Public Transportation Dashboard that consolidates ridership, demographic, route, and bus operations data into a single analytical solution. The dashboard equips transportation managers, planners, and analysts with actionable insights to optimize scheduling, improve utilization, and enhance service delivery.

### Project Overview

I analyzed four datasets representing different components of a public transportation system:

- Buses (Dimension Table)

- Demographics (Dimension Table)

- Routes (Dimension Table)

- Ridership (Fact Table)

### Project Steps & Methodology
**1. Data Modeling**

I began by identifying the dimension and fact tables and building a clean star schema.

I then created a Date table and established relationships in the data model.

Added a Calculations table in Power Query to store all DAX measures.

**2. Key Calculated Columns & Measures**

Some of the notable DAX work I carried out includes:

`Route Performance`

Created measures to determine the Busiest Route and Least Busy Route using TOPN, SUMX, and MAXX.

`Time-Based Analysis`

Added a TimeGroup calculated column to bucket trips (e.g., “12:00 AM – 2:59 AM”).

Created measures for:

- Peak Hour of Operation

- Down Hour of Operation

- Passenger counts during these hours

`Bus Utilization`

Built a Bus Utilization column categorizing buses as:

- Underutilized

- Properly Utilized

- Overutilized

Created a Total Buses measure to support utilization breakdown visualizations.

`Passenger Trends`

Built a *CF_Weekday* conditional formatting measure to highlight days above or below average traffic.

Created a *YoY_Change* measure to track year-over-year ridership performance.

Added a *CF_YoY_Check* KPI arrow to indicate performance changes visually.

**3. Dashboard Design**

After building the model and measures, I used PowerPoint to design the layout and visual theme, then recreated the final design inside Power BI.

**Dashboard Preview**
![Public Transport Dashboard](https://github.com/Omidoben/PowerBiTransportationDashboard/blob/main/TransportationDashboard.jpg)

### Key Insights From the Dashboard
`Ridership Trends`

A total of 1,322 riders were recorded with an average of 35 riders per trip.

Ridership fluctuates throughout the day, with clear morning and evening activity spikes.

`Peak & Off-Peak Hours`

Peak Hour: 8:50 AM

Down Hour: 10:15 AM

The peak hour suggests strong demand during early mornings, while the down hour highlights low-activity periods.

`Route Performance`

The East-West Express is the busiest route and would benefit from higher-capacity buses or increased frequency.

The South Line is the least busy and may require targeted review or restructuring.

`Time Range Distribution`

Highest ridership occurs between:

3:00 PM – 5:59 PM (352 passengers)

9:00 PM – 11:59 PM (256 passengers)

`Weekday Patterns`

Monday and Tuesday show the strongest ridership.

Thursday and Friday experience noticeable drops.

`Bus Utilization`

Most buses are properly utilized, indicating efficient allocation overall.

However, some buses are underutilized, while a few run over capacity, showing opportunities for redistribution.

`Year-over-Year Change`

The dashboard reflects a -78% YoY decline.

Note: This decline is due to 2024 data containing only January, while 2023 includes a full year.

### Recommendations
`Optimize Route Scheduling`

Increase bus allocation on high-demand routes such as the East-West Express, especially during peak hours.

`Investigate Low-Performing Routes`

Analyze the South Line’s low ridership to determine whether adjustments or redesigns are necessary.

`Adjust Fleet Deployment`

Reassign buses from underutilized segments to overloaded ones to achieve better balance across the network.

`Review Ridership Decline Causes`

Examine the YoY change more closely by investigating external factors, fare adjustments, or commuter behavior changes.

`Improve Evening Coverage`

Consider adding more buses or increasing trip frequency between 3 PM–6 PM and 9 PM–12 AM, where demand is consistently high.
