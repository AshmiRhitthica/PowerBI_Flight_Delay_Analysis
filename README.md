# ✈️ Flight Delay Analysis Dashboard — Power BI

## 📌 Project Overview

This project is an interactive **Flight Delay Analysis Dashboard** built using **Microsoft Power BI**.

The main objective of the dashboard is to answer:

> **"Why are flights delayed?"**

The dashboard analyzes flight delays across airlines, routes, destinations, time periods, and different delay causes.

It focuses on identifying:
- Which airlines have higher delay rates
- How delays change over time
- What the major causes of delays are
- Which destinations experience the highest number of delayed flights
- Which routes have the most delayed flights
- During which time slots delayed flights are more common


## 🛠️ Tools Used

- **Power BI**
- **DAX**
- **Power Query**

## 📁 Dataset

This project uses the **US Flight Delay and Cancellation Dataset (2019–2023)**.

### Dataset Source

- Source: Kaggle
- Dataset: US Flight Delay and Cancellation Dataset (2019–2023)

The dataset was used for educational and data analysis purposes.


# 📊 Dashboard KPIs

The dashboard contains the following key performance indicators:

- **Total Flights**
- **Delayed Flights**
- **Delay %**
- **Average Delayed Flight Duration**


# 🧹 Data Preparation

The flight data was brought into Power BI and prepared for analysis.

The project focused on using the existing flight-delay fields directly in Power BI rather than restructuring the dataset into another table.

For the delay-cause analysis, the existing delay columns were used:

- Carrier Delay
- Weather Delay
- NAS Delay
- Security Delay
- Late Aircraft Delay

No separate unpivoted delay-cause table was created.


# 🧮 DAX Measures

Five measures were created for analyzing the major causes of flight delays:

Carrier Delay Minutes
Weather Delay Minutes
NAS Delay Minutes
Security Delay Minutes
Late Aircraft Delay Minutes

A separate measure was also created:

Total Delay Minutes

This measure was used to rank airlines according to their total delay minutes.

The Delayed Flights measure was also used for the map visualization to control bubble size.

# 📈 Dashboard Visualizations

1. Top 10 Airlines by Delay Rate

* A bar chart was created to compare airlines based on their delay rate.

* A Top N filter was applied to focus on the top 10 airlines.

2. Monthly Delay Trend

* A line chart was created to analyze how flight delays change month by month.

* The visual compares the current year with the previous year.

3. Major Delay Causes by Airline

* A stacked bar chart was created to answer the main project question:

Why are flights delayed?

The chart compares airlines based on:

- Carrier Delay
- Weather Delay
- NAS Delay
- Security Delay
- Late Aircraft Delay

The airline names are shown on the Y-axis, while the delay measures are placed on the X-axis.

The five measures automatically form the legend in Power BI.

A Top 10 filter was applied using Total Delay Minutes.

4. Destination Cities with the Highest Flight Delays

* A map visualization was created to show destinations with high numbers of delayed flights.

The bubble size was controlled using the:

a, Delayed Flights

b, measure.

c, Map labels were reduced to avoid excessive clutter.

5. Top 10 Routes by Delayed Flights

* A treemap was created to show the routes with the highest number of delayed flights.

6. Distribution of Delayed Flights by Time Slot

A donut chart was created to show the distribution of delayed flights across different time slots:

* Morning
* Afternoon
* Evening
* Late Night

# 🎛️ Dashboard Filtering

Filters/slicers were used to allow the dashboard to be explored interactively.

The dashboard visuals respond to selections so that the user can analyze flight delays from different perspectives.

The Top N filtering was also used within the relevant visuals to focus the analysis on the most significant airlines/routes/destinations rather than displaying every category.

# Recommendations

1, Target Late Aircraft and Carrier delay first — since these are airline-controllable (not weather/NAS), operational fixes like buffer time between flights or improved turnaround processes would have the most direct impact.

2, Add schedule padding for summer months, particularly June–August, where the trend line shows the clearest spike.

3, Investigate high-frequency short-haul routes (OGG↔HNL, LAX↔SFO/LAS) specifically — these may need dedicated ground crew or gate capacity reviews rather than a system-wide fix.

4, Prioritize morning on-time performance to prevent delay cascade into the afternoon/evening peak.

5, Review budget-carrier scheduling practices (Allegiant, Frontier) — their elevated delay rates relative to major carriers may point to tighter aircraft utilization models that leave less slack for recovery.

# 📌 Conclusion

The analysis shows that flight delays are mainly driven by Carrier Delays and Late Aircraft Delays, with NAS and Weather Delays also contributing to the overall delay time. Security delays represent a comparatively smaller share of total delay minutes.

The dashboard also shows that the distribution of delay causes differs across airlines, meaning that delays are not caused by a single factor across all airlines. By comparing the delay-cause contributions, airlines with higher total delay minutes can be identified along with the factors contributing most to their delays.
