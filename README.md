# 📊 TradeVision 2030 — SDG Driven Business Analytics Dashboard

> A professional Power BI Business Intelligence project that transforms Global Superstore retail data into interactive, decision-oriented insights aligned with the United Nations Sustainable Development Goals (SDGs).

---

## 📌 Project Overview

**TradeVision 2030** is an interactive Business Intelligence dashboard developed using **Microsoft Power BI** and the **Global Superstore dataset**.

The project transforms raw transactional retail data into meaningful business insights through:

- Data cleaning and transformation
- Snowflake Schema data modeling
- DAX calculations and measures
- Time Intelligence analysis
- Interactive visualizations
- Business storytelling
- SDG mapping
- What-If analysis
- Interactive navigation and bookmarks

The main objective is to understand **business growth, profitability, operational efficiency, regional performance, and sustainability-related decision-making** through data.

---

# 🎯 Project Objectives

The project aims to:

- Analyze overall sales and profitability
- Identify business growth trends
- Evaluate product category performance
- Understand geographic and regional performance
- Analyze customer segments
- Measure shipping efficiency
- Study the relationship between discounts and profitability
- Identify regional performance inequalities
- Perform product-level drill-down analysis
- Simulate the impact of sustainability investments
- Connect business insights with relevant SDGs

---

# 🌍 Sustainable Development Goals (SDGs)

The project is mapped to four SDGs:

| SDG | Goal | Project Connection |
|---|---|---|
| 🟢 **SDG 8** | Decent Work & Economic Growth | Business growth, sales, profitability and market performance |
| 🔵 **SDG 9** | Industry, Innovation & Infrastructure | Technology performance and advanced analytical infrastructure |
| 🟠 **SDG 10** | Reduced Inequalities | Regional and market-level performance comparison |
| 🟡 **SDG 12** | Responsible Consumption & Production | Operational efficiency, discounts and sustainability analysis |

### ⭐ Primary Focus

**SDG 8 — Decent Work & Economic Growth**

The project primarily focuses on understanding sustainable business growth and economic performance using retail analytics.

---

# 📂 Dataset

### Dataset Name

The dataset contains global retail transaction-level information including:

Orders
Customers
Products
Categories
Locations
Sales
Profit
Quantity
Discounts
Shipping
Markets
Regions
🔍 Data Grain

The data grain of the project is:

“Each row represents a single product-level transaction within an order.”

This transaction-level grain allows detailed analysis of products, customers, locations, sales, profitability and shipping performance.

🧹 Data Cleaning & Transformation

Data preparation was performed using Power Query.

Data Profiling

The following Power Query profiling features were used:

Column Quality
Column Distribution
Column Profile

This helped identify missing values, data inconsistencies, duplicate records and potential data-quality issues.

Data Quality Decision
Postal Code

The Postal Code column contained approximately 41,000 null values.

Because of the high level of missing information and its limited contribution to the project's analytical objectives, the column was removed during data preparation.

This decision was documented as a data-quality decision.

Data Transformation

The following transformations were performed:

Removed Postal Code
Trimmed text values
Cleaned Customer Name
Cleaned City
Cleaned Product Name
Checked duplicate records
Validated Row ID
Optimized data types
Data Type Optimization
Field	Data Type
Sales	Fixed Decimal Number
Profit	Fixed Decimal Number
Shipping Cost	Fixed Decimal Number
Order Date	Date
Ship Date	Date
Quantity	Whole Number
🏗️ Data Architecture

A Snowflake Schema was implemented instead of keeping the dataset as one large table.

The model contains:

1 Fact Table
9 Dimension Tables
⭐ Fact Table
Fact_Sales

The central fact table stores transaction-level business metrics.

Columns
Row ID
Order ID
Order Date
Ship Date
Customer ID
Product ID
City
Ship Mode
Sales
Quantity
Discount
Profit
Shipping Cost
📦 Dimension Tables
1. Dim_Product
Product ID
Product Name
Sub-Category
2. Dim_SubCategory
Sub-Category
Category
3. Dim_Category
Category
4. Dim_Location
City
State
Country
5. Dim_Geography
Country
Region
Market
6. Dim_Customer
Customer ID
Customer Name
Segment
7. Dim_Shipping
Ship Mode
Order Priority
8. Dim_Date

Custom calendar table containing:

Date
Year
Quarter
Month
Month Number
Fiscal Year
Day of Week
9. Dim_SDG

Manual SDG mapping table containing:

Category
SDG Goal
SDG Name
Goal Description
🔗 Snowflake Schema Structure
                         Dim_SDG
                            ▲
                            │
                     Dim_Category
                            ▲
                            │
                    Dim_SubCategory
                            ▲
                            │
                       Dim_Product
                            ▲
                            │
                         Fact_Sales
                       /     |      \
                      /      |       \
             Dim_Customer  Dim_Shipping  Dim_Location
                                            ▲
                                            │
                                      Dim_Geography

                         Fact_Sales
                              │
                              ▼
                           Dim_Date

The product hierarchy follows:

Fact_Sales
    ↓
Dim_Product
    ↓
Dim_SubCategory
    ↓
Dim_Category
    ↓
Dim_SDG

The geography hierarchy follows:

Fact_Sales
    ↓
Dim_Location
    ↓
Dim_Geography
🧮 DAX & Analytical Modeling

DAX was used to create calculated columns, business measures and time-intelligence calculations.

📌 Calculated Columns

The project includes analytical calculated columns such as:

1. Shipping Gap

Calculates the number of days between order and shipping dates.

2. Profit Bracket

Classifies transactions based on profitability.

Categories include:

High Profit
Medium Profit
Low Profit
3. Late Delivery Flag

Identifies transactions where shipping took longer than the defined threshold.

4. Market Priority

Classifies markets based on sales performance.

5. SDG Impact Score

Provides an analytical score based on category and regional characteristics.

📊 Core Measures

Key business measures include:

Total Sales
Total Profit
Total Quantity
Profit Margin %
Average Order Value
Total Cost
Order Count

These measures are used throughout the dashboard to support dynamic analysis.

⏱️ Time Intelligence

The project implements multiple time-intelligence calculations, including:

Sales YTD
Sales SPLY
YoY Sales Growth %
Sales MTD
Sales QTD
Rolling 3-Month Profit
Total Sales LY

These calculations allow users to analyze business performance across different time periods.

🎛️ Interactive Features

The dashboard was designed as an interactive analytical application rather than a static report.

Slicers

Global filtering includes:

Year
Market
Segment
🔖 Bookmarks

Bookmarks are used for interactive dashboard behavior such as:

Reset Filters
Visual toggling
Switching analytical views
🧭 Page Navigation

Navigation buttons provide a smooth flow between dashboard pages.

🎯 What-If Analysis

A sustainability investment parameter is used to simulate how changes in sustainability-related costs can affect profitability.

This enables users to explore different scenarios and understand potential business impacts.

📖 Dashboard Storytelling

The dashboard follows a structured storytelling approach using 10 analytical grains.

The analytical grains are divided into:

5 Macro Analytical Grains
5 Micro Analytical Grains
🟢 PAGE 1 — Macro Business Overview
Purpose

The first page provides a high-level overview of business performance and growth.

SDG Focus
SDG 8
SDG 9
🔷 Grain 1 — Business Health
Business Question

What is the overall performance of the business?

Analysis
Sales
Profit
Profit Margin
Orders
🔷 Grain 2 — Growth Trend
Business Question

Is the business growing over time?

Analysis

Sales trends are analyzed across time to identify growth and decline patterns.

🔷 Grain 3 — Category Performance
Business Question

Which product categories are driving profit?

Analysis

Category-level profitability is compared to identify major contributors.

🔷 Grain 4 — Geographic Spread
Business Question

Where is the business performing best globally?

Analysis

Global geographic performance is visualized to identify strong and emerging markets.

🔷 Grain 5 — Customer Segmentation
Business Question

Which customer segment contributes the most revenue?

Analysis

Customer segments are compared to understand their contribution to overall sales.

🔵 PAGE 2 — Micro & Operational Analysis
Purpose

The second page moves from the business overview into operational, regional and sustainability analysis.

SDG Focus
SDG 10
SDG 12
🔷 Grain 6 — Shipping Efficiency
Business Question

How efficient is the delivery system?

Analysis

Shipping gaps and delivery performance are analyzed to identify operational inefficiencies.

🔷 Grain 7 — Discount vs Profit
Business Question

How do discounts impact profitability?

Analysis

The relationship between discount levels and profit is analyzed to support pricing decisions.

🔷 Grain 8 — Regional Inequality
Business Question

Are all regions performing equally?

Analysis

Regional sales and profitability are compared to identify performance gaps.

🔷 Grain 9 — Product Drill-Down
Business Question

Which specific products or subcategories are underperforming?

Analysis

The product hierarchy allows users to move from:

Category
   ↓
Sub-Category
   ↓
Product

This enables detailed product-level investigation.

🔷 Grain 10 — Sustainability Impact
Business Question

How will sustainability investments affect profit?

Analysis

What-If analysis is used to simulate sustainability investment scenarios and evaluate their effect on profitability.

📖 Storyboard Flow

The overall dashboard storytelling follows this flow:

GLOBAL BUSINESS PERFORMANCE
            ↓
       GROWTH TREND
            ↓
   CATEGORY PERFORMANCE
            ↓
   GEOGRAPHIC PERFORMANCE
            ↓
 CUSTOMER SEGMENTATION
            ↓
   SHIPPING EFFICIENCY
            ↓
    DISCOUNT VS PROFIT
            ↓
   REGIONAL INEQUALITY
            ↓
    PRODUCT DRILL-DOWN
            ↓
 SUSTAINABILITY IMPACT

This creates a progression from:

Overview → Diagnosis → Deep Analysis → Decision → Sustainability

💡 Business Questions Answered

The dashboard answers ten major business questions:

Grain	Business Question
1	What is the overall business performance?
2	Is the business growing over time?
3	Which categories drive profitability?
4	Where is the business performing best globally?
5	Which customer segment contributes most revenue?
6	How efficient is the delivery system?
7	How do discounts impact profitability?
8	Are all regions performing equally?
9	Which products or subcategories are underperforming?
10	How will sustainability investments affect profit?
🎨 Dashboard Design

The dashboard follows a professional Business Intelligence design approach.

Design Principles
Clean layout
Consistent spacing
Minimal visual clutter
Clear visual hierarchy
Interactive navigation
Consistent typography
Business-focused visualizations
SDG-oriented storytelling
📊 Visualization Approach

Different visualizations were selected according to the analytical question.

Examples include:

KPI Cards
Line Charts
Bar Charts
Maps
Donut Charts
Scatter Plots
Drill-Down Visuals
Interactive Tables
What-If Analysis

Each visual is intended to answer a specific business question rather than simply display data.

🧠 Data Storytelling Approach

The dashboard follows a question-driven storytelling method.

Instead of simply presenting:

“Sales are high.”

The dashboard focuses on decision-oriented interpretation such as:

“The analysis identifies which markets and categories are contributing most strongly to business growth, helping stakeholders prioritize future strategies.”

This approach transforms the dashboard from a reporting tool into a decision-support system.

📈 Key Analytical Areas

The project analyzes:

Business Performance
Sales
Profit
Profit Margin
Orders
Product Performance
Category
Sub-Category
Product
Customer Performance
Customer
Segment
Geographic Performance
Country
Region
Market
City
Operational Performance
Shipping
Delivery Gap
Discount
Profitability
Sustainability
SDG Mapping
Regional analysis
Sustainability investment simulation
🏆 Professional Features

The project goes beyond basic Power BI visualization by integrating:

✔ Snowflake Schema
✔ Data Profiling
✔ Data Quality Decisions
✔ Custom Calendar
✔ DAX Measures
✔ Calculated Columns
✔ Time Intelligence
✔ SDG Mapping
✔ Analytical Grain Framework
✔ Interactive Slicers
✔ Bookmarks
✔ Page Navigation
✔ What-If Analysis
✔ Drill-Down Analysis
✔ Business Storytelling

📁 Repository Structure
Global-Superstore-PowerBI-Project/
│
├── Dashboard/
│   └── Advanced_Business_Analytics_System.pbix
│
├── Dataset/
│   └── Global_Superstore2.csv
│
├── Report/
│   └── TradeVision_2030_Report.pdf
│
├── Screenshots/
│   ├── Executive_Overview.png
│   ├── Operational_Analysis.png
│   └── Data_Model.png
│
└── README.md
🔗 Project Links
📊 Power BI Dashboard

Add your published Power BI Service link here:

PASTE YOUR POWER BI PUBLISH LINK HERE
📂 GitHub Repository
PASTE YOUR GITHUB REPOSITORY LINK HERE
🛠️ Tools & Technologies
Technology	Purpose
Power BI	Dashboard & Visualization
Power Query	Data Cleaning & Transformation
DAX	Measures & Analytical Calculations
Snowflake Schema	Data Modeling
Power BI Service	Dashboard Deployment
GitHub	Project Documentation & Version Storage
🎓 Academic Requirements Covered

The project addresses the major project requirements including:

Data Loading
Data Transformation
Data Modeling
Custom Calendar Table
Snowflake Schema
Data Grain
Appropriate Visual Selection
Minimum 5 Measures
Minimum 5 Calculated Columns
Time Intelligence
Power BI Service Publishing
SDG Mapping
Meaningful Insights
Dashboard / Storyboard
Data Storytelling
Slicers & Filters
Bookmarks
Page Navigation
What-If Parameters
Interactive User-Friendly Design
Professional Naming Conventions
📌 Project Outcome

TradeVision 2030 successfully converts raw global retail data into an interactive Business Intelligence solution.

The project provides a structured analytical journey from:

RAW DATA
   ↓
DATA PROFILING
   ↓
DATA CLEANING
   ↓
DATA MODELING
   ↓
DAX ANALYTICS
   ↓
INTERACTIVE VISUALIZATION
   ↓
BUSINESS INSIGHTS
   ↓
SDG ANALYSIS
   ↓
SUSTAINABLE DECISION-MAKING
🚀 Future Scope

The project can be further enhanced through:

Real-time data integration
AI-based sales forecasting
Machine Learning prediction models
Automated anomaly detection
Carbon footprint analysis
Real-time logistics monitoring
Advanced predictive sustainability analytics
📌 Conclusion

TradeVision 2030 demonstrates how Power BI can transform transactional retail data into a professional, interactive and decision-oriented Business Intelligence solution.

By combining data engineering, Snowflake Schema modeling, DAX analytics, time intelligence, interactive visualization and SDG-driven storytelling, the project provides a comprehensive view of business performance and sustainability-related challenges.

The final dashboard is designed not only to report historical performance but also to support analytical thinking, strategic decision-making and future-oriented sustainable business planning.

👨‍💻 Author

Siddharth Kumbhar

Project

TradeVision 2030 — SDG Driven Business Analytics Dashboard

Primary Focus

SDG 8 — Decent Work & Economic Growth

Technologies

Power BI | Power Query | DAX | Data Modeling | Snowflake Schema | Data Visualization
