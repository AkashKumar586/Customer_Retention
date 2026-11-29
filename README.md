# 📊 Customer Churn & Retention Analysis

## 📌 Project Overview

Customer Churn & Retention Analysis is an end-to-end Data Analytics project that focuses on understanding customer behavior, identifying churn patterns, and analyzing factors responsible for customer attrition.

This project uses **Python, SQL, and Tableau** to perform data cleaning, exploratory data analysis, feature engineering, business analysis, and interactive dashboard visualization.

The main objective is to identify customers at risk of leaving, understand the reasons behind churn, analyze revenue exposure, and provide actionable business recommendations to improve customer retention.

## 🎯 Project Objectives

- Analyze customer churn and retention patterns.
- Perform Exploratory Data Analysis (EDA).
- Clean and preprocess customer data.
- Identify missing values and duplicate records.
- Create meaningful features using feature engineering.
- Analyze customer segments and engagement levels.
- Calculate churn rate, retention rate, and revenue at risk.
- Build SQL queries to extract business insights.
- Develop an interactive Tableau dashboard.
- Provide data-driven recommendations to improve retention.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Data Analysis |
| Pandas | Data Cleaning and Manipulation |
| Jupyter Notebook | EDA and Feature Engineering |
| SQL | Business Analysis and KPI Calculation |
| Tableau | Interactive Dashboard |
| CSV | Dataset Storage |

## 📂 Project Structure

```text
Customer-Churn-Retention-Analysis/
│
├── data/
│   ├── raw/
│   │   └── churn_retention.csv
│   │
│   └── processed/
│       └── churn_retention_clean.csv
│
├── notebooks/
│   └── eda_cleaning_feature_engineering.ipynb
│
├── sql/
│   ├── 01_kpi_summary.sql
│   ├── 02_segment_churn.sql
│   ├── 03_engagement_revenue_risk.sql
│   └── 04_churn_reasons.sql
│
├── screenshots/
│   ├── dashboard_preview.png
│   ├── churn_trend.png
│   ├── churn_by_tenure.png
│   ├── churn_reasons.png
│   └── engagement_vs_churn.png
│
└── README.md
```

## 🐍 1. Python – EDA, Data Cleaning & Feature Engineering

Python and Pandas were used to explore, clean, and transform the customer churn dataset.

### Exploratory Data Analysis (EDA)

- Loaded the customer churn dataset.
- Checked dataset dimensions.
- Reviewed column names and data types.
- Inspected sample records.
- Identified missing values.
- Checked duplicate records.

### Data Cleaning

- Standardized column names.
- Converted date columns into datetime format.
- Prepared the dataset for further analysis.

### Feature Engineering

Created the following additional features:

| Feature | Description |
|---|---|
| churn_flag | Identifies whether a customer has churned |
| retained_flag | Identifies whether a customer is retained |
| engagement_band | Categorizes customers into Low, Medium, and High Engagement |
| tenure_band | Groups customers based on their tenure |
| revenue_at_risk | Calculates revenue associated with churned customers |
| ltv_at_risk | Calculates lifetime value associated with churned customers |

The cleaned dataset was exported as `churn_retention_clean.csv` for further SQL analysis and dashboard development.

## 🗄️ 2. SQL – Customer Churn Analysis

SQL was used to analyze the cleaned dataset and extract meaningful business insights.

Four SQL queries were developed:

### 01. KPI Summary

File: `01_kpi_summary.sql`

Calculated the following business metrics:

- Total Customers
- Churn Rate
- Retention Rate
- Revenue at Risk
- Average Engagement

### 02. Segment Churn Analysis

File: `02_segment_churn.sql`

- Analyzed customer churn across different segments.
- Calculated total customers in each segment.
- Compared churn rates.
- Evaluated revenue at risk.
- Ranked segments based on churn rate.

### 03. Engagement & Revenue Risk Analysis

File: `03_engagement_revenue_risk.sql`

- Analyzed churn based on engagement bands.
- Calculated average engagement scores.
- Identified revenue exposure across engagement groups.
- Compared customer churn rates.

### 04. Churn Reasons Analysis

File: `04_churn_reasons.sql`

- Identified major reasons behind customer churn.
- Counted churned customers by reason.
- Calculated revenue at risk for each reason.
- Ranked churn reasons by customer count.

## 📊 3. Tableau – Interactive Dashboard

An interactive Customer Churn and Retention Dashboard was developed using Tableau to visualize important business KPIs and customer behavior.

### Dashboard Preview

![Customer Churn and Retention Dashboard](screenshots/dashboard_preview.png)

### Dashboard Features

Interactive filters:
- Channel
- Device
- Engagement Band
- Plan Type
- Region
- Segment
- Date Range

### Key Performance Indicators (KPIs)

| KPI | Value |
|---|---:|
| Total Customers | 1,200 |
| Churn Rate | 27.19% |
| Retention Rate | 72.81% |
| Revenue at Risk | $228,489 |
| Average Engagement | 26.25 |

### Dashboard Visualizations

**1. Churn Trend**

Shows the change in customer churn rate over time.

![Churn Trend](screenshots/churn_trend.png)

**2. Churn by Tenure**

Compares customer churn rates across different tenure groups.

![Churn by Tenure](screenshots/churn_by_tenure.png)

**3. Churn Reasons**

Highlights the major reasons responsible for customer churn.

![Churn Reasons](screenshots/churn_reasons.png)

**4. Engagement vs Churn**

Analyzes the relationship between customer engagement levels and churn rates.

![Engagement vs Churn](screenshots/engagement_vs_churn.png)

## 🔍 4. Key Business Insights

Based on the dashboard analysis:

1. **Overall Churn:** The overall customer churn rate is 27.19%, while the retention rate is 72.81%.

2. **Low Engagement:** Low-engagement customers have a churn rate of 29.68%, the highest among the three engagement groups.

3. **Customer Tenure:** Customers with 0–30 days of tenure have the highest churn rate at 39.17%.

4. **Churn Reasons:** Low Engagement is the leading reported churn reason, affecting 233 customers.

5. **Pricing Issues:** Price is another major churn reason, affecting 224 customers.

6. **Service Issues:** Service-related problems account for 215 churned customers.

7. **Better Alternatives:** 210 customers reported better alternatives as a churn reason.

8. **Churn Trend:** The dashboard shows a decline in churn rate from 40.83% to 24.20% over the displayed period.

## 💡 5. Business Recommendations

Based on the analysis, the following actions can help improve customer retention:

- Launch targeted retention campaigns for low-engagement customers.
- Improve customer onboarding during the first 30 days.
- Identify and address pricing-related concerns.
- Improve service quality and customer experience.
- Monitor high-value customers who are at risk of churning.
- Use customer engagement patterns to identify early churn signals.

## ⚙️ 6. How to Run the Project

### Step 1: Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_LINK
```

### Step 2: Install Dependencies

```bash
pip install pandas jupyter
```

### Step 3: Dataset Setup

Place the raw dataset inside:

```text
data/raw/churn_retention.csv
```

### Step 4: Run Jupyter Notebook

```bash
jupyter notebook
```

Open the notebook:

```text
notebooks/eda_cleaning_feature_engineering.ipynb
```

Run all cells to perform EDA, data cleaning, and feature engineering.

Make sure the `data/processed/` directory exists before exporting the cleaned dataset.

### Step 5: Run SQL Queries

Import the processed CSV file into your SQL database as:

```text
churn_retention_clean
```

Execute the SQL files available inside the `sql/` folder to perform customer churn analysis.

### Step 6: View Tableau Dashboard

Open the Tableau workbook (if available) to explore the interactive dashboard and apply different filters.

## 📚 Skills Demonstrated

- Exploratory Data Analysis (EDA)
- Data Cleaning and Preprocessing
- Python Programming
- Pandas Data Manipulation
- SQL Queries and Aggregations
- Feature Engineering
- KPI Analysis
- Customer Churn Analysis
- Tableau Dashboard Development
- Data Visualization
- Business Insights and Recommendations

## 🏁 Conclusion

This project demonstrates an end-to-end data analytics workflow using Python, SQL, and Tableau.

By combining data cleaning, feature engineering, SQL-based business analysis, and interactive dashboard visualization, the project provides insights into customer churn behavior, retention performance, and revenue exposure.

These insights can help businesses identify potential churn risks and make informed decisions to improve customer retention.

## 👨‍💻 Author

**Akash Kumar**

GitHub: [Akashkumar586](https://github.com/Akashkumar586)

LinkedIn: [Connect on LinkedIn](https://linkedin.com/in/akash-kumar-a58289265)
