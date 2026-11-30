
# 📊 Power BI Assignment – E-Commerce Sales Performance & Business Insights (DAX & Data Visualization)

## 📌 Project Overview

This project focuses on applying **Data Analysis Expressions (DAX)** and creating interactive visualizations using Microsoft Power BI.

The project uses an E-Commerce Sales Dataset to analyze sales performance, profitability, sales targets, monthly trends, geographical distribution, and order patterns.

The objective is to transform raw business data into meaningful insights using calculated columns, DAX measures, and interactive dashboards.

---

## 🎯 Project Objectives

- Create calculated columns using DAX.
- Develop DAX measures to calculate business KPIs.
- Perform sales and profitability analysis.
- Analyze sales performance against targets.
- Understand monthly sales trends.
- Compare profit and quantity across sub-categories.
- Analyze geographical sales distribution.
- Create interactive Power BI visualizations.
- Develop a professional dashboard for business reporting.

---

## 🗂️ Dataset Description

The project uses the following datasets:

### 1. List of Orders

Contains order-level information.

| Column | Description |
|---|---|
| Order ID | Unique identification number for each order |
| Order Date | Date on which the order was placed |
| Customer Name | Name of the customer |
| City | City where the order was placed |
| State | State where the order was placed |
### 2. Order Details

Contains product-level transaction information.

| Column | Description |
|---|---|
| Order ID | Order identification number |
| Category | Product category |
| Sub-Category | Product sub-category |
| Quantity | Number of units sold |
| Amount | Transaction amount |
| Profit | Profit earned |

### 3. Sales Target

Contains monthly sales targets.

| Column | Description |
|---|---|
| Category | Product category |
| Month of Order Date | Month associated with the sales target |
| Target | Sales target value |

---

## 🛠️ Tools & Technologies Used

- Microsoft Power BI Desktop
- DAX (Data Analysis Expressions)
- Power Query
- Data Modeling
- Data Visualization
- Business Intelligence
- E-Commerce Sales Analytics

---

# 🧮 1. DAX Calculations

## 1.1 Calculated Columns

Calculated columns were created in the Order Details table to enhance the dataset and support further analysis.

### A. Category Type

**Objective:** Combine Category and Sub-Category into a single column.

```DAX

Category Type =
'Order Details'[Category] & " - " &
'Order Details'[Sub-Category]

Purpose:
•	Combines category and sub-category information.
•	Provides a more descriptive product classification.
•	Helps improve data analysis and reporting.

B. Revenue per Order
Objective: Calculate revenue based on Amount and Quantity.
Revenue per Order =
'Order Details'[Amount] *
'Order Details'[Quantity]

Purpose:
•	Calculates revenue at the row level.
•	Helps analyze sales contribution.
•	Supports further revenue analysis.

C. Sales Category
Objective: Categorize sales records based on the average sales amount.
Sales Category =
IF(
    'Order Details'[Amount] >
    AVERAGE('Order Details'[Amount]),
    "Above Average",
    "Below Average"
)
Purpose:
•	Identifies sales transactions above average.
•	Identifies sales transactions below average.
•	Helps classify sales performance.

📈 2. DAX Measures
Measures were created to calculate important business metrics dynamically based on filters and selections in Power BI.

2.1 Order Count
Objective: Calculate the total number of orders.
Order Count =
COUNT('Order Details'[Order ID])

Purpose:
•	Calculates the number of order records.
•	Helps analyze order volume.
•	Supports order count visualizations.

2.2 Average Profit in Delhi
Objective: Calculate the average profit generated from orders placed in Delhi.
Average Profit in Delhi =
CALCULATE(
    AVERAGE('List of Orders'[Profit]),
    'List of Orders'[City] = "Delhi"
)
Purpose:
•	Filters transactions to Delhi.
•	Calculates the average profit.
•	Helps evaluate profitability for a specific city.

2.3 Year-to-Date (YTD) Sales
Objective: Calculate cumulative sales from the beginning of the year up to the selected date.
YTD Sales =
TOTALYTD(
    SUM('List of Orders'[Amount]),
    'List of Orders'[Order Date]
)
Purpose:
•	Calculates cumulative sales over the year.
•	Supports time-based analysis.
•	Helps track sales performance over time.

📊 3. Data Visualization
The following visualizations were created in Power BI to analyze different aspects of the business.
3.1 Sales Target Achievement by Category
Visualization: Clustered Column Chart

Objective:
Compare actual sales with sales targets across different product categories.
Visual Fields:
•	X-Axis: Category
•	Y-Axis: Actual Sales Amount
•	Y-Axis: Sales Target

Analysis:
This visualization compares actual sales performance against the assigned targets for each category.
It helps identify:
•	Categories exceeding their targets.
•	Categories performing below their targets.
•	Differences between actual sales and target values.

Business Insight:
The comparison provides an overview of category-wise sales performance and helps management identify categories requiring improvement.

3.2 Maximum Profit Margin by Sub-Category
Visualization: Donut Chart
Objective:
Analyze maximum profit margin across different product sub-categories.
Visual Fields:
•	Legend: Sub-Category
•	Values: Maximum Profit Margin

Analysis:
The donut chart displays the distribution of maximum profit margin across sub-categories.
It helps identify:
•	Sub-categories with higher profit margins.
•	Differences in profitability between products.
•	Products contributing to profitability.

Business Insight:
Profit margin analysis helps management understand product profitability and supports decisions related to pricing, product selection, and business strategy.

3.3 Monthly Sales Trend
Visualization: Line Chart
Objective:
Analyze sales trends across different months.
Visual Fields:
•	X-Axis: Month
•	Y-Axis: Total Sales Amount
Analysis:
The line chart displays monthly sales performance over time.
It helps identify:
•	Sales growth and decline.
•	Monthly fluctuations.
•	Seasonal sales patterns.
•	Periods of higher and lower sales.

Business Insight:
Monthly sales trend analysis helps identify seasonal patterns and supports forecasting, planning, and business decision-making.

3.4 Comparison of Profit and Quantity by Sub-Category
Visualization: Scatter Chart
Objective:
Analyze the relationship between profit and quantity sold across different sub-categories.
Visual Fields:
•	X-Axis: Quantity
•	Y-Axis: Profit
•	Details: Sub-Category
Analysis:
The scatter chart represents individual sub-categories based on their quantity sold and profit generated.
It helps identify:
•	High-volume and high-profit products.
•	High-volume but low-profit products.
•	Low-volume and high-profit products.
•	Products generating lower profitability.

Business Insight:
This analysis helps understand whether higher sales quantities contribute to higher profits and supports product-level performance evaluation.

3.5 Comparison of Total Sales Amount and Target
Visualization: Card Visuals and Multi-Row Card
Objective:
Display actual sales, sales targets, and minimum targets for quick comparison.
Card Visuals
The following KPIs were displayed:
•	Total Sales Amount
•	Total Sales Target
Multi-Row Card
Minimum sales target was displayed across different segments.
Analysis:
The cards provide a quick overview of actual sales performance and target values.
They help identify:
•	Total sales achieved.
•	Overall sales target.
•	Difference between sales and target.
•	Minimum target assigned across segments.
Business Insight:
KPI cards provide a simple and effective way to monitor overall sales performance and support quick management decisions.

3.6 Sales Performance Matrix
Visualization: Matrix
Objective:
Analyze actual sales against sales targets across categories and months.
Visual Fields:
•	Rows: Category
•	Columns: Month
•	Values: Actual Sales Amount and Sales Target
Analysis:
The matrix presents sales performance in a structured tabular format.
It helps identify:
•	Monthly sales by category.
•	Monthly sales targets.
•	Sales performance variations.
•	Categories performing above or below their targets.
Business Insight:
The matrix provides detailed category-wise and month-wise performance analysis and helps identify sales trends and target achievement gaps.

3.7 Geographic Sales Analysis
Visualization: Map
Objective:
Visualize total sales across different cities.
Visual Fields:
•	Location: City
•	Size: Total Sales Amount
Analysis:
The map visual displays geographical sales distribution.
It helps identify:
•	Cities generating higher sales.
•	Regional sales concentration.
•	Geographical variations in performance.
•	Potential areas for business expansion.
Business Insight:
Geographical analysis helps businesses understand regional performance and identify locations with growth opportunities.

3.8 Sales Distribution by Sub-Category
Visualization: Treemap
Objective:
Represent sales distribution across different product sub-categories.
Visual Fields:
•	Group: Sub-Category
•	Values: Total Sales Amount
Analysis:
The treemap displays sales contribution through differently sized rectangles.
It helps identify:
•	High-performing sub-categories.
•	Sub-categories contributing more revenue.
•	Low-performing product segments.
•	Sales distribution across products.
Business Insight:
The treemap provides a visual understanding of product contribution and helps identify products that generate the highest sales revenue.

3.9 Order Count Analysis by State
Visualization: Funnel Chart
Objective:
Visualize the distribution of order counts across different states.
Visual Fields:
•	Category: State
•	Values: Order Count
Analysis:
The funnel chart displays order volume across states.
It helps identify:
•	States with higher order counts.
•	States with lower order counts.
•	Distribution of orders geographically.
•	Differences in order volume across locations.
Business Insight:
State-wise order analysis helps identify high-demand markets and supports regional marketing and sales planning.

📌 4. Key Business Analysis Areas
The project provides insights into the following business areas:
Sales Performance
•	Comparison of actual sales and sales targets.
•	Category-wise sales analysis.
•	Monthly sales trends.
•	Sales distribution by sub-category.

Profitability
•	Average profit analysis.
•	Maximum profit margin analysis.
•	Profit comparison across product sub-categories.
•	Relationship between quantity and profit.

Geographical Analysis
•	City-wise sales distribution.
•	State-wise order count.
•	Regional performance analysis.

Target Analysis
•	Actual sales compared with targets.
•	Monthly target analysis.
•	Category-level performance.
•	Minimum target comparison.

Order Analysis
•	Total order count.
•	State-wise order distribution.
•	Order volume analysis.

📚 5. Skills Learned
Through this project, I gained practical knowledge and experience in:
•	Creating calculated columns using DAX.
•	Creating measures using DAX.
•	Applying AVERAGE functions.
•	Implementing Year-to-Date calculations.
•	Performing sales and profit analysis.
•	Creating KPI cards.
•	Building clustered column charts.
•	Creating donut charts.
•	Developing line charts.
•	Creating scatter charts.
•	Building matrix visualizations.
•	Developing map visualizations.
•	Creating treemaps.
•	Designing funnel charts.
•	Data modeling and relationship management.
•	Data visualization and storytelling.
•	Business performance analysis.
•	Dashboard formatting and presentation.

📊 6. Project Outcome
This project demonstrates the practical application of Power BI for business intelligence and data analytics.
By using calculated columns, measures, and interactive visualizations, the E-Commerce Sales Dataset was transformed into a meaningful analytical report.
The report enables the analysis of sales performance, profitability, target achievement, monthly trends, product performance, and geographical distribution.
The project strengthened my understanding of DAX, data modeling, visualization techniques, and analytical thinking.

📁 7. Deliverables
The project includes:
•	Power BI Desktop project file (.pbix)
•	Data Modelling
•	Calculated columns
•	DAX measures
•	Sales and profitability analysis
•	Completed visualizations
•	Dashboard/report layout
•	Project documentation

🏁 Conclusion
The Power BI DAX & Data Visualization project provided hands-on experience in transforming business data into actionable insights.
By developing calculated columns, creating DAX measures, and building multiple visualizations, I gained a better understanding of how Power BI can be used to analyze business performance and support data-driven decision-making.
This project enhanced my practical skills in data analytics, business intelligence, DAX calculations, and dashboard development.

👩💻 Project By
Jeevitha Elumalai
Program: AI & Data Analytics

Tool: Microsoft Power BI

Project: Power BI Assignment – E-Commerce Sales Data (DAX & Data Visualization)

<img width="605" height="342" alt="image" src="https://github.com/user-attachments/assets/cdaf4dcb-3e87-4895-bb43-e082f403ce3b" />

