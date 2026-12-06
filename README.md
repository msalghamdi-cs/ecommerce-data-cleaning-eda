# E-Commerce Data Cleaning & Sales Analysis

An end-to-end data cleaning, preparation, and exploratory data analysis (EDA) project completed as the final challenge of the **Data Handling Workshop** organized by the **Computing Club at Umm Al-Qura University**.

## Project Overview
Real-world transaction records often contain formatting errors, inconsistent labels, duplicates, and extreme values. This project inspects, cleans, and analyzes **2,081** invoice line records from a UK-based online retail store (`online_retail_challenge.csv`) to produce an analysis-ready dataset (`retail_prepared.csv`) and uncover country-level sales insights.

## Data Quality Issues Addressed
- **Text & Categorical Standardization:** Stripped leading/trailing whitespace, converted whitespace-only strings to `NaN`, and unified inconsistent labels across `Country` (e.g., `UK`, `united kingdom`, `UNITED KINGDOM` → `United Kingdom`) and `TransactionType` (`Purchase` / `Cancellation`).
- **Duplicate Removal:** Identified and removed **10** exact duplicate records.
- **Type & Date Parsing:** Cleaned unit strings (`'pcs'`) in `Quantity`, currency/comma symbols (`'£'`, `','`) in `UnitPrice`, and standardized **3** mixed timestamp formats in `InvoiceDate`.
- **Invalid Values vs. Real Business Outliers:** Removed **3** zero-quantity purchase lines, corrected **2** accidental negative unit prices and **1** decimal-point typo (`495.0` → `4.95` on `StockCode 22112`), while preserving legitimate furniture prices (`£110–£165`) and wholesale quantities (up to `1,488` units).
- **Context-Aware Imputation:** Recovered missing `Country` and `Description` values from matching `InvoiceNo`, `CustomerID`, and `StockCode` records, and retained guest checkouts (`CustomerID = 'Guest'`), resulting in **2,068** clean records.

## Key Insights (Top 5 Countries by Purchase Sales)
1. **Domestic Market Dominance:** The **United Kingdom** leads with **£35,227.73** (**52.29%** of valid-country purchase sales), exceeding the next four markets combined.
2. **Order Size vs. Transaction Count:** **Japan** ranks second (**£5,716.85**) across only **17** purchase lines, outperforming **France** (**£4,893.71** across 163 lines) and **Germany** (**£4,578.32** across 133 lines) due to bulk wholesale orders (median line value of **£120.96**).
3. **Net Sales Consistency:** After accounting for cancelled orders, the exact Top 5 country ranking remains unchanged (`United Kingdom`, `Japan`, `France`, `Germany`, `Australia`).

## Repository Structure
- `Data_Handling_Final_Project.ipynb` — Full Google Colab notebook (inspection, cleaning, feature creation, visualization, insights, and bonus monthly trend analysis).
- `online_retail_challenge.csv` — Raw dataset with intentional data quality issues.
- `retail_prepared.csv` — Cleaned and prepared dataset ready for downstream analysis.

## Tech Stack
- **Python** (`Pandas`, `NumPy`, `Matplotlib`)
- **Google Colab**
