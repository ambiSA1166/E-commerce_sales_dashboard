# Madhav E-commerce Sales Dashboard
 
An interactive Power BI dashboard that analyses the 2018 sales of an e-commerce store by state, customer, category, payment mode and month.
 
![Dashboard preview](dashboard.png)
 
[Watch the dashboard demo](demo.mp4)
 
## Objective
 
To track sales and profit, and to show where the business earns and loses money.
 
## Dataset
 
| File | Rows | Columns |
|---|---|---|
| `Orders.csv` | 500 | Order ID, Order Date, CustomerName, State, City |
| `Details.csv` | 1,500 | Order ID, Amount, Profit, Quantity, Category, Sub-Category, PaymentMode |
 
The two tables are linked on `Order ID` (one order can have many detail rows).
 
## Dashboard Features
 
- **KPI cards:** total amount, quantity, profit and average order value
- **Slicers:** quarter and state
- **Bar and column charts:** amount by state (top states), amount by customer (top customers), profit by month, profit by sub-category (top sub-categories)
- **Donut charts:** quantity by category and by payment mode
 
## Key Insights (full year 2018)
 
- Total sales amount is about **438K**, with **37K** profit from **5,615** units.
- **Maharashtra** (about 102K) and **Madhya Pradesh** (about 87K) lead in sales amount.
- **Clothing** makes up about 63% of units sold.
- **Cash on Delivery** accounts for about 44% of units, followed by UPI at about 21%.
- **Printers** and **Bookcases** are the most profitable sub-categories.
- **May, July, September and December** show losses, while **November** and **January** are the strongest months for profit.
 
## Tools Used
 
- Power BI Desktop (data modelling, DAX, visualisation)
- CSV files as the data source
 
## How to Use
 
1. Clone or download this repository.
2. Open `m_Ecommerce_sales_dashboard.pbix` in Power BI Desktop.
3. If the data does not refresh, go to **Transform data > Data source settings** and point to your copies of the CSV files.
4. Use the quarter and state slicers to filter the report.
 
## Project Structure
 
```
├── README.md
├── m_Ecommerce_sales_dashboard.pbix
├── Orders.csv
├── Details.csv
├── dashboard.png
└── demo.mp4
```
 
