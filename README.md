# 🍕 Pizza Delivery SLA Dashboard

**Why are pizza orders late, and what should the business change?**

An end-to-end MIS and data analysis project built with Excel for the web and Power BI.

![Overview](Screenshot 2026-12-26 185204.png)

## 📌 Summary

| Total orders | Late orders | Late rate | Avg delivery time |
|:---:|:---:|:---:|:---:|
| 1,004 | 210 | 20.9% | 29.49 min |

- **Period:** January 2024 to July 2026
- **Restaurants:** 5
- **SLA rule:** an order is late if delivery takes more than 30 minutes

## 🛠️ Tools and skills

| Tool | Used for |
|---|---|
| Excel for the web | MIS report, `COUNTIFS`, `AVERAGEIF`, `XLOOKUP`, PivotTables, EDA |
| Power Query | Data cleaning and new columns |
| Power BI and DAX | Measures and a 3-page interactive dashboard |

## 🔄 Workflow

1. **Cleaning:** standardised restaurant names, trimmed text, checked data types, added distance bands and traffic sort order.
2. **Analysis:** summarised delivery time and distance, and built a traffic × distance matrix.
3. **MIS report:** tracked KPIs and restaurant performance.
4. **Dashboard:** built Overview, Root Cause and Restaurant Scorecard pages.

## 📊 Dashboard

### Root Cause
![Root Cause](Screenshot 2026-12-26 185218.png)

### Restaurant Scorecard
![Restaurant Scorecard](Screenshot 2026-12-26 185228.png)

## 🔍 Key findings

1. **All 149 orders over 7 km were late.** They make up 71% of all late orders.
2. **High-traffic orders were 50.3% late**, but they also tended to travel farther.
3. **Distance and delivery time are strongly correlated** (r = 0.91).
4. **Overall rankings can mislead.** Papa John's has the lowest late rate (12.7%) but the highest in the 5.1–7 km band (20 of 43 orders late).

## ✅ Recommendations

- Test a longer promised time or a delivery limit for orders beyond 7 km.
- Review 5.1–7 km deliveries at Papa John's and Domino's.
- Compare restaurants within the same distance band.

## ⚠️ Limitations

- No price, revenue or profit data.
- Order volume is uneven across months, and July 2026 covers only 7 days.
- 17 rows match another row except for Order ID. They were kept.
- These are patterns in the data and do not prove cause.

## 📁 Files

| File | Description |
|---|---|
| `Pizza_Analysis.xlsx` | Data, MIS report, PivotTables, EDA and insights |
| `Pizza_Dashboard.pbix` | Power BI dashboard (open in Power BI Desktop) |
| `overview.png`, `root_cause.png`, `scorecard.png` | Dashboard screenshots |
