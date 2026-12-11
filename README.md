# retail-sql-analysis
​A beginner-friendly SQL project covering database schema design, Primary &amp; Foreign Keys, CRUD operations, Joins (INNER, LEFT, RIGHT, FULL), and Aggregations (GROUP BY, HAVING, ORDER BY).
🛒 Simple SQL Mini-Project: Store Database
​Welcome to this beginner-friendly SQL mini-project! Inspired by the W3Schools SQL Tutorial, this guide uses very simple table names and easy queries so you can practice every core SQL concept step-by-step.
​🎯 Concepts Covered
​Database & Tables: CREATE DATABASE, CREATE TABLE
​Keys & Constraints: PRIMARY KEY, FOREIGN KEY (explained separately)
​Data Manipulation: INSERT INTO, UPDATE, DELETE
​Joins: INNER JOIN, LEFT JOIN, RIGHT JOIN, FULL OUTER JOIN
​Filtering & Grouping: WHERE, GROUP BY, HAVING, ORDER BY
​Aggregations: COUNT(), SUM(), AVG()
​🔑 Key Concepts (Primary Key & Foreign Key)
​Before creating the tables, let's understand how our tables connect:
​1. Primary Key (PRIMARY KEY):
​Uniquely identifies every row in a table (cannot be NULL or duplicate).
​Example: user_id in the Users table, item_id in the Items table, and order_id in the Orders table.
​2. Foreign Key (FOREIGN KEY):
​A column in one table that links to the PRIMARY KEY of another table.
​Example: In the Orders table, user_id links back to Users(user_id) and item_id links back to Items(item_id).
🚀 Step-by-Step SQL Queries

Step 1: Create Database

Create a simple database and start using it.

CREATE DATABASE SimpleStore;
USE SimpleStore;


Step 2: Create Simple Tables (with Primary & Foreign Keys)

We will create three easy-to-remember tables: Users, Items, and Orders.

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


Step 3: Insert Data into Tables

Add some simple records to each table. (Note: User 4 has no orders, and Item 104 has never been ordered—this will help us clearly see how different JOINS work!)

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


Step 4: Update & Delete Data

Practice modifying and removing rows.

-- UPDATE: Change the price of Pen to 60
UPDATE Items
SET price = 60
WHERE item_id = 102;

-- UPDATE: Change Pooja's city to Bangalore
UPDATE Users
SET city = 'Bangalore'
WHERE user_id = 4;

-- DELETE: Example of deleting an order (kept commented so we don't lose test data)
-- DELETE FROM Orders WHERE order_id = 4;


Step 5: Simple Joins (INNER, LEFT, RIGHT, FULL OUTER)

Here are easy two-table joins so you can clearly see the difference between all four join types:

1. INNER JOIN (Only matching records from both tables)

Shows only users who have placed an order.

SELECT Users.name, Orders.order_id, Orders.qty
FROM Users
INNER JOIN Orders ON Users.user_id = Orders.user_id;


2. LEFT JOIN (All records from Left table + matching from Right)

Shows all users (including Pooja, who has NULL for order_id).

SELECT Users.name, Orders.order_id, Orders.qty
FROM Users
LEFT JOIN Orders ON Users.user_id = Orders.user_id;


3. RIGHT JOIN (All records from Right table + matching from Left)

Shows all items (including Watch, which has NULL for order_id because nobody bought it yet).

SELECT Orders.order_id, Items.item_name, Items.price
FROM Orders
RIGHT JOIN Items ON Orders.item_id = Items.item_id;


4. FULL OUTER JOIN (All records from both tables)

Shows all users and all orders, matching them where possible.

SELECT Users.name, Orders.order_id, Orders.qty
FROM Users
FULL OUTER JOIN Orders ON Users.user_id = Orders.user_id;


(Note: If you are using MySQL, FULL OUTER JOIN is simulated using LEFT JOIN ... UNION ... RIGHT JOIN.)

Step 6: Aggregations, GROUP BY, HAVING, and ORDER BY

Practice summarizing and sorting your data.

-- 1. COUNT & GROUP BY: Count how many users are in each city
SELECT city, COUNT(user_id) AS total_users
FROM Users
GROUP BY city
ORDER BY total_users DESC;

-- 2. SUM & GROUP BY: Find total quantity ordered by each user
SELECT Users.name, SUM(Orders.qty) AS total_items_bought
FROM Users
INNER JOIN Orders ON Users.user_id = Orders.user_id
GROUP BY Users.name
ORDER BY total_items_bought DESC;

-- 3. HAVING: Show only users who bought more than 2 items in total
SELECT Users.name, SUM(Orders.qty) AS total_items_bought
FROM Users
INNER JOIN Orders ON Users.user_id = Orders.user_id
GROUP BY Users.name
HAVING SUM(Orders.qty) > 2
ORDER BY total_items_bought DESC;

-- 4. AVG: Find the average price of all items
SELECT AVG(price) AS average_item_price
FROM Items;


🛠️ I did Practice

I  used these queries directly on the W3Schools SQL Editor or in MySQL / PostgreSQL / SQLite on my computer.
