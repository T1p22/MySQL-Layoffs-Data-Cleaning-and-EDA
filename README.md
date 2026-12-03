# MySQL Global Layoffs Data Cleaning & Exploratory Data Analysis

## Business Objective
Transform raw, unstandardized global workforce layoff records into a clean analytical table in MySQL, then query the production dataset to identify layoff patterns across industries, countries, company stages, and timeframes.

## Dataset & Tools
* **Dataset:** Global Tech & Corporate Layoffs (`layoffs.csv`)
* **Tools:** MySQL Workbench, SQL (CTEs, Window Functions, Self-Joins, Aggregate Functions)

## Stage 1: Data Cleaning Workflow
* **Staging Table Isolation:** Created a working staging copy of the raw dataset to preserve source data integrity.
* **Deduplication:** Identified and removed exact duplicate records using `ROW_NUMBER()` partitioned across company, location, industry, total laid off, percentage laid off, date, stage, country, and funds raised.
* **Standardization:** Trimmed leading/trailing whitespace, consolidated inconsistent industry labels (e.g., Crypto variants), and normalized country names (`United States.` to `United States`).
* **Type Casting:** Converted text-formatted date strings into proper MySQL `DATE` types via `STR_TO_DATE()`.
* **Null & Blank Imputation:** Populated missing industry fields using self-joins on matching company and location records, and removed unrecoverable rows lacking both layoff headcount and percentage metrics.

## Stage 2: Exploratory Data Analysis (EDA)
* **Scale & Severity:** Queried maximum single-event layoffs and companies with 100% workforce reductions ranked by capital raised.
* **Segment Breakdown:** Aggregated total layoffs across company, industry, country, calendar year, and funding stage (`Post-IPO`, `Series B`, etc.).
* **Time-Series Rolling Totals:** Built monthly layoff aggregations with a rolling cumulative sum using CTEs and window functions (`SUM() OVER()`).
* **Annual Top-5 Rankings:** Ranked the top five companies by total layoffs per calendar year using `DENSE_RANK()` partitioned by year.
