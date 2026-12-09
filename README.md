# Olist E-Commerce Sales & Business Performance Analytics

An interactive Power BI project focused on analysing e-commerce sales, delivery performance, and customer insights using the Brazilian E-Commerce Public Dataset by Olist.

## 1. Business Context

Olist is a Brazilian e-commerce platform that connects small businesses with online marketplaces. Through Olist, merchants can sell their products across different sales channels and fulfil orders using Olist's logistics partners.

When a customer places an order, the seller is notified to prepare and fulfil the purchase. After delivery, customers can provide feedback through a satisfaction survey, including a review score and written comments.

This business model creates opportunities to analyse different aspects of e-commerce operations, from sales transactions and payment behaviour to delivery efficiency and customer satisfaction.

## 2. Dataset Overview

**Dataset:** Brazilian E-Commerce Public Dataset by Olist  
**Source:** [Kaggle - Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)  
**Data Period:** 2016–2018  
**Volume:** Approximately 100,000 orders  
**Geographic Coverage:** Brazil

The dataset contains anonymised real commercial data from orders placed through Olist's online marketplace operations.

It provides information across multiple business dimensions, including:

- Order details and order status
- Product prices and freight costs
- Customer and seller locations
- Payment methods and transaction values
- Product categories and attributes
- Customer reviews and satisfaction scores
- Geolocation information based on Brazilian postal codes

### Dataset Structure

| Dataset | Description |
|---|---|
| `olist_orders_dataset.csv` | Order status and purchase, approval and delivery dates |
| `olist_order_items_dataset.csv` | Products purchased, seller information, prices and freight values |
| `olist_customers_dataset.csv` | Customer identifiers and location information |
| `olist_sellers_dataset.csv` | Seller identifiers and location information |
| `olist_products_dataset.csv` | Product attributes and category information |
| `olist_order_payments_dataset.csv` | Payment methods, instalments and payment values |
| `olist_order_reviews_dataset.csv` | Customer review scores and written feedback |
| `olist_geolocation_dataset.csv` | Brazilian postal codes and geographical coordinates |
| `product_category_name_translation.csv` | Portuguese-to-English product category translations |

**Data Considerations:**

- A single order may contain multiple items.
- Items within the same order may be fulfilled by different sellers.
- Customer and seller location information can be used to explore geographical patterns.
- The dataset has been anonymised, and references to companies and partners in review text have been replaced with fictional names.

## 3. Project Objectives

The main objective of this project is to transform raw e-commerce data into meaningful business insights through an interactive Power BI report.

The analysis focuses on three key areas:

- **Sales Performance:** Understand sales trends, order activity and geographical sales distribution.
- **Logistics Performance:** Evaluate delivery efficiency and identify potential delivery issues.
- **Customer Insights:** Explore customer satisfaction, purchasing behaviour and review patterns.

## 4. Dashboard Pages

### Page 1: Sales Performance Overview

Provides an overview of overall e-commerce sales performance, seller activity and geographical sales distribution.

**Key areas of analysis:**

- **Overall Sales Performance:** Monitor key business KPIs, including Total Sales, Total Orders, Average Order Value (AOV) and Active Sellers, with Year-over-Year (YoY) comparisons and previous-year reference values.
- **Monthly Sales Trends:** Track monthly sales performance by comparing current-year results against the previous year to identify sales growth patterns and historical trends.
- **Seller Growth & Sales Productivity:** Track monthly active seller growth alongside average sales per active seller to evaluate seller expansion and sales productivity over time.
- **Monthly Order Trends:** Compare monthly order volumes against the previous year to identify YoY growth patterns and changes in order activity.
- **Geographical Sales Distribution:** Compare current-year and previous-year sales across Brazilian states, with geographical mapping to visualise sales concentration and distribution by state.

### Page 2: Logistics and Delivery Performance

Focuses on order fulfilment, delivery efficiency and seller shipping performance across different geographical regions.

**Key areas of analysis:**

- **Delivery Performance KPIs:** Monitor key logistics metrics, including Average Delivery Days, On-Time Delivery Rate, Average Freight per Order, Delivered Orders and Seller Shipping Compliance, with YoY comparisons and previous-year reference values.
- **Actual vs. Estimated Delivery Time:** Compare actual delivery times against estimated delivery times to evaluate delivery performance and identify differences in delivery timelines.
- **Delivery Efficiency Across States:** Analyse delivered order volumes alongside late delivery rates across Brazilian states to identify geographical differences in delivery performance.
- **Freight Cost Distribution:** Compare average freight costs per order across Brazilian states to identify customer destinations with higher delivery costs.
- **Delivery Volume Trends:** Track delivered order volumes over time to understand monthly delivery activity and operational workload.
- **Seller Shipping Compliance:** Monitor seller shipping compliance trends to assess changes in sellers' ability to meet their shipping deadlines.

### Page 3: Customer Satisfaction and Product Insights

Explores customer experience, purchasing behaviour, payment preferences and product category performance.

**Key areas of analysis:**

- **Customer Experience KPIs:** Monitor key customer metrics, including Average Review Score, 1-Star Review Rate, Unique Customers, Repeat Customer Rate and Average Items per Order, with YoY comparisons and previous-year reference values.
- **Customer Distribution by State:** Analyse the distribution of unique and repeat customers across Brazilian states to understand geographical differences in customer purchasing patterns.
- **Top Product Categories by Order Volume:** Identify the top 10 or 20 product categories based on order volume to highlight popular categories and purchasing demand.
- **Customer Payment Preferences:** Examine order volume, payment method distribution and average instalments across different payment types to understand customer payment preferences.
- **Customer Satisfaction by Product Category:** Compare review scores, negative feedback and order volumes across product categories to explore relationships between product demand and customer satisfaction.

## 5. Project Files

All project resources are available in this repository:

| Resource | Description |
|---|---|
| [Power BI Report](Power%20BI%20Report/) | Access and download the Power BI report (.pbix) |
| [Dashboard Screenshots](Dashboard%20Screenshots/) | View screenshots of all three dashboard pages |
| [Dataset](Dataset/) | Explore the original CSV files used in this project |

## 6. Tools & Technologies

| Tool / Technology | Application |
|---|---|
| Power BI Desktop | Interactive dashboard development and data visualisation |
| Power Query | Data cleaning and transformation |
| DAX | Measures, KPI calculations and analytical metrics |
| Data Modelling | Table relationships and data organisation |

## 7. Repository Structure

```text
sales-performance-analytics/
│
├── Dashboard Screenshots/
│   ├── Sales Performance Overall.png
│   ├── Logistics and Delivery Performance.png
│   └── Customer and Product Insights.png
│
├── Dataset/
│   └── olist_customers_dataset.csv
│   └── olist_geolocation_dataset.csv
│   └── olist_order_items_dataset.csv
│   └── olist_order_payments_dataset.csv
│   └── olist_order_reviews_dataset.csv
│   └── olist_orders_dataset.csv
│   └── olist_products_dataset.csv
│   └── olist_sellers_dataset.csv
│
├── Power BI Report/
│   └── dashboard.pbix
│
└── README.md
```

## 8. Data Source & Acknowledgement

The dataset used in this project was originally published by Olist on Kaggle.

**Dataset Source:**  
[Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)

Credit and acknowledgement go to Olist for making this dataset publicly available for data analysis and learning purposes.

**Dataset Licence:** CC BY-NC-SA 4.0 (Attribution-NonCommercial-ShareAlike 4.0 International).

## 9. Disclaimer

This project was developed for portfolio and learning purposes. The analysis and visualisations are independently created using the publicly available Olist dataset.
