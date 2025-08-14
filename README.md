# Elevate-Task7
Data Used:

From sales_data.db → table sales

Columns: product, quantity, price

Aggregated Revenue = SUM(quantity × price) per product

Steps:

Connect to SQLite database using sqlite3.connect()

Run SQL query to group data by product and calculate total revenue

Load SQL result into pandas DataFrame

Use matplotlib.pyplot.bar() to plot product (X-axis) vs revenue (Y-axis)

Add labels and title (Revenue by Product)

Save chart as sales_chart.png
