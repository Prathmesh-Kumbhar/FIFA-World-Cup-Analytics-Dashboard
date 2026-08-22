# FIFA World Cup Historical Analytics Dashboard (Power BI)

## Project Overview
An exploratory data analysis and reporting platform built in Power BI, analyzing historical FIFA World Cup tournament data from 1930 to 2026. Processing datasets spanning 22 tournaments, 964 matches, and 2,720 goals, this dashboard visualizes global soccer history, team performance, goal trends, and stadium-level statistics.

---

## Key Performance Indicators (KPIs) & Metrics Evaluated
* **Tournament Metrics:** Total Tournaments, Total Matches Played, Total Goals Scored, and Average Goals per Match.
* **Team & Country Performance:** Stage-wise achievements, top-scoring nations, and host country performance historical trends.
* **Venue & Match Details:** Stadium-wise goal distributions and tournament stage statistics.

---

## Technical Architecture & Implementation Steps

### 1. Data Processing & ETL (Power Query)
* Extracted and normalized multi-decade legacy tournament data across historical formats using Power Query.
* Cleared structural inconsistencies, standardized country naming conventions across eras, and managed null records.
* Constructed standard Date and Year hierarchies for longitudinal time-series evaluation.

### 2. Data Modeling & Advanced DAX
* Created relational schema connecting tournament summaries, match logs, and team metadata.
* Engineered DAX measures for dynamic time and stage aggregations:
  * `Total Matches = COUNT(Match_Logs[Match_ID])`
  * `Total Goals = SUM(Match_Logs[Goals_Scored])`
  * `Avg Goals per Match = DIVIDE([Total Goals], [Total Matches], 0)`

---

## Interactive Features & UX
* **Drill-Down Capabilities:** Enables users to drill down from broad tournament years into individual match statistics.
* **Advanced Visuals:** Treemaps for goal distributions, Matrix Reports for head-to-head records, and dynamic line charts for goal-scoring trends.
* **Cross-Filtering:** Stage-wise (Group Stage vs. Knockout) and nation-wise interactive filtering across all visuals.

---

## Key Business & Historical Insights
* **Goal Evolution:** Highlighted long-term trends in average goals per match across modern vs. historical tournament eras.
* **Dominant Nations:** Visualized historical stage progression to identify the most consistent national teams across 90+ years.
