# Capstone Project 2: Nike India Sales — Power BI Analytics Dashboard

## 1. Project Overview
An end-to-end **Power BI Business Intelligence & Data Cleaning project** analyzing **Nike India Sales** data. The project includes both raw (`Nike_Sales_Uncleaned.csv`) and cleaned (`Nike_Sales_Cleaned.csv`) datasets, a custom Nike dashboard theme (`Nike_Dashboard_Theme.json`), a Power BI Desktop workbook (`Nike_Sales_Dashboard.pbix`), and the full **Power BI Project (`.pbip`)** + **Template (`.pbit`)** source files.

## 2. Folder Structure
- `Nike_Sales_Dashboard.pbix` — Ready-to-open Power BI Desktop report file.
- `Nike_Sales_PowerBI_Project.zip` — Packaged Power BI Project archive.
- `Nike_Sales_PowerBI_Project/Nike_Sales_PowerBI_Project/` — Extracted source files:
  - `Nike_Sales_Dashboard.pbip` — Power BI Project entry point (plain-JSON TMSL & Report definitions).
  - `Nike_Sales_Dashboard.pbit` — Power BI Template file.
  - `Nike_Sales_Dashboard.Report/` & `Nike_Sales_Dashboard.SemanticModel/` — Report layout and semantic model definitions.
  - `Nike_Dashboard_Theme.json` — Custom Nike-branded color & styling theme.
  - `Nike_Sales_Cleaned.csv` & `Nike_Sales_Uncleaned.csv` — Cleaned and raw sales datasets.
  - `README_PowerBI_Setup.txt` — Detailed `.pbip` and `.pbit` setup instructions.

## 3. How to Run
- **Quickest**: Open `Nike_Sales_Dashboard.pbix` directly in **Microsoft Power BI Desktop**.
- **From Source (`.pbip`)**: Open `Nike_Sales_PowerBI_Project/Nike_Sales_PowerBI_Project/Nike_Sales_Dashboard.pbip` in Power BI Desktop, verify the `CsvFilePath` parameter if prompted, and click **Home → Refresh**.
