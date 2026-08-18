# Transactional Market Basket Analysis

## Project Overview

This project analyses e-commerce transaction data using **Market Basket Analysis** to identify frequently purchased product combinations and discover relationships between product sub-categories. The analysis is performed with **Python, PySpark, and FP-Growth**, while **Power BI** is used to present the results in an interactive dashboard.

## Objective

- Transform transaction-line data into order-level baskets.
- Identify frequently purchased product sub-category combinations.
- Generate association rules using support, confidence, and lift.
- Find actionable cross-selling and product-bundling opportunities.
- Visualise basket patterns and association-rule performance in Power BI.

## Tools Used

**Python**  
Data preparation, validation, transformation, and analytical processing.

**PySpark**  
Large-scale data processing and transaction basket creation.

**FP-Growth**  
Frequent itemset mining and association-rule analysis.

**Google Colab**  
Environment used to run the Python and PySpark workflow.

**Power BI**  
Interactive dashboard and visualisation of market basket results.

## Workflow Process

### Raw Data
E-commerce transaction data in CSV format containing order, customer, product, pricing, shipping, and payment information.

### Data Cleaning
Standardise text and date fields, cast data types, remove duplicate records, filter invalid transactions, and validate order consistency.

### Transformation
Create one basket for each `order_id`, use `sub_category` as the basket item, generate basket-level metrics, and prepare Power BI-ready tables.

### Analysis
Apply FP-Growth to identify frequent itemsets and association rules, then evaluate the results using support, confidence, and lift.

### Visualization
Build a Power BI dashboard to explore basket size, frequent itemsets, association-rule quality, and actionable cross-selling opportunities.

## Dataset

The dataset contains **20,000 transaction-line records** with **21 fields** covering order, customer, product, pricing, shipping, and payment information.

- **Transaction period:** 1 January 2026 – 1 June 2026
- **Basket definition:** one `order_id` = one basket
- **Item level:** `sub_category`
- **Unique transactions:** 12,300
- **Multi-item baskets:** 2,300
- **Multi-item basket rate:** 18.70%
- **Average distinct sub-categories per basket:** 1.3682
- **Average basket revenue:** 77,626.48

Main fields include `order_id`, `order_date`, `customer_id`, `product_id`, `product_name`, `category`, `sub_category`, `brand`, `quantity`, `unit_price`, `discount`, `shipping_cost`, `total_sales`, and `payment_method`.

## Insights

- **Furniture** is the most frequently purchased sub-category with **2,746 occurrences**, followed by **Footwear (2,684)**, **Kitchen (2,656)**, and **Clothing (2,636)**.
- **Furniture + Kitchen** is one of the most frequent product combinations with approximately **6.31% support**.
- **Clothing + Footwear** also shows a strong co-purchase pattern with approximately **6.23% support**.
- **Accessories + Laptop + Mobile** appears as a notable three-item combination with approximately **3.76% support**.
- The strongest association is **Laptop + Mobile → Accessories**, with **81.66% confidence** and **5.02 lift**, indicating a strong cross-selling opportunity.
- The model generated **36 frequent itemsets**, **82 association rules**, **38 strong positive rules**, and **30 actionable rules**.
