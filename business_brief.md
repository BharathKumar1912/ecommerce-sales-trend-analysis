# Business Brief: E-commerce Sales Trend Analysis (2015–2018)

## Executive Summary
An analysis of the Sample Superstore dataset (2015–2018) shows **$2,297,200.86 in total sales (revenue)** and **$286,397.02 in total profit**, representing an **overall profit margin of 12.47%** across **5,015 unique orders** and **793 unique customers**. While annual revenue grew from **$484,247.50 (2015)** to **$733,215.26 (2018)**, profitability varies sharply by product category and region—most notably, **Furniture** generates **$741,999.80** in sales but only **$18,451.27** in profit (**2.49% margin**).

---

## Key Numerical Findings
- **Total Sales (Revenue):** $2,297,200.86
- **Total Profit:** $286,397.02
- **Overall Profit Margin:** 12.47%
- **Unique Customers:** 793 | **Unique Orders:** 5,015
- **Customer Pareto (Top 20%):** The top 20% of customers (159 customers) account for **48.15%** of total revenue—meaning the 80/20 rule does **not** strictly apply here; revenue is distributed across a broad customer base.

---

## Revenue & Profit Trends
- **Yearly Growth:** Sales dipped slightly from **$484,247.50** (2015) to **$470,532.51** (2016), then grew strongly to **$609,205.60** (2017) and **$733,215.26** (2018). Profit grew every single year: **$49,543.97** (2015) → **$61,618.60** (2016) → **$81,795.17** (2017) → **$93,439.27** (2018).
- **Seasonality:** Monthly sales and profit consistently peak in **Q4 (September–December)**, making holiday/year-end demand the primary seasonal driver.

---

## Best-Performing Categories & Regions
| Category | Sales ($) | Profit ($) | Profit Margin (%) |
|---|---:|---:|---:|
| **Technology** | $836,154.03 | $145,454.95 | 17.40% |
| **Office Supplies** | $719,047.03 | $122,490.80 | 17.04% |
| **Furniture** | $741,999.80 | $18,451.27 | 2.49% |

- **Regions:** **West** leads with **$725,457.82** in sales and **$108,418.45** in profit (14.94% margin), followed by **East** (**$678,781.24** sales, **13.48%** margin), **Central** (**$501,239.89** sales, **7.92%** margin), and **South** (**$391,721.90** sales, **11.93%** margin).
- **Segments:** **Consumer** drives the most revenue (**$1,161,401.34**, 11.55% margin), followed by **Corporate** (**$706,146.37**, 13.03% margin) and **Home Office** (**$429,653.15**, 14.03% margin).

---

## Most Valuable Customers
The top 3 customers by sales are:
1. **Sean Miller:** $25,043.05 in sales, **-$1,980.74** in profit (illustrating that high revenue does not guarantee profit).
2. **Tamara Chand:** $19,052.22 in sales, **$8,981.32** in profit.
3. **Raymond Buch:** $15,117.34 in sales, **$6,976.10** in profit.

---

## Five Actionable Recommendations
1. **Expand Technology & Office Supplies:** Both categories deliver >17% profit margins. Prioritize inventory and promotional spend here to maximize profit growth.
2. **Audit Furniture Discounting & Pricing:** Furniture generates $741,999.80 in revenue but only a 2.49% margin. Review discount caps and shipping costs on bulky items rather than chasing volume.
3. **Prepare Inventory & Staffing for Q4 Peaks:** Consistently higher sales in September–December warrant earlier inventory replenishment and seasonal marketing campaigns.
4. **Target Profitable Retention (Not Just High-Spend Accounts):** Because Sean Miller generated -$1,980.74 in profit despite $25,043.05 in sales, segment VIP loyalty perks by **profitability** as well as revenue, while nurturing the broad 80% base that drives 51.85% of sales.
5. **Investigate Central Region Margin Gap:** Central has the lowest regional profit margin (**7.92%** vs. **14.94%** in West). Audit discount rates and product mix in Central to bring margins closer to East and West.

---

## Dataset Source & Limitations
- **Source:** Public Sample Superstore dataset (`https://raw.githubusercontent.com/leonism/sample-superstore/master/data/superstore.csv`). No private customer data was used.
- **Limitations:** The raw CSV contains 10,800 rows, including 806 rows with missing order/sales fields and 504 exact duplicate rows. Additionally, this dataset lacks customer acquisition cost (CAC), marketing spend, and return rates, so observed patterns show **correlation, not causation**.
