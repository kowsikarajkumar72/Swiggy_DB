
# 🍔 Swiggy Food Delivery - SQL Data Analysis Project

## 📌 Project Overview

The project includes database creation, table relationships, sample data insertion, and SQL queries to analyze customers, restaurants, orders, payments, deliveries, menu items, and customer reviews.

The main objective of this project is to practice SQL concepts and extract meaningful business insights from a food delivery dataset.

---

## 🎯 Objectives

- Design a relational database for a food delivery platform
- Store and manage customer, restaurant, order, payment and delivery data
- Perform SQL-based data analysis
- Analyze customer ordering behavior
- Analyze restaurant performance and revenue
- Analyze payment methods and transactions
- Analyze delivery performance
- Analyze customer ratings and reviews
- Practice advanced SQL concepts

---

## 🗄️ Database Structure

The database is named:

`SwiggyDB`

The project contains the following major tables:

- Customers
- Restaurants
- MenuCategories
- MenuItems
- Orders
- DeliveryPartners
- Delivery
- Payments
- Reviews

The database uses **Primary Keys and Foreign Keys** to establish relationships between tables.

---

## 📊 Tables

### 👤 Customers

Stores customer information such as:

- Customer ID
- Name
- Gender
- Mobile Number
- Email
- Date of Birth
- Registration Date
- City
- Area

### 🍽️ Restaurants

Contains:

- Restaurant ID
- Restaurant Name
- Cuisine
- City
- Area
- Rating
- Opening Time
- Closing Time

### 📋 MenuCategories

Stores different food categories available in the platform.

### 🍔 MenuItems

Contains:

- Item Name
- Price
- Vegetarian / Non-Vegetarian status
- Availability
- Restaurant
- Food Category

### 🛒 Orders

Stores order-related information such as:

- Customer
- Restaurant
- Order Date
- Estimated Delivery
- Order Status
- Delivery Address
- Total Amount

### 🛵 DeliveryPartners

Contains delivery partner information including:

- Partner Name
- Gender
- City
- Vehicle Type
- Joining Date
- Rating
- Partner Status

### 🚚 Delivery

Stores:

- Order
- Delivery Partner
- Assigned Time
- Pickup Time
- Delivery Time
- Delivery Status
- Delivery Rating

### 💳 Payments

Contains:

- Payment Method
- Payment Status
- Payment Date
- Amount
- Transaction ID

Payment methods include UPI, Credit Card, Debit Card, Cash, Net Banking, Cash on Delivery and Wallet.

### ⭐ Reviews

Stores:

- Customer reviews
- Food ratings
- Delivery ratings
- Review comments
- Review dates

---

## 🔍 SQL Analysis Performed

The project contains SQL queries covering different levels of analysis.

### Basic SQL

- Display customer details
- Filter customers by city
- Display restaurants by city
- Find unique cities
- Sort customers alphabetically
- Display menu items
- Filter vegetarian and non-vegetarian items

### Aggregation

- Count total customers
- Count total restaurants
- Count total orders
- Calculate total revenue
- Calculate average order amount
- Find highest and lowest order amounts
- Calculate average customer rating
- Analyze revenue by payment method

### Joins

The project uses joins to combine information from multiple tables.

For example, a consolidated report combines:

- Customer details
- Restaurant details
- Order details
- Payment details
- Delivery details
- Delivery partner details

This creates a complete view of an order. 

### Date & Time Analysis

The project also performs analysis using SQL date and time functions:

- Order year
- Order month
- Month name
- Weekday
- Week number
- Quarter
- Days between order and delivery
- Monthly revenue
- Daily order count
- Orders by weekday

### Advanced SQL

Advanced SQL concepts used include:

- `CTE`
- `RANK()`
- `DENSE_RANK()`
- `ROW_NUMBER()`
- `NTILE()`
- `LAG()`
- `LEAD()`
- Window Functions
- Subqueries
- `HAVING`
- Aggregations

For example, customers are ranked based on lifetime spending using `DENSE_RANK()`, and spending groups are created using `NTILE()`. 

---

## 📈 Business Analysis

The project also focuses on business-oriented questions such as:

- Who are the top customers based on lifetime spending?
- Which restaurants generate the highest revenue?
- Which restaurants have ratings above 4.5?
- Which payment methods are most frequently used?
- What is the monthly revenue?
- What is the average delivery time?
- Which delivery partner has the lowest average delivery time?
- Which customers have placed more than five orders?
- Which customers have ordered from multiple restaurants?
- What percentage of total revenue is contributed by each restaurant?

The SQL file also includes a KPI-style query covering total customers, restaurants, orders, completed payments and reviews. :contentReference[oaicite:2]{index=2}

---

## 🛠️ Technologies Used

- **MySQL**
- SQL
- MySQL Workbench

---

## 📁 Project Structure

```text
Swiggy-SQL-Analysis/
│
├── swiggy.sql
└── README.md
