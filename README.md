# E-commerce Sales Trend Analysis using Python

A beginner-friendly data analysis project exploring the public **Sample Superstore** dataset to uncover revenue and profit trends, category and regional performance, customer segmentation, Pareto concentration, and actionable business recommendations.

## Project Structure
- `sales_analysis.ipynb` — Complete Jupyter Notebook with data exploration, feature engineering, business analysis, pivot tables, Pareto analysis, and visualizations.
- `business_brief.md` — One-page executive summary of key findings, recommendations, and limitations.
- `requirements.txt` — Python dependencies (`pandas`, `numpy`, `matplotlib`, `seaborn`, `jupyter`, `openpyxl`, `ipykernel`).
- `charts/` — High-resolution PNG charts exported from the notebook:
  - `01_monthly_sales_trend.png`
  - `02_sales_by_category.png`
  - `03_top_10_customers.png`
  - `04_regional_sales_comparison.png`
  - `05_customer_pareto_chart.png`
  - `06_monthly_profit_trend.png`

## Dataset Source
- **Sample Superstore Dataset:** `https://raw.githubusercontent.com/leonism/sample-superstore/master/data/superstore.csv`

## Setup & Execution
```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
jupyter nbconvert --to notebook --execute --inplace sales_analysis.ipynb
```
