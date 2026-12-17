# QuickBite Crisis Recovery Dashboard (Power BI)

An interactive Power BI dashboard for **QuickBite Express**, a fictional Bengaluru food-delivery start-up. In June 2025
it was hit by a food-safety scandal and a week-long delivery outage. The dashboard compares the **pre-crisis**,
**crisis** and **recovery** phases to show where customers, orders, ratings and restaurant sales were lost, and
which customers came back.

Built for the [Codebasics](https://codebasics.io) Resume Project Challenge #18
("Provide Insights for a Crisis Recovery to an Online Food Delivery Startup"). The problem statement and datasets
belong to Codebasics and are available from their challenge page, so they are not included here.

![Dashboard preview](images/dashboard_preview.png)

## What the dashboard shows

| Visual | Question it answers |
|---|---|
| Recovery Rate card | What share of pre-crisis customers ordered again during recovery? |
| Avg Order Value cards (pre-crisis vs crisis) | Did basket size change? |
| Total Orders by Month | When did orders drop, and have they come back? |
| Avg Star Rating by Month + gauge | How did customer satisfaction move? |
| Recovered vs Churned customers (donut) | How many pre-crisis customers were retained or lost? |
| Restaurant sales vs pre-crisis sales | Which partner restaurants lost the most sales? |
| Avg Delivery Time by city and phase | Did delivery performance (SLA) slip, and where? |
| Geographic Impact Analysis | Which cities lost the most orders? |
| Acquisition Channel Loyalty | Which channels (organic, paid, referral, social) brought the most loyal customers? |
| Pre-crisis vs crisis orders by cuisine | Which cuisines were hit hardest? |
| City and acquisition-channel slicers | Filter every visual by city and channel |

## Headline figures shown in the exported dashboard (`dashboard/Recovery_Dashboard.pdf`)

- **Recovery rate: 0.12**, meaning about 12% of pre-crisis customers placed an order in the recovery phase.
- **Average order value** fell from **330.57** before the crisis to **310.76** during it.
- **Monthly orders** ran at roughly 20K a month from January to May, then fell to under 10K from June and stayed
  there through September.
- **Average star rating** dropped from above 4 to around 2.5 after May.
- By cuisine, **North Indian** (22,439 pre-crisis orders) and **Biryani** (17,183) were the largest categories before
  the crisis.

## Data model

Star schema built from the challenge's CSV files (the data is not included in this repository):

| Table | Key columns |
|---|---|
| `fact_orders` | order_id, customer_id, restaurant_id, delivery_partner_id, order_timestamp, total_amount, is_cancelled, **Crisis_Phase** (calculated) |
| `fact_order_items` | order_id, menu_item_id, quantity, unit_price, item_discount, line_total |
| `fact_delivery_performance` | order_id, actual / expected delivery time, distance_km |
| `fact_ratings` | order_id, customer_id, restaurant_id, rating, review_text, sentiment_score |
| `dim_customer` | customer_id, signup_date, city, acquisition_channel |
| `dim_restaurant` | restaurant_id, restaurant_name, city, cuisine_type, partner_type |
| `dim_delivery_partner_` | delivery_partner_id, city, vehicle_type, employment_type, avg_rating |
| `dim_menu_item` | menu_item_id, restaurant_id, item_name, category, is_veg, price |

### Key DAX measures

```DAX
Total Orders        = COUNTROWS('fact_orders')
Cancellation Rate   = DIVIDE([Cancelled Orders], [Total Orders], 0)
Total Sales         = SUM('fact_orders'[total_amount])
Avg Order Value     = DIVIDE([Total Sales], [Total Orders])
Avg Delivery Time   = AVERAGE('fact_delivery_performance'[actual_delivery_time_mins])
Avg Star Rating     = AVERAGE('fact_ratings'[rating])
Recovered_Customers = pre-crisis customers who also ordered in the recovery phase
Churned_Customers   = [Pre_Crisis_Customers] - [Recovered_Customers]
Recovery Rate       = DIVIDE([Recovered_Customers], [Pre_Crisis_Customers], 0)
Sales Drop %        = DIVIDE([Total Sales] - [Rest_Pre_Crisis_Sales], [Rest_Pre_Crisis_Sales], 0)
```

## Repository structure

```
FoodDelivery-Crisis-Dashboard/
├── dashboard/
│   ├── QuickBite_Crisis_Recovery_Dashboard.pbit   Power BI template (report + model, no data)
│   └── Recovery_Dashboard.pdf                     static export of the dashboard
├── images/
│   └── dashboard_preview.png                      preview used in this README
└── README.md
```

## How to open it

1. Install [Power BI Desktop](https://www.microsoft.com/power-platform/products/power-bi/desktop) (Windows, free).
2. Get the challenge datasets (`fact_orders.csv`, `dim_customer.csv`, ...) from the Codebasics Resume Project
   Challenge #18 page.
3. Open `dashboard/QuickBite_Crisis_Recovery_Dashboard.pbit`. The template's queries point at the author's local
   folder, so when Power BI reports a missing file go to **Transform data → Data source settings → Change Source**
   and point each table at your copy of the CSV files, then **Refresh**.

To just look at the result, open `dashboard/Recovery_Dashboard.pdf`.

## Tools

Power BI Desktop, Power Query, DAX.
