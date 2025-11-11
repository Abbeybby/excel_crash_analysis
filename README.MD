# Global Aircraft Incident and Fatalities Analysis (1908-Present)

## Project Overview

This project provides a comprehensive data analysis of global aircraft incidents, spanning from the early 20th century to the present day. Utilizing Microsoft Excel, the analysis focuses on identifying key trends, high-risk factors, regional distributions, and the impact of technological and regulatory changes on both airborne and ground fatalities.

The primary goal is to transform raw incident data into actionable insights, providing a historical perspective on aviation safety and highlighting areas of concern.

## Data Source and Structure

The data for this analysis is contained within the uploaded Excel workbook.

| File/Sheet Name | Purpose | Key Data Fields |
|-----------------|---------|-----------------|
| `PROJECT.xlsx - Sheet5.csv` (Raw Data) | The master dataset containing all incident records | Year, DECADE, Country/Region, Aircraft Manufacturer, Aircraft, Operator, Fatalities (air), Ground, Aboard |
| `PROJECT.xlsx - PIVOT TABLES.csv` | Contains summarized tables used to answer the research questions | Aggregates of Count of Year, Sum of Fatalities, Average Aboard grouped by various dimensions |
| `PROJECT.xlsx - DASHBOARD.csv` | Contains the visual charts and final KPIs derived from the Pivot Tables | Visual summaries of trends and distributions |
| `PROJECT.xlsx - Sheet3.csv` | The list of 10 core research questions guiding the analysis | - |

##  Methodology and Excel Tools

The analysis relies entirely on core Excel functionalities to ensure reproducibility and accessibility.

### Data Cleaning & Preparation:
- Ensuring consistent formatting across date and text fields
- Calculating derived fields (e.g., DECADE and Quarter) from the raw Year and Month fields for effective grouping

### Pivot Tables:
- Used to aggregate and summarize the data according to the research questions (e.g., total crashes per manufacturer, sum of fatalities by year)
- Example Calculation: Creating a Pivot Table with Year in Rows, and Count of Year and Sum of Fatalities (air) in Values

### Visualization (Dashboard):
- Creating various charts (Line Charts for trends, Bar Charts for distributions, Pie Charts for proportions) linked directly to the Pivot Table outputs

##  Research Questions

The following 10 questions guided the entire analytical process, ensuring the findings address critical aspects of aviation safety history:

1. What is the distribution of air crashes by year?
2. What are the quarterly trends in fatalities for air compared to ground over the years?
3. What is the trend of crashes over the last three decades (2000s, 2010s, 2020s)?
4. Which aircraft models have the highest fatality rates?
5. What regions report the highest number of crashes?
6. Which operators have the highest incident rates over time?
7. How do safety regulations impact the number of ground fatalities over different years?
8. What is the trend that shows number of passengers involved in crashes by year?
9. Has the rate of plane crashes decreased over time as safety regulation and technology have improved?
10. A trend of ground fatalities over the years.

##  Key Findings (Analysis Summary)

Based on the Pivot Tables and Dashboard visualizations, the following key insights were extracted:

| Research Question | Summary of Finding |
|-------------------|-------------------|
| Q1: Crashes by Year | FILL IN FINDING: E.g., The highest number of incidents occurred in the 1940s and 1950s, peaking in 1946. |
| Q3: Trend over Last 3 Decades | FILL IN FINDING:E.g., The raw count of incidents has dramatically decreased in the 2010s and 2020s compared to previous decades. |
| Q4: Highest Fatality Rate Models | FILL IN FINDING:E.g., The Douglas DC-3 series accounts for the highest total number of air fatalities, though modern wide-body jets show higher single-incident fatality counts. |
| Q5: Regional Crash Distribution | FILL IN FINDING: E.g., North America and Europe consistently report the highest historical number of incidents, correlating with high air traffic density. |
| Q9: Safety Improvement Impact | FILL IN FINDING: E.g., While the *number* of crashes has decreased, the *size* of modern aircraft means the potential fatality count per incident remains high. Overall, the incident rate relative to air travel volume shows significant improvement. |
| Q10: Ground Fatalities Trend | FILL IN FINDING: E.g., Ground fatalities show a much lower frequency but exhibit sharp, unpredictable spikes related to specific conflict zones or major ground impact events. |

