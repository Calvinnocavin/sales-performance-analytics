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

Provides an overview of overall e-commerce sales performance and business activity.

Key areas of analysis:
- Total sales and order performance
- Average order value (AOV)
- Active seller performance
- Sales distribution across Brazilian states
- Historical sales trends

### Page 2: Logistics & Delivery Performance

Focuses on order fulfilment and delivery efficiency.

Key areas of analysis:
- Average delivery time
- On-time delivery rate
- Actual versus estimated delivery performance
- Delivery performance across different states
- Freight costs and their distribution

### Page 3: Customer Satisfaction & Product Insights

Explores customer experience and purchasing patterns.

Key areas of analysis:
- Average customer review score
- Distribution of review ratings
- Low-rating review analysis
- Unique customer and repeat purchase patterns
- Average items per order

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
