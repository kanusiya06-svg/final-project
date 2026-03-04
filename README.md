# final project
TASK 1: Excel - Pivot Tables & Validation
Four tables were used: Customer, Product, Location, and Orders (Fact Table).
The Orders table contains sales data and was used to create Pivot Tables.
Pivot Tables were created to analyze Total Amount by Customer, Product, and Location.
The Grand Total in the Pivot Table was compared with the SUM of Total Amount column.
Since both values matched, the Total Amount was validated successfully.
Task 2:
The required libraries pandas and numpy were imported.
The Excel file order.xlsx was loaded into a DataFrame.
The first five rows of data were displayed using head().
Dataset structure and column details were checked using info().
Missing values in the Quantity column were filled with 0.
Missing values in the Payment_Method column were filled with 0.
Duplicate records were identified using duplicated().
All duplicate rows were removed from the dataset.
The cleaned dataset was saved as Orders_Cleaned.xlsx.
TASK 3:
 Power BI - Data Modeling, KPI & Dashboard
Four tables were used: Customer, Product, Location, and Orders (Fact Table).
Relationships were created between the Orders table and all dimension tables.
A Star Schema was built with Orders as the Fact table.
KPI measures were created using DAX.
DAX KPIs Created:
Total Sales - Calculates total revenue from all orders.
Cancel Rate - Shows the percentage of cancelled orders.
Average Order Value -Calculates the average value per order.
Total Quantity-Total Quantity shows the total number of items sold.
Total Orders-Total Orders shows how many unique orders were placed.
Order Status-Based KPIs
Delivered Sales-Delivered Sales shows total sales from orders that were successfully delivered.
Cancelled Orders-Cancelled Orders shows the total number of orders that were cancelled.
Cancel Rate-Cancel Rate shows the percentage of orders that were cancelled compared to total orders.
 Returned Orders-Returned Orders shows the total number of orders that were returned.
 Product-Based KPIs Sales by Product-Sales by Product shows total sales amount for each product.
Top Product by Sales-Top Product by Sales shows the product that generated the highest sales.