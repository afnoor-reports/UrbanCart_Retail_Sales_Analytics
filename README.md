# UrbanCart Retail Sales Analytics | SQL

## 1. Purpose of the Analysis

UrbanCart is a growing online retail shop that serves customers across 10 cities in Bangladesh. The management team wants to make better decisions using data. This project analyzes UrbanCart's transactional data from **September to December 2025** to support four business goals:

- **Increase revenue** by finding the best cities, categories and products
- **Improve product bundling and recommendations** by finding products that are bought together
- **Understand customer behavior** through purchasing patterns, cancellations and customer loyalty
- **Optimize inventory and payment methods** by spotting stock risks and payment preferences

The analysis answers **25 business questions**. All results were produced using **SQL (PostgreSQL)**. Excel was used only to organize the query outputs, and PowerPoint was used to present the insights.

---

## 2. Database Design (ER Diagram)

The database has **5 tables**: 2 dimension tables (descriptive data) and 3 fact tables (transaction data).

<img src="1.%20ER%20Diagram%20of%20Urban%20Cart.jpg" alt="UrbanCart ER Diagram" width="800">

### What each table stores

| Table | Type | What it stores | Key columns and example values |
| --- | --- | --- | --- |
| `dimcustomers` | Dimension | One row per customer | `customer_id`, `full_name`, `gender` (Male / Female), `email`, `phone`, `city` (e.g. Barishal, Dhaka), `created_at` (account creation date) |
| `dimproduct` | Dimension | One row per product (41 products) | `product_id`, `product_name` (e.g. Power Bank 10000mAh), `category` (12 categories such as Grocery, Fashion, Electronics), `unit_price`, `stock` |
| `factorders` | Fact | One row per order (1,200 orders) | `order_id`, `customer_id`, `order_date` (Sep to Dec 2025), `status` (Completed / Pending / Cancelled) |
| `factorderitems` | Fact | One row per product line inside an order | `order_item_id`, `order_id`, `product_id`, `quantity` |
| `factpayment` | Fact | One payment record per order | `payment_id`, `order_id`, `payment_method` (COD, bKash, Nagad, Debit Card, Credit Card) |

### How the tables are connected

- `dimcustomers` → `factorders` through `customer_id` (one customer can place many orders)
- `factorders` → `factorderitems` through `order_id` (one order can contain many items)
- `factorders` → `factpayment` through `order_id` (each order has a payment record)
- `dimproduct` → `factorderitems` through `product_id` (one product can appear in many orders)

### Data types

| Data Type | Columns |
| --- | --- |
| VARCHAR (text) | All IDs, names, gender, email, phone, city, category, status, payment method |
| INT (integer) | `unit_price`, `stock`, `quantity` |
| DATE | `created_at`, `order_date` |

> Revenue is not stored in any table. It is calculated in SQL as `quantity × unit_price` by joining `factorderitems` with `dimproduct`.

### Data summary

| Item | Summary |
| --- | --- |
| Analysis period | September to December 2025 |
| Total orders | 1,200 |
| Customers | About 100 |
| Cities | 10 |
| Product categories | 12 |
| Unique products | 41 |
| Order statuses | Completed, Pending, Cancelled |
| Payment methods | COD, bKash, Nagad, Debit Card, Credit Card |

---

## 3. Key Results

### 3.1 Business Overview

**Q1. Total orders**

<img src="2.%20Total%20Orders.jpg" alt="Total Orders" width="300">

**Q3. Percentage of customers using Gmail**

<img src="4.%20Gmail%20User%28%25%29.jpg" alt="Gmail Users" width="300">

**Q6. Total revenue**

<img src="6.%20Total%20Revenue.jpg" alt="Total Revenue" width="300">

**Q9. Average order value and average basket size**

<img src="9.%20Avg%20Order%20Value%20%26%20Avg%20Basket%20Size.jpg" alt="AOV and Basket Size" width="400">

UrbanCart received **1,200 orders** and generated a total revenue of **2,245,122**. The average order value is about **1,870**, and customers buy about **4 items** per order. Most customers use a Gmail account.

### 3.2 Sales Trends and Cities

**Q2. Cities with the highest orders and revenue**

<img src="3.%20Citis%20wise%20orders%20%26%20revenue.jpg" alt="City wise orders and revenue" width="700">

**Q4. Monthly trend of total orders**

<img src="5.%20Monthly%20Trend%20of%20Total%20Orders.jpg" alt="Monthly trend of orders" width="700">

Barishal had the most orders (173) and the highest revenue (318,460), followed by Sylhet and Chattogram. Dhaka, the capital, produced relatively few orders. Monthly orders were: September 243, October 413, November 371 and December 173 (partial month), so **October was the peak month**.

### 3.3 Products and Categories

**Q7. Revenue by category**

<img src="7.%20Category%20Wise%20revenue.jpg" alt="Category wise revenue" width="700">

**Q8. Top 15 products by revenue**

<img src="8.%20Top%2015%20products%20with%20max%20Revenue.jpg" alt="Top 15 products by revenue" width="700">

Fashion, Grocery, Electronics, Beverages and Personal Care are the top revenue categories. Dairy, Home Care and Poultry contribute the least. **Power Bank 10000mAh**, **Nazirshail Rice 5kg**, **Ladies Bag** and **Miniket Rice 5kg** are the highest revenue products.

### 3.4 Inventory Risk

**Q10. Products with high sales volume but low stock**

<img src="10.%20Products%20With%20High%20Sales%20Volume%20but%20Low%20Stock.jpg" alt="High sales and low stock products" width="700">

Power Bank 10000mAh has sold 320 units but only 90 units remain in stock. Men's Wallet, Ladies Bag, Horlicks 500g and Bru Coffee 200g also have high demand with low stock and need quick replenishment.

### 3.5 Customer Cancellations

**Q12. Cancellation rate by city**

<img src="12.1%20Cancellation%20Rate%20By%20Cities.jpg" alt="Cancellation rate by city" width="700">

**Q12. Cancellation rate by customer**

<img src="12.2%20Customers%20Cancellation%20Rate%20.jpg" alt="Customer cancellation rate 1" width="700">

<img src="12.3%20Customers%20Cancellation%20Rate.jpg" alt="Customer cancellation rate 2" width="700">

<img src="12.4%20Customers%20Cancellation%20Rate.jpg" alt="Customer cancellation rate 3" width="700">

**Gazipur** has the highest city cancellation rate at **27.18%**. Rangpur, Rajshahi and Dhaka are also above 20%. Some customers cancel about half of their orders, for example Rakib (52.94%), Tanvir (50%) and Maliha (50%).

### 3.6 Customer Purchasing Behavior

**Q13. Purchasing pattern by gender**

<img src="13.%20Purchasing%20Pattern%20Comparison%20By%20Gender.jpg" alt="Purchasing pattern by gender" width="700">

**Q14. Customer purchasing pattern since account creation**

<img src="14.1%20Customer%20Purchasing%20Pattern.jpg" alt="Customer purchasing pattern 1" width="700">

<img src="14.2%20Customer%20Purchasing%20Pattern.jpg" alt="Customer purchasing pattern 2" width="700">

<img src="14.3%20Customer%20Purchasing%20Pattern.jpg" alt="Customer purchasing pattern 3" width="700">

<img src="14.4%20Customer%20Purchasing%20Pattern.jpg" alt="Customer purchasing pattern 4" width="700">

Grocery is the best-selling category. Male customers bought more units than female customers in every category except Poultry. About **70% of customers placed orders in every month**, which shows strong repeat buying.

### 3.7 Payment Analysis

**Q17. Most used payment methods**

<img src="17.%20Payment%20Methods.jpg" alt="Payment methods" width="700">

**Q18. Payment method and order status**

<img src="18.%20Payment%20Methods%20%26%20Order%20Status.jpg" alt="Payment methods and order status" width="700">

**Q19. Preferred payment methods by city**

<img src="19.%20Preferred%20Payment%20Methods%20by%20Cities.jpg" alt="Preferred payment methods by city" width="700">

**Cash on Delivery (COD)** is the most used method (**40.67%** of payments), followed by bKash and Nagad. COD is the top choice in every city except Dhaka, where bKash is preferred. Card payments are highest in Rajshahi and Barishal. COD also has a high cancellation rate.

### 3.8 Pricing Analysis

**Q22. Product price compared with the category average price**

<img src="22.1%20Comparison%20of%20Product%20Price%20to%20Avg%20Category%20Price.jpg" alt="Price comparison 1" width="700">

<img src="22.2%20Comparison%20of%20Product%20Price%20to%20Avg%20Category%20Price.jpg" alt="Price comparison 2" width="700">

Miniket Rice, Nazirshail Rice and Power Bank are priced well above their category averages. Grocery essentials such as Potato, Onion and Green Chilli are priced below their category averages.

### 3.9 Results Available in the Excel File

Some results are large tables and are stored in `Urban Cart Analysis.xlsx` instead of images:

- Q11: Top customers by revenue
- Q15 and Q16: Customers who ordered in October but not in December, and customers who ordered in both months
- Q20 and Q21: Payment methods of high-value orders (above 3,500) and average items per order (about 4 for every payment method)
- Q23 and Q24: Product pairs bought together (820 pairs) and highest value pairs
- Q25: Daily sales report from September to December

---

## 4. Key Findings

**Sales and revenue**

- UrbanCart received 1,200 orders and generated 2,245,122 in revenue.
- October was the strongest month for orders.
- Barishal leads in orders and revenue, while Dhaka is under-performing and is a good target for promotions.

**Inventory**

- Power Bank 10000mAh is the top-selling product but has low stock, so it should be replenished first.
- Water Bottle 1L, Oral Saline (ORS), Biscuits (Mixed), Lifebuoy Soap 100g and Lux Soap 100g are overstocked compared with demand.

**Customers**

- The top customer is Raisa (customer 70) with 42,516 in revenue, followed by Mim (94) and Sakib (87). Offering coupons to the top 20 customers can help retain them.
- Gazipur has the highest cancellation rate (27.18%), and some customers cancel about half of their orders.

**Payments**

- COD is the most used method (40.67%) but has a high cancellation rate. Asking frequent cancellers to pay in advance is worth considering.
- COD handled the most high-value orders (51), followed by bKash (36) and Nagad (25).
- Mobile banking (bKash, Nagad) is popular, so partnerships and other mobile payment options could be explored.

**Bundling and recommendations**

- Potato 1kg appears in the two most frequent product pairs (20 orders each), with Farm Fresh Milk 1L and Peanut 500g.
- Miniket Rice 5kg and Power Bank 10000mAh were bought together in 18 orders.
- Same-category pairs such as Miniket Rice and Nazirshail Rice (13 orders) are good candidates for discounts and bundles.

---

## 5. Tools and SQL Techniques

**SQL (PostgreSQL): main tool used for all results**

- `INNER JOIN` and `LEFT JOIN` across fact and dimension tables
- Self-joins to find product pairs bought together
- CTEs (Common Table Expressions)
- Aggregate functions: `COUNT`, `SUM`, `ROUND`
- Conditional aggregation with `CASE WHEN`
- Type casting (`::date`, `::numeric`) and pattern matching with `ILIKE`

**Excel (supporting tool):** used to organize and store SQL query outputs.

**PowerPoint:** used to present insights and recommendations.

---

## 6. Files in This Repository

| File | Description |
| --- | --- |
| `Urban Cart.sql` | All SQL queries used to answer the 25 business questions |
| `Urban Cart Analysis.xlsx` | SQL query outputs organized in Excel sheets |
| `UrbanCart Retail Sales Analytics.pptx` | Presentation with insights and recommendations |
| `1. ER Diagram of Urban Cart.jpg` | Database ER diagram |
| `2.` to `22.2` `.jpg` files | Result screenshots, numbered by business question |
