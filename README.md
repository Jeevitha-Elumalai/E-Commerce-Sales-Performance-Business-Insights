
# 📊 Power BI Project – E-Commerce Sales Performance & Business Insights
### DAX & Data Visualization

## 📌 Project Overview

This project focuses on applying **Data Analysis Expressions (DAX)** and developing interactive dashboards using Microsoft Power BI.

The project uses an E-Commerce Sales Dataset to analyze sales performance, profitability, sales targets, monthly trends, geographical distribution, and order patterns.

The primary objective is to transform raw business data into meaningful business insights through data modeling, calculated columns, DAX measures, and interactive visualizations.

---

## 🎯 Project Objectives

- Create calculated columns using DAX.
- Develop DAX measures to calculate key business KPIs.
- Perform sales and profitability analysis.
- Analyze actual sales performance against targets.
- Identify monthly sales trends and patterns.
- Compare profit and quantity across sub-categories.
- Analyze geographical sales distribution.
- Evaluate state-wise order performance.
- Develop interactive Power BI visualizations.
- Design a professional business intelligence dashboard.

---

## 🗂️ Dataset Description

The project uses three datasets:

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

Contains monthly sales target information.

| Column | Description |
|---|---|
| Category | Product category |
| Month of Order Date | Month associated with the sales target |
| Target | Sales target value |

---

## 🛠️ Tools & Technologies Used

- Microsoft Power BI Desktop
- DAX (Data Analysis Expressions)
- Power Query Editor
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
```

**Purpose:**
- Combines category and sub-category information.
- Provides a descriptive product classification.
- Improves product-level analysis and reporting.

### B. Revenue per Order

**Objective:** Calculate revenue based on Amount and Quantity.

```DAX
Revenue per Order =
'Order Details'[Amount] *
'Order Details'[Quantity]
```

**Purpose:**
- Calculates revenue at the row level.
- Helps analyze sales contributions.
- Supports further revenue analysis.

### C. Sales Category

**Objective:** Categorize sales records based on the average sales amount.

```DAX
Sales Category =
IF(
    'Order Details'[Amount] >
    AVERAGE('Order Details'[Amount]),
    "Above Average",
    "Below Average"
)
```

**Purpose:**
- Identifies sales transactions above average.
- Classifies transactions below average.
- Helps evaluate sales performance.

---

# 📈 2. DAX Measures

DAX measures were developed to calculate important business metrics dynamically based on report filters and selections.

## 2.1 Order Count

**Objective:** Calculate the total number of order records.

```DAX
Order Count =
COUNT('Order Details'[Order ID])
```

**Purpose:**
- Calculates the number of order records.
- Helps analyze order volume.
- Supports order count visualizations.

## 2.2 Average Profit in Delhi

**Objective:** Calculate the average profit generated from orders placed in Delhi.

```DAX
Average Profit in Delhi =
CALCULATE(
    AVERAGE('List of Orders'[Profit]),
    'List of Orders'[City] = "Delhi"
)
```

**Purpose:**
- Filters transactions to Delhi.
- Calculates average profit.
- Helps evaluate city-level profitability.

## 2.3 Year-to-Date (YTD) Sales

**Objective:** Calculate cumulative sales from the beginning of the year up to the selected date.

```DAX
YTD Sales =
TOTALYTD(
    SUM('List of Orders'[Amount]),
    'List of Orders'[Order Date]
)
```

**Purpose:**
- Calculates cumulative yearly sales.
- Supports time-based analysis.
- Helps monitor sales performance over time.

---

# 📊 3. Data Visualization

A total of **9 Power BI visualizations** were developed to analyze different aspects of E-Commerce business performance.

## 3.1 Sales Target Achievement by Category

**Visualization:** Clustered Column Chart

**Objective:** Compare actual sales with sales targets across different product categories.

**Visual Fields:**
- X-Axis: Category
- Y-Axis: Actual Sales Amount
- Y-Axis: Sales Target

**Analysis:**
- Identifies categories exceeding their sales targets.
- Highlights categories performing below expectations.
- Compares actual sales against assigned targets.

**Business Insight:**

Helps management evaluate category-wise sales performance and identify areas requiring improvement.

## 3.2 Maximum Profit Margin by Sub-Category

**Visualization:** Donut Chart

**Objective:** Analyze maximum profit margin across different product sub-categories.

**Visual Fields:**
- Legend: Sub-Category
- Values: Maximum Profit Margin

**Analysis:**
- Identifies sub-categories with higher profit margins.
- Highlights differences in profitability.
- Compares product-level profitability.

**Business Insight:**

Helps management understand product profitability and supports pricing, product selection, and business strategy decisions.

## 3.3 Monthly Sales Trend

**Visualization:** Line Chart

**Objective:** Analyze sales trends across different months.

**Visual Fields:**
- X-Axis: Month
- Y-Axis: Total Sales Amount

**Analysis:**
- Identifies sales growth and decline.
- Highlights monthly fluctuations.
- Identifies seasonal sales patterns.
- Compares higher and lower sales periods.

**Business Insight:**

Monthly sales trend analysis supports sales forecasting, business planning, and strategic decision-making.

## 3.4 Comparison of Profit and Quantity by Sub-Category

**Visualization:** Scatter Chart

**Objective:** Analyze the relationship between profit and quantity sold across different sub-categories.

**Visual Fields:**
- X-Axis: Quantity
- Y-Axis: Profit
- Details: Sub-Category

**Analysis:**
- Identifies high-volume and high-profit products.
- Highlights high-volume but low-profit products.
- Identifies low-volume and high-profit products.
- Evaluates product-level profitability.

**Business Insight:**

Helps understand the relationship between sales quantity and profitability and supports product performance evaluation.

## 3.5 Comparison of Total Sales Amount and Target

**Visualization:** Card Visuals and Multi-Row Card

**Objective:** Display actual sales, sales targets, and minimum targets for quick comparison.

**Card Visuals:**
- Total Sales Amount
- Total Sales Target

**Multi-Row Card:**
- Minimum Sales Target across different segments.

**Analysis:**
- Displays total sales achieved.
- Compares overall sales against targets.
- Highlights differences between actual sales and targets.
- Displays minimum sales targets.

**Business Insight:**

KPI cards provide a quick overview of business performance and help management monitor important sales indicators.

## 3.6 Sales Performance Matrix

**Visualization:** Matrix

**Objective:** Analyze actual sales against sales targets across categories and months.

**Visual Fields:**
- Rows: Category
- Columns: Month
- Values: Actual Sales Amount and Sales Target

**Analysis:**
- Displays monthly sales by category.
- Compares monthly sales targets.
- Highlights sales performance variations.
- Identifies categories performing above or below targets.

**Business Insight:**

Provides detailed category-wise and month-wise performance analysis and helps identify sales trends and target achievement gaps.

## 3.7 Geographic Sales Analysis

**Visualization:** Map

**Objective:** Visualize total sales across different cities.

**Visual Fields:**
- Location: City
- Size: Total Sales Amount

**Analysis:**
- Identifies cities generating higher sales.
- Highlights regional sales concentration.
- Compares geographical performance.
- Identifies potential areas for business expansion.

**Business Insight:**

Geographical sales analysis helps businesses understand regional performance and identify opportunities for market expansion.

## 3.8 Sales Distribution by Sub-Category

**Visualization:** Treemap

**Objective:** Represent sales distribution across different product sub-categories.

**Visual Fields:**
- Group: Sub-Category
- Values: Total Sales Amount

**Analysis:**
- Identifies high-performing sub-categories.
- Highlights sub-categories contributing higher revenue.
- Compares sales contributions across products.
- Identifies lower-performing product segments.

**Business Insight:**

The treemap provides a visual understanding of product revenue contributions and helps identify important sales-driving sub-categories.

## 3.9 Order Count Analysis by State

**Visualization:** Funnel Chart

**Objective:** Visualize the distribution of order counts across different states.

**Visual Fields:**
- Category: State
- Values: Order Count

**Analysis:**
- Identifies states with higher order counts.
- Highlights states with lower order volumes.
- Compares geographical order distribution.
- Identifies high-demand markets.

**Business Insight:**

State-wise order analysis helps businesses identify high-demand locations and supports regional marketing and sales planning.

---

# 📌 4. Key Business Analysis Areas

The project covers the following important business analysis areas:

### Sales Performance
- Comparison of actual sales and sales targets.
- Category-wise sales analysis.
- Monthly sales trends.
- Sales distribution by sub-category.

### Profitability Analysis
- Average profit analysis.
- Maximum profit margin analysis.
- Profit comparison across sub-categories.
- Relationship between quantity and profit.

### Geographical Analysis
- City-wise sales distribution.
- State-wise order count.
- Regional performance analysis.

### Target Analysis
- Actual sales compared with targets.
- Monthly target analysis.
- Category-level performance.
- Minimum target comparison.

### Order Analysis
- Total order count.
- State-wise order distribution.
- Order volume analysis.

---

# 📚 5. Skills Learned

Through this project, I gained practical knowledge and hands-on experience in:

- Creating calculated columns using DAX.
- Developing DAX measures.
- Applying AVERAGE and CALCULATE functions.
- Implementing Year-to-Date calculations.
- Performing sales and profitability analysis.
- Creating KPI cards.
- Building clustered column charts.
- Creating donut charts.
- Developing line charts.
- Creating scatter charts.
- Building matrix visualizations.
- Developing map visualizations.
- Creating treemaps.
- Designing funnel charts.
- Data modeling and relationship management.
- Dashboard formatting and presentation.
- Data visualization and storytelling.
- Business performance analysis.

---

# 📊 6. Project Outcome

This project demonstrates the practical application of Microsoft Power BI for business intelligence and data analytics.

By using calculated columns, DAX measures, data modeling, and interactive visualizations, raw E-Commerce sales data was transformed into a meaningful analytical report.

The report enables users to analyze:

- Overall sales performance.
- Profitability and product contributions.
- Sales target achievement.
- Monthly sales trends.
- Product and sub-category performance.
- Geographical sales distribution.
- State-wise order patterns.

The project strengthened my understanding of DAX, data modeling, visualization techniques, and analytical thinking.

---

# 📁 7. Project Deliverables

The project includes:

- Power BI Desktop Project File (`.pbix`)
- Data Modeling and Relationships
- DAX Calculated Columns
- DAX Measures
- Sales and Profitability Analysis
- Nine Completed Visualizations
- Interactive Dashboard / Report Layout
- Project Documentation

---

# 🏁 Conclusion

The Power BI DAX & Data Visualization project provided valuable hands-on experience in transforming raw business data into meaningful and actionable insights.

By developing calculated columns, creating DAX measures, and building multiple visualizations, I gained a better understanding of how Power BI can be used to analyze business performance and support data-driven decision-making.

This project enhanced my practical skills in Data Analytics, Business Intelligence, DAX calculations, data modeling, and interactive dashboard development.

---

## 👩‍💻 Project By

**Jeevitha Elumalai**

**Domain:** Data Analytics | Business Intelligence | Power BI

**Tools:** Microsoft Power BI | DAX | Power Query

<img width="1206" height="667" alt="Dashboard" src="https://github.com/user-attachments/assets/c4890892-cd12-47e4-874d-816755c72269" />
