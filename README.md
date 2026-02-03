# forestwjl.github.io
Power BI dashboard for E-commerce + Python modeling for HDB resale price projects with actionable business insights
# 1) Power BI — E-commerce Revenue & Discount Profitability Dashboard

## Overview
Interactive Power BI dashboard to identify top revenue markets, blockbuster products, customer segments, seasonality patterns, and discount strategies that maximize profitability.

## Key Questions
- Which countries contribute the most revenue?
- Which products are the top revenue drivers (“blockbusters”)?
- How does revenue vary by customer segment (gender, age, income level)?
- What seasonal patterns affect revenue?
- Which discount band produces the best profitability?

## Proxy Profit Logic
COGS was not provided, so the dashboard uses **proxy profit**:
**Proxy Profit = Revenue − Shipping Cost − Tax**

## Key Finding
Highest proxy profit was observed at the **0–10% discount band (61.7M)**, suggesting lighter discounting produced stronger profitability in this dataset.

## Dashboard Features
- KPI cards, trends, ranked visuals, treemap, scatter/heatmap/map
- Slicers and drill-through for self-serve analysis by market/product/segment/time/discount band

## Live Dashboard
https://forestwjl.github.io/Data-analysis-PowerBI/


# 2) Python — Resale Price Trend & Driver Modeling

## Overview
This project analyzes resale transaction data to (1) explain price trends over time and (2) predict resale prices while identifying the key drivers behind price differences.

## Key Questions
- How have resale prices changed over time?
- Which attributes most impact resale price (e.g., floor level, proximity to MRT, flat model)?
- Which model predicts prices most accurately?

## Approach
- Performed data cleaning and exploratory analysis with clear visual storytelling (trends, distributions, maps, heatmaps, scatterplots).
- Trained and compared 3 regression models:
  - Linear Regression
  - Decision Tree Regressor
  - Random Forest Regressor
- Evaluated models using **R²** (higher is better) and **RMSE** (lower is better).

## Result Summary
Random Forest performed best (highest R² and lowest RMSE), suggesting the data contains non-linear relationships that tree-based ensembles capture well.

## Live Showcase
- GitHub Pages (Notebook + Slides): https://forestwjl.github.io/Data-analysis-Python-Prediction/
- Notebook (HTML): https://forestwjl.github.io/Data-analysis-Python-Prediction/Python_prediction.html
- Notebook (GitHub): Python_prediction.ipynb
- Slides: Python_prediction.pptx
