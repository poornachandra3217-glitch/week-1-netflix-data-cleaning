# Week 1 · Find and Clean the Data

This assignment prepares a historical Netflix catalog for analysis. The source has 8,807 rows and 12 columns. The cleaned data retains all 8,807 rows and has 14 columns.

- [Excel workbook](Week_1_Netflix_Data.xlsx) — raw data, cleaned data, and cleaning log.
- [Cleaning report](Week_1_Netflix_Data_Cleaning_Report.pdf) — dataset description, cleaning decisions, before-and-after screenshots, and five analysis questions.
- [Source dataset on Kaggle](https://www.kaggle.com/datasets/shivamb/netflix-shows) — Netflix Movies and TV Shows by Shivam Bansal.

The cleaning checks found no duplicate rows or title IDs. Missing fields were marked `Unknown`, three runtimes were moved from the rating column into duration, dates were standardized to YYYY-MM-DD, and duration was split into a whole-number value and a unit.
