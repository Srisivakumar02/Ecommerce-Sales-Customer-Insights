 E-Commerce Customer & Sales Insights Using SQL & Power BI

Author: Sri Harini Sivakumar

1. Problem Statement

     E-commerce platforms generate large volumes of customer and sales data. However, extracting meaningful insights from this data is challenging without proper analysis tools. This project focuses on analyzing customer behavior and sales performance to support data-driven business decisions.

2.Project Objective
 
The main objectives of this project are:
To analyze total sales and revenue
To calculate key performance indicators (KPIs)
To understand customer purchasing behavior
To visualize insights using Power BI

3.Database Description

The project uses a relational database named 'ecommerce_db' with the following tables:

4.Customers Table
customer_id
name
email
region
signup_date

5.Products Table

product_id
product_name
category
price

6.Sales Table

sale_id
customer_id
product_id
quantity
sale_date

7.Tools & Technologies Used

 MySQL
 SQL
 Power BI
 DAX

8. Approach / Solution

1. Created database and tables using SQL
2. Inserted sample customer, product, and sales data
3. Wrote SQL queries to analyze sales and customer metrics
4. Imported SQL data into Power BI
5. Created relationships between tables
6. Built DAX measures for KPIs
7. Designed an interactive dashboard

9.Key KPIs Calculated

Total Revenue
Average Order Value (AOV)
Total Orders
Total Quantity Sold
Total Customers

10. Dashboard Insights

KPI cards showing Total Revenue and AOV
Category-wise revenue analysis
Product-wise sales performance
Customer purchase overview

11. Conclusion

This project demonstrates how SQL and Power BI can be used together to analyze e-commerce data effectively. It helps in understanding business performance and customer behavior through meaningful KPIs and visualizations.

12.Future Enhancements

Add time-based sales trend analysis
Include customer segmentation
Add profit and cost analysis
Implement real-time data updates


