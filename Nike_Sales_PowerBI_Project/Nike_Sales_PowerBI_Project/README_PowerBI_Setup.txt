Nike India Sales — Power BI Desktop Setup Guide
================================================

Two Ways to Open & Save as .PBIX in Power BI Desktop:
-----------------------------------------------------

Option A — Power BI Project (.pbip) [Recommended for Power BI Desktop 2024–2026+]
1. Extract "Nike_Sales_PowerBI_Project.zip" (or the Project/ folder from the Bundle ZIP).
2. Double-click "Nike_Sales_Dashboard.pbip" to open it in Microsoft Power BI Desktop.
   (.pbip uses official plain-JSON TMSL & Report definitions — no binary mashup stream!)
3. Point the "CsvFilePath" parameter (Transform Data -> Edit Parameters) to
   "Nike_Sales_Uncleaned_86ab2140.csv" (or click Refresh if it is in the same folder).
4. Press Ctrl+S or File -> Save As -> "Nike_Sales_Dashboard.pbix".

Option B — Power BI Template (.pbit)
1. Open "Nike_Sales_Dashboard.pbit" in Microsoft Power BI Desktop.
2. When prompted for "CsvFilePath", enter the full local path to
   "Nike_Sales_Uncleaned_86ab2140.csv" (e.g. C:\Users\You\Downloads\Nike_Sales_Uncleaned_86ab2140.csv).
3. Click "Load" — Power BI runs the Power Query cleaning steps and builds the model.
4. Press Ctrl+S to save as "Nike_Sales_Dashboard.pbix".
