# 🛒 Retail SQL Analysis: Store Database Mini-Project

![SQL](https://img.shields.io/badge/Language-SQL-blue?style=for-the-badge&logo=postgresql)
![Database](https://img.shields.io/badge/Database-MySQL%20%7C%20PostgreSQL%20%7C%20SQLite-orange?style=for-the-badge)
![Level](https://img.shields.io/badge/Level-Beginner%20Friendly-brightgreen?style=for-the-badge)

A beginner-friendly SQL mini-project covering **relational database schema design, Primary & Foreign Keys, CRUD operations, Joins (`INNER`, `LEFT`, `RIGHT`, `FULL`), and Aggregations (`GROUP BY`, `HAVING`, `ORDER BY`)**. 

Inspired by the W3Schools SQL Tutorial, this repository uses clean, easy-to-remember table names and practical queries so you can practice every core SQL concept step-by-step.

---

## 🎯 Concepts Covered

* **Database & Schema Design:** `CREATE DATABASE`, `CREATE TABLE`
* **Keys & Constraints:** `PRIMARY KEY`, `FOREIGN KEY`
* **CRUD Operations:** `INSERT INTO`, `SELECT`, `UPDATE`, `DELETE`
* **SQL Joins:** `INNER JOIN`, `LEFT JOIN`, `RIGHT JOIN`, `FULL OUTER JOIN`
* **Filtering & Grouping:** `WHERE`, `GROUP BY`, `HAVING`, `ORDER BY`
* **Aggregate Functions:** `COUNT()`, `SUM()`, `AVG()`

---

## 🔑 Database Schema & Key Concepts

Before running the queries, here is how the relational tables connect:

| Table | Primary Key | Foreign Key(s) | Description |
| :--- | :--- | :--- | :--- |
| **`Users`** | `user_id` | — | Stores customer details (`name`, `city`). |
| **`Items`** | `item_id` | — | Stores product catalog (`item_name`, `price`). |
| **`Orders`** | `order_id` | `user_id` ➔ `Users(user_id)`<br>`item_id` ➔ `Items(item_id)` | Junction table tracking customer purchases and quantities (`qty`). |

* **Primary Key (`PRIMARY KEY`):** Uniquely identifies every row in a table (cannot be `NULL` or duplicate).
* **Foreign Key (`FOREIGN KEY`):** A column in one table that links to the `PRIMARY KEY` of another table to maintain referential integrity.

---

## 🚀 Step-by-Step SQL Queries

### Step 1: Create Database
Create a simple database and select it for use.

```sql
CREATE DATABASE SimpleStore;
USE SimpleStore;


Step 2: Create Tables (with Primary & Foreign Keys)

Create three core tables: Users, Items, and Orders.

-- 1. Users Table
CREATE TABLE Users (
    user_id INT PRIMARY KEY,
    name VARCHAR(50),
    city VARCHAR(50)
);

-- 2. Items Table
CREATE TABLE Items (
    item_id INT PRIMARY KEY,
    item_name VARCHAR(50),
    price INT
);

-- 3. Orders Table (Connects Users and Items using Foreign Keys)
CREATE TABLE Orders (
    order_id INT PRIMARY KEY,
    user_id INT,
    item_id INT,
    qty INT,
    FOREIGN KEY (user_id) REFERENCES Users(user_id),
    FOREIGN KEY (item_id) REFERENCES Items(item_id)
);


Step 3: Insert Sample Data (INSERT INTO)

Populate the tables with test records.

💡 Pro Tip: Notice that User 4 (Pooja) has no orders, and Item 104 (Watch) has never been ordered. This edge-case setup clearly demonstrates how NULL values behave across different JOIN types!

-- Insert into Users
INSERT INTO Users (user_id, name, city) VALUES
(1, 'Amit', 'Delhi'),
(2, 'Neha', 'Mumbai'),
(3, 'Raj', 'Delhi'),
(4, 'Pooja', 'Pune');

-- Insert into Items
INSERT INTO Items (item_id, item_name, price) VALUES
(101, 'Book', 500),
(102, 'Pen', 50),
(103, 'Bag', 1000),
(104, 'Watch', 2000);

-- Insert into Orders
INSERT INTO Orders (order_id, user_id, item_id, qty) VALUES
(1, 1, 101, 2),
(2, 2, 102, 5),
(3, 1, 103, 1),
(4, 3, 101, 1);


Step 4: Update & Delete Data (UPDATE, DELETE)

Practice modifying existing records and safely removing rows.

-- UPDATE: Change the price of Pen to 60
UPDATE Items
SET price = 60
WHERE item_id = 102;

-- UPDATE: Change Pooja's city to Bangalore
UPDATE Users
SET city = 'Bangalore'
WHERE user_id = 4;

-- DELETE: Example of deleting an order (kept commented to preserve test data)
-- DELETE FROM Orders WHERE order_id = 4;


Step 5: SQL Joins (INNER, LEFT, RIGHT, FULL OUTER)

Explore how different joins combine data across tables.

1. INNER JOIN (Only matching records from both tables)

Shows only users who have placed at least one order.

SELECT Users.name, Orders.order_id, Orders.qty
FROM Users
INNER JOIN Orders ON Users.user_id = Orders.user_id;


2. LEFT JOIN (All records from Left table + matching from Right)

Shows all users—including Pooja, who appears with NULL for order_id.

SELECT Users.name, Orders.order_id, Orders.qty
FROM Users
LEFT JOIN Orders ON Users.user_id = Orders.user_id;


3. RIGHT JOIN (All records from Right table + matching from Left)

Shows all items—including Watch, which appears with NULL for order_id because nobody has purchased it yet.

SELECT Orders.order_id, Items.item_name, Items.price
FROM Orders
RIGHT JOIN Items ON Orders.item_id = Items.item_id;


4. FULL OUTER JOIN (All records from both tables)

Shows all users and all orders, matching them where possible.

SELECT Users.name, Orders.order_id, Orders.qty
FROM Users
FULL OUTER JOIN Orders ON Users.user_id = Orders.user_id;


Note: In MySQL, FULL OUTER JOIN is simulated by combining a LEFT JOIN and a RIGHT JOIN using UNION.

Step 6: Aggregations, Grouping & Sorting (GROUP BY, HAVING, ORDER BY)

Summarize, filter, and sort business insights from your data.

-- 1. COUNT & GROUP BY: Count total users per city
SELECT city, COUNT(user_id) AS total_users
FROM Users
GROUP BY city
ORDER BY total_users DESC;

-- 2. SUM & GROUP BY: Calculate total quantity ordered by each user
SELECT Users.name, SUM(Orders.qty) AS total_items_bought
FROM Users
INNER JOIN Orders ON Users.user_id = Orders.user_id
GROUP BY Users.name
ORDER BY total_items_bought DESC;

-- 3. HAVING: Filter grouped results to show users who bought more than 2 items
SELECT Users.name, SUM(Orders.qty) AS total_items_bought
FROM Users
INNER JOIN Orders ON Users.user_id = Orders.user_id
GROUP BY Users.name
HAVING SUM(Orders.qty) > 2
ORDER BY total_items_bought DESC;

-- 4. AVG: Calculate the average price of all store items
SELECT AVG(price) AS average_item_price
FROM Items;


🛠️ How to Practice & Run

Online: Copy and run these queries directly in the W3Schools SQL Tryit Editor or DB Fiddle.

Locally: Clone this repository and execute the .sql script inside MySQL Workbench, pgAdmin (PostgreSQL), or DB Browser for SQLite.

git clone https://github.com/your-username/retail-sql-analysis.git
cd retail-sql-analysis
