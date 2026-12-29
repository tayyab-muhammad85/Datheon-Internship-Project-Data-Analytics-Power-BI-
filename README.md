# Datheon Internship: Data Analytics & Power BI

This repository contains four data analytics tasks built with Python and Power BI.

## Task 1: Exploratory Data Analysis on Superstore Sales

**Objective:** Understand sales and profit patterns in retail data.

**Approach:**
- Handle missing values and parse order dates.
- Group sales and profit by category, region and customer segment.
- Plot monthly sales trends and discount against profit.
- Record business observations in Markdown.

**Tools:** Python (Pandas, Matplotlib, Seaborn), Jupyter Notebook

**File:** [TASK_1.ipynb](TASK_1.ipynb)

## Task 2: Executive Sales & Profit Dashboard

**Objective:** Turn raw sales records into an interactive dashboard for decision makers.

**Approach:**
- Model the data as a star schema (orders, customers, products, dates).
- Create DAX measures for total sales, total profit, profit margin and yearly sales growth.
- Build KPI cards, trend charts, a category treemap and date and region slicers.

**Tools:** Power BI Desktop, DAX, Power Query

**File:** [task_02.pbix](task_02.pbix)

## Task 3: Customer Cohort & Churn Analytics

**Objective:** Find which telecom customers are most likely to leave, and why.

**Approach:**
- Load and clean the IBM Telco Churn dataset.
- Calculate the churn rate.
- Group customers by tenure, contract type, payment method and monthly charges.
- Identify high-risk segments and visualise churn.

**Key findings:**
- Churned customers have higher average monthly charges (74.44) than retained customers (61.27).
- 856 customers are high risk: month-to-month contract, tenure of 12 months or less and monthly charges above 70.

**Recommendations:**
- Offer incentives for automatic payment methods.
- Give retention offers to high-risk customers.
- Review pricing for customers with high monthly charges.

**Tools:** Python (Pandas), Power BI

**Folder:** [Customer_Churn_Analytics](Customer_Churn_Analytics)

## Task 4: Corporate Financial & Margin Performance Dashboard

**Objective:** Track how discounts and costs affect profit.

**Approach:**
- Use the Microsoft Financial Sample dataset.
- Follow the flow from gross sales through discounts, net sales and COGS to profit.
- Show the changes in a waterfall chart.
- Forecast revenue, COGS, profit and margin.
- Add sliders for revenue growth, discount rate and manufacturing cost.

**Tools:** Power BI Desktop, DAX

**File:** [task 04.pbix](task%2004.pbix)
