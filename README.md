# Olist E-Commerce Sales & Delivery Dashboard (Power BI)

Interactive 2-page Power BI dashboard analyzing Brazilian e-commerce orders (2016–2018).

## Dashboard Preview
![Executive Summary](screenshots/01-Executive Summary.png)
![Delivery & Payments](screenshots/02-Delivery & Payments.png)

[Download full dashboard (PDF)](Olist_Sales_Dashboard.pdf)

## Data Source
[Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce?resource=download) (Kaggle)

## What I Did
- Cleaned and transformed 6 tables in Power Query
- Built a data model with relationships and a date table
- Wrote DAX measures:Total Sales , Avg Order Value, Total Customers, Late Delivery %, Avg Delivery Days,Total Orders
- Designed an interactive dashboard with slicers

## Key Insights
- São Paulo (SP) leads sales by a wide margin
- Late deliveries peaked in Nov 2017 and Feb–Mar 2018
- Credit card is the dominant payment method

## Notes
- total item value = product price + freight value
- Customers counted by `customer_unique_id`
- Delivery-days chart excludes states with fewer than 100 delivered orders
- The .pbix file is not included due to file size; the PDF and screenshots show the final result.

## Tools
Power BI Desktop, Power Query, DAX

