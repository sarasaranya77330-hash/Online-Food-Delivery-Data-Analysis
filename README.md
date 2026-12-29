# Online-Food-Delivery-Data-Analysis

# Project Overview
This project analyzes online food delivery data using Microsoft Excel and Power BI to understand business performance, customer behavior, and service quality.

Raw spreadsheet data hides key business trends. This dashboard converts that data into clear visuals and insights to support faster business decisions.

# Objective
- Find total orders and total revenue
- Identify the top city, restaurant, and food category
- Analyze delivery time and customer rating
- Track payment mode and discount impact

# Tools Used
- Microsoft Excel
- Power BI
- DAX (Data Analysis Expressions)

# Dataset Description
- **Total Records:** 100 orders
- **Total Columns:** 12

| Column | Description |
| --- | --- |
| Order ID | Unique order identifier |
| City | Delivery city |
| Restaurant | Restaurant name |
| Food Category | Cuisine / category type |
| Item | Ordered food item |
| Quantity | Number of items ordered |
| Total Amount | Order value |
| Payment Mode | UPI, Card, or Cash |
| Discount | Discount applied |
| Delivery Time | Delivery time in minutes |
| Rating | Customer rating |
| Month | Order month |

# Key Performance Indicators (KPIs)
- **Total Orders:** 100
- **Total Revenue:** 25K
- **Average Delivery Time:** 38.39 minutes
- **Average Rating:** 4.52

# DAX Measures Used
```DAX
Total Orders = COUNT(Orders[Order_ID])

Total Revenue = SUM(Orders[Total_Amount])

Avg Delivery Time = AVERAGE(Orders[Delivery_Time_Min])

Avg Rating = AVERAGE(Orders[Rating])
```

# Business Questions Answered
1. What is the total business performance?
2. Which city has the highest sales?
3. Which food category is most ordered?
4. What are the top 5 restaurants by sales?
5. What is the month-wise sales trend?
6. Which payment mode is most used?
7. Which city has the fastest delivery?
8. Which restaurant has the highest rating?
9. Do discounts increase orders?
10. Which item is most ordered?

# Visuals Used
- KPI Cards for key metrics
- Clustered Bar Chart for city-wise and restaurant-wise comparison
- Donut Chart for food category share
- Line Chart for month-wise sales trend
- Pie Chart for payment mode share
- Clustered Column Chart for discount vs orders

# Dashboard Features
- City slicer to filter performance by city
- Month slicer to analyze January to March trends
- Food Category slicer to drill down by cuisine type
- Dynamic DAX measures that update automatically with filters

# Key Insights
- Chennai leads in total revenue among all cities.
- The average customer rating is 4.52, which reflects strong customer satisfaction.
- The average delivery time is 38.39 minutes.
- Digital payments are preferred over cash.
- Power BI helps convert raw data into quick business decisions.

# Conclusion
This project shows how Power BI can be used to analyze sales, customer behavior, restaurant performance, and delivery quality in the online food delivery business. The dashboard helps identify top performers and areas for improvement through interactive visuals.
