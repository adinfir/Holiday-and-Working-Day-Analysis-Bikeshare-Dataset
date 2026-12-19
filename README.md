# Bike Sharing Dataset — Holiday and Working Day Analysis

## Project Overview

This project analyzes daily bike rental patterns based on day categories, including Weekday, Weekend, and Holiday, using the Bike Sharing Dataset.

The analysis explores differences in average daily rentals across these categories and examines how rental patterns vary by season. By comparing average rentals per day rather than total rentals, the analysis provides a fairer comparison between categories with different numbers of observations.

The goal is to understand how day types and seasonal conditions relate to bike rental demand and provide insights that can support operational planning and resource allocation.

## Business Objectives

### Business Case 1: Daily Rentals by Day Category

**Objective:** Compare average daily bike rentals across Weekday, Weekend, and Holiday to identify differences in rental demand between day categories.

### Business Case 2: Weekday vs. Weekend Rentals Across Seasons

**Objective:** Examine how average daily bike rentals differ between Weekday and Weekend across seasons, excluding holidays, to identify seasonal variations in rental behavior.

### Business Case 3: Holiday vs. Non-Holiday Rentals Across Seasons

**Objective:** Compare average daily bike rentals between Holiday and Non-Holiday across seasons to understand whether holidays are associated with different rental patterns depending on the season.

## Dataset

The analysis uses the **Bike Sharing Dataset**, which contains daily bike rental records from the Capital Bikeshare system in Washington, D.C.

**Main Tables Used:**
- `day.csv` — Daily bike rental records, including rental counts, date information, seasonal indicators, and holiday and working-day classifications.

**Data Scope:**
- Period: 2011–2012
- Total Records: 731 daily observations
- Dataset: Daily bike rental data

## Tools & Technologies

- **Python** — Data analysis and processing
- **Pandas** — Data manipulation and aggregation
- **NumPy** — Numerical operations
- **Matplotlib** — Data visualization
- **Seaborn** — Statistical data visualization
- **Jupyter Notebook** — Interactive analysis environment
- **Tableau** — Dashboard development

## Analysis Workflow

1. **Import Libraries** — Import the required Python libraries for data analysis and visualization.
2. **Data Gathering** — Load the daily bike sharing dataset.
3. **Data Understanding** — Inspect the dataset structure, dimensions, data types, and descriptive statistics.
4. **Data Quality Assessment** — Check for missing values, duplicate records, and data type inconsistencies.
5. **Data Cleaning** — Convert the date column into the appropriate datetime format and ensure data consistency.
6. **Data Preparation** — Create mutually exclusive day categories: Weekday, Weekend, and Holiday. Exclude holidays from the Weekday vs. Weekend seasonal comparison.
7. **Exploratory Data Analysis (EDA)** — Analyze average daily rentals across day categories and seasonal conditions.
8. **Key Insights** — Summarize the main findings from each business case.
9. **Business Implications** — Translate the findings into recommendations for operational planning and resource allocation.

## Key Findings

### Business Case 1: Daily Rentals by Day Category

- Weekday recorded the highest average daily rentals at **4,584.82 rentals per day**.
- Weekend followed with an average of **4,389.69 rentals per day**.
- Holiday recorded the lowest average at **3,735.00 rentals per day**.
- The results indicate that average daily rental demand was higher on Weekday and Weekend than on Holiday.

### Business Case 2: Weekday vs. Weekend Rentals Across Seasons

- Weekday recorded higher average daily rentals than Weekend during **Fall, Spring, and Winter**.
- Weekend recorded higher average daily rentals during **Summer**, with approximately 5,160 rentals per day compared to 4,927 on Weekday.
- The largest difference between Weekday and Weekend occurred in **Spring**, with Weekday exceeding Weekend by approximately 450 rentals per day.
- These findings indicate that the relationship between day category and rental demand varies across seasons.

### Business Case 3: Holiday vs. Non-Holiday Rentals Across Seasons

- Holiday recorded higher average daily rentals than Non-Holiday only during **Fall**, with approximately 5,708 rentals per day compared to 5,643.
- Non-Holiday recorded higher average daily rentals during **Spring, Summer, and Winter**.
- The largest difference occurred in **Spring**, when Non-Holiday exceeded Holiday by approximately 953 rentals per day.
- The findings suggest that holiday rental patterns are not consistent across seasons.

## Dashboard Preview

### Interactive Dashboard

**[View the Interactive Dashboard on Tableau Public](https://public.tableau.com/app/profile/adin4572/viz/HolidayWorkingDayAnalysisBikeshareDataset/HolidayWorkingDayAnalysisBikeshareDataset)**

### Dashboard Screenshot

![Holiday and Working Day Analysis Dashboard](Dashboard/Holiday_and_Working_Day_Analysis_Bikeshare_Dataset.png)

## Business Implications

1. Prioritize bike availability and operational capacity on *Weekday* to accommodate the higher average rental activity.
2. Adjust operational planning based on seasonal differences between Weekday and Weekend rental demand.
3. Consider increasing bike availability during Summer Weekends, when average daily rentals exceed Weekday levels.
4. Evaluate seasonal demand patterns when planning resources for holidays, particularly during Spring, when the difference between Holiday and Non-Holiday rentals is most pronounced.
5. Use historical rental patterns across day categories and seasons to support demand forecasting and more efficient resource allocation.

## Repository Structure

```text
Holiday-and-Working-Day-Analysis/
├── README.md
├── Holiday and Working Day Analysis.ipynb
└── Dashboard/
    └── Holiday_and_Working_Day_Analysis_Bikeshare_Dataset.png
```

## Conclusion

This analysis shows that bike rental demand varies across day categories and seasons. Weekday records the highest overall average daily rentals, while seasonal comparisons reveal that Weekend demand can exceed Weekday demand during Summer. Holiday demand also varies by season, exceeding Non-Holiday demand only during Fall.

These findings highlight the importance of considering both day categories and seasonal patterns when planning bike availability and operational capacity.

## Project Category

Data Analysis | Exploratory Data Analysis (EDA) | Business Intelligence

**Dataset:** [Bike Sharing Dataset — UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/275/bike+sharing+dataset)
