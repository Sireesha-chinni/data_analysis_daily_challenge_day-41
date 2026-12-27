# Financial Performance Dashboard (Power BI)

Day 41 Power BI coding challenge (finance domain): analyzing company performance to find profit drivers, loss areas and growth opportunities.

<img width="1337" height="745" alt="image" src="https://github.com/user-attachments/assets/4171a2d8-7094-4788-94fd-ac421bd177eb" />


## Dataset

`Financial_Data.xlsx` contains 120 rows of **synthetic** practice data for 2024.

| Column | Description |
|---|---|
| Date | Transaction date |
| Region | North, South, East, West |
| Product | Loan, Credit Card, Insurance |
| Revenue, Cost, Profit | Amounts in ₹ (Profit = Revenue − Cost) |
| Discount | Discount rate |
| Customer_Type | New or Existing |

## Dashboard

- **KPI cards:** Total Revenue, Total Profit, Profit Margin %, Top Product
- **Charts:** Profit by Region, Revenue and Profit by Product, Revenue Trend, Profit by Customer Type
- **Slicers:** Region, Product, Customer Type

## DAX

Calculated columns:

```DAX
Profit Margin = DIVIDE(Financial_Data[Profit], Financial_Data[Revenue])
Discount Value = Financial_Data[Revenue] * Financial_Data[Discount]
Loss Flag = IF(Financial_Data[Profit] < 0, "Loss", "Profit")
```

Measures:

```DAX
Total Revenue = SUM(Financial_Data[Revenue])
Total Profit = SUM(Financial_Data[Profit])
Profit Margin % = DIVIDE([Total Profit], [Total Revenue])

Top Product =
CONCATENATEX(
    TOPN(1, VALUES(Financial_Data[Product]), [Total Revenue], DESC),
    Financial_Data[Product], ", "
)
```

## Key insights

| Question | Finding |
|---|---|
| Overall performance | Revenue ₹68.38 lakh, profit ₹15.45 lakh, margin 22.6% |
| Highest-profit region | South (₹4.27 lakh) |
| High revenue but low profitability | Loan: highest revenue, lowest margin (14.4%) |
| Discount impact | Margin falls from 29.5% at 0% discount to 8.8% at 20% |
| More profitable customer type | Existing (₹10.72 lakh vs ₹4.73 lakh from New) |
| Monthly revenue trend | Fluctuates through the year, peaking in August (₹9.37 lakh) |

## Opportunities

- Review Loan pricing and costs to improve its margin.
- Limit high discounts, especially 15–20%.
- Grow Insurance, which has the strongest margin (36.2%).

## How to run

1. Download the `.pbix` and `Financial_Data.xlsx` files.
2. Open the `.pbix` in Power BI Desktop.
3. To refresh, update the file path under **Transform data → Data source settings**.
