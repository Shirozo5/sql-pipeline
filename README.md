# Northwind Sales Analysis with SQL & Python

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557c)

Answering real business questions about a trading company's sales using multi-table SQL queries, then visualizing the results with Python.

**Tools:** SQL (SQLite), Python, pandas, matplotlib, Jupyter

**Start here:** [`northwind_analysis.ipynb`](northwind_analysis.ipynb) has all five queries, their results and the charts in one notebook.

---

## The Problem

The Northwind database holds a trading company's customers, orders, products, employees and shippers across 8 tables. The business needs to know who its best customers are, how sales trend over time, which products sell best, and how well staff and shippers perform.

## Dataset

[Northwind 2000 SQLite database (Kaggle)](https://www.kaggle.com/datasets/munawarsaudagar/northwind-2000-sqlite-database-simplified): 91 customers, 830 orders and 2,155 order lines across 8 tables (`Categories`, `Customers`, `Employees`, `OrderDetails`, `Orders`, `Products`, `Shippers`, `Suppliers`), covering July 1996 to early May 1998.

Revenue in every query is calculated as `UnitPrice x Quantity x (1 - Discount)`. Total revenue in the data is **$1.27M**.

## Queries and Findings

Each query has its own `.sql` file and a matching Python script that runs it. Queries 1-3 also have a `_chart.py` script that builds the chart. The notebook runs all five in one place.

### 1. Top 10 customers by revenue
`q1_top_customers.sql` joins `Customers`, `Orders` and `OrderDetails`.

QUICK-Stop is the top customer at **$110,277**, followed by Ernst Handel ($104,875) and Save-a-lot Markets ($104,362). These three bring in **25.2%** of all revenue, and the top 10 bring in **45.0%**, so sales depend heavily on a few accounts.

![Top Customers](q1_top_customers.png)

### 2. Monthly sales trend
`q2_monthly_sales.sql` joins `Orders` and `OrderDetails` and groups by month.

Monthly revenue grew from $27,862 in July 1996 to **$123,799 in April 1998**. January to April 1998 revenue is **120.7% higher** than the same months of 1997. May 1998 is left out of the chart because the data covers only its first six days.

![Monthly Sales](q2_monthly_sales.png)

### 3. Best-selling products by category
`q3_best_products.sql` joins `Products`, `Categories` and `OrderDetails`.

Côte de Blaye (Beverages) is the clear best seller at **$141,397**, which is **11.2%** of all revenue from just 623 units sold. Next are Thüringer Rostbratwurst ($80,369) and Raclette Courdavault ($71,156).

![Best Products](q3_best_products.png)

### 4. Employee sales performance
`q4_employee_sales.sql` joins `Employees`, `Orders` and `OrderDetails` to rank employees by revenue and orders handled.

Margaret Peacock leads on both revenue (**$232,891**) and orders handled (**156**). The top three employees generate **49.6%** of revenue. Results are shown as a table because there are only nine employees.

### 5. Shipper usage and delivery time
`q5_shipper_performance.sql` joins `Orders` and `Shippers` to compare orders shipped and average delivery days. Orders with no ship date (21) are excluded.

| Shipper | Orders shipped | Avg delivery days |
|---|---|---|
| United Package | 315 | 9.2 |
| Federal Shipping | 249 | 7.5 |
| Speedy Express | 245 | 8.6 |

United Package handles the most orders but is the slowest. Federal Shipping is the fastest.

## Example Query

```sql
SELECT c.CompanyName,
       ROUND(SUM(od.UnitPrice * od.Quantity * (1 - od.Discount)), 2) AS Revenue
FROM Customers c
JOIN Orders o ON c.CustomerID = o.CustomerID
JOIN OrderDetails od ON o.OrderID = od.OrderID
GROUP BY c.CompanyName
ORDER BY Revenue DESC
LIMIT 10;
```

## Project Structure

```
sql-pipeline/
├── README.md
├── requirements.txt
├── northwind.sqlite                  # source database
├── northwind_analysis.ipynb          # all 5 queries, results and charts
├── q1_top_customers.sql
├── q1_top_customers.py
├── q1_top_customers_chart.py
├── q1_top_customers.png
├── q2_monthly_sales.sql
├── q2_monthly_sales.py
├── q2_monthly_sales_chart.py
├── q2_monthly_sales.png
├── q3_best_products.sql
├── q3_best_products.py
├── q3_best_products_chart.py
├── q3_best_products.png
├── q4_employee_sales.sql
├── q4_employee_sales.py
├── q5_shipper_performance.sql
└── q5_shipper_performance.py
```

## How to Run

```bash
pip install -r requirements.txt
```

**Option 1: notebook (recommended).** Run `jupyter notebook`, open `northwind_analysis.ipynb` and run all cells. It runs the five queries and saves the three charts next to the notebook.

**Option 2: scripts.**

```bash
# print the result table for a query
python q1_top_customers.py

# build the chart (queries 1-3)
python q1_top_customers_chart.py
```

The scripts find `northwind.sqlite` relative to their own location, so you can run them from any folder. The notebook expects `northwind.sqlite` in the same folder as the notebook.

## Skills Demonstrated

Multi-table SQL JOINs, aggregation and grouping, date functions, calculated metrics, running SQL from Python, data visualization, organizing a reusable analysis project.
