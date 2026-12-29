# Online Bookstore Management System

## Project Overview
The Online Bookstore Management System is a database project developed using PostgreSQL. It is designed to manage book details, customer information, and customer orders through relational database tables and SQL queries.

## Technologies Used
- PostgreSQL
- SQL
- pgAdmin 4

## Database Structure

The project consists of three tables:

**1. Books**
- Book_ID (Primary Key)
- Title
- Author
- Genre
- Published_Year
- Price
- Stock

**2. Customers**
- Customer_ID (Primary Key)
- Name
- Email
- Phone
- City
- Country

**3. Orders**
- Order_ID (Primary Key)
- Customer_ID (Foreign Key)
- Book_ID (Foreign Key)
- Order_Date
- Quantity
- Total_Amount

## SQL Concepts Implemented
- Database and Table Creation
- Primary Key and Foreign Key Constraints
- SELECT, WHERE and DISTINCT
- BETWEEN, ORDER BY and LIMIT
- Aggregate Functions (SUM, AVG, COUNT)
- GROUP BY and HAVING
- INNER JOIN and LEFT JOIN
- COALESCE

## Project Analysis
Using SQL queries, the project performs the following analyses:

- Retrieves books based on genre and publication year.
- Finds the most expensive and lowest-stock books.
- Calculates total book stock and revenue.
- Analyses book sales by genre and author.
- Identifies customers who placed multiple orders.
- Finds the most frequently ordered books.
- Analyses customer spending and remaining book inventory.

## How to Run the Project
1. Install PostgreSQL and pgAdmin 4.
2. Open the SQL file in PostgreSQL.
3. Execute the database creation and table creation queries.
4. Import the datasets into the respective tables using pgAdmin 4.
5. Execute the SQL queries to perform bookstore data analysis.

## Project Type
SQL Database Management and Data Analysis Project.
