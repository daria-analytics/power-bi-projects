# Channel Data Cleaning in Power BI

## Project Overview

This Power BI project focuses on cleaning, transforming, and preparing marketing channel data for further analysis.

The workflow includes combining multiple source files, cleaning data quality issues, removing outliers, creating additional date-related fields, connecting channel data with a manager reference table, and preparing the final dataset for reporting.

## Data Preparation

The project includes the following Power Query steps:

- combined multiple channel files from a folder into one dataset;
- removed unnecessary rows and columns;
- corrected data types;
- filtered problematic values;
- identified and removed outliers based on business rules;
- created separate month and weekday fields from the date;
- prepared a manager reference table for channel ownership.

Outliers were defined as rows where:

- sessions were below 1,000;
- Bounce Rate was above 98%.

![Power Query data cleaning](screenshots/data-cleaning-power-query.png)

## Data Model

The channel performance table was connected to the channel manager reference table using an active many-to-one relationship.

![Table relationship](screenshots/table-relationship.png)

## Final Report

The prepared dataset was used to build a matrix showing session volume by manager and month.

![Sessions by manager](screenshots/sessions-by-manager.png)

## Tools & Skills

- Power BI
- Power Query
- Data cleaning
- Data transformation
- Combining files from a folder
- Filtering and outlier removal
- Date transformations
- Data modeling
- Table relationships
- Matrix visualization

## Files

- `channel-data-cleaning.pbix` — Power BI project
- `screenshots/data-cleaning-power-query.png` — Power Query transformation workflow
- `screenshots/table-relationship.png` — table relationship
- `screenshots/sessions-by-manager.png` — final report

## Author

**Daria Sinitsina**  
Junior Data Analyst
