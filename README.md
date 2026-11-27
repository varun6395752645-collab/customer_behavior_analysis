
# 🛍️ Customer Shopping Behavior Analysis

An end-to-end Data Analytics project focused on understanding customer purchasing patterns, spending behavior, product preferences, and subscription trends using **Python, SQL (PostgreSQL), and Power BI**.

## 📸 Project Screenshots

### Power BI Interactive Dashboard

![Customer Behavior Dashboard](images/powerbi-dashboard.png)

## 📌 Project Overview

This project analyzes **3,900 customer purchase records** to identify meaningful business insights and understand customer shopping behavior.

The objective is to transform raw transactional data into actionable insights that can help businesses improve customer retention, optimize product strategies, and make data-driven decisions.

## 🎯 Business Objectives

- Analyze customer purchasing and spending patterns.
- Compare revenue across different customer segments.
- Identify top-rated and most-purchased products.
- Understand the impact of discounts on purchasing behavior.
- Analyze subscriber vs. non-subscriber behavior.
- Segment customers based on purchase history.
- Build an interactive Power BI dashboard.

## 🗂️ Dataset Overview

| Description | Details |
|---|---|
| Total Records | 3,900 |
| Total Columns | 18 |
| Missing Values | 37 (Review Rating) |
| Data Type | Customer Transaction Data |

### Key Features
- Customer Demographics: Age, Gender, Location
- Purchase Information: Item, Category, Purchase Amount
- Shopping Behavior: Discounts, Previous Purchases, Purchase Frequency
- Customer Feedback: Review Rating
- Subscription Information: Subscription Status

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| Python | Data Cleaning and EDA |
| Pandas | Data Manipulation |
| NumPy | Numerical Operations |
| PostgreSQL | Database Management and SQL Analysis |
| SQL | Business Data Analysis |
| Power BI | Interactive Dashboard and Visualization |
| Jupyter Notebook | Development Environment |

## 🔄 Project Workflow

### 1. Data Loading & Exploration (Python)

- Imported the dataset using Pandas.
- Explored dataset structure using `info()` and `describe()`.
- Identified missing values and checked data consistency.

### 2. Data Cleaning & Preparation

- Handled 37 missing values in the Review Rating column using category-wise median imputation.
- Standardized column names into snake_case format.
- Created an `age_group` column using customer age.
- Created a `purchase_frequency_days` column.
- Checked redundancy between `discount_applied` and `promo_code_used`.
- Removed the redundant `promo_code_used` column.

### 3. Database Integration (PostgreSQL)

- Connected Python with PostgreSQL.
- Loaded the cleaned Pandas DataFrame into the database.
- Used SQL queries to perform business analysis.

### 4. SQL Business Analysis

Performed the following business analyses:

1. Revenue by Gender
2. High-Spending Discount Users
3. Top 5 Products by Average Rating
4. Shipping Type Comparison
5. Subscribers vs. Non-Subscribers
6. Discount-Dependent Products
7. Customer Segmentation (New, Returning, Loyal)
8. Top 3 Products per Category
9. Repeat Buyers & Subscription Analysis
10. Revenue by Age Group

### 5. Power BI Dashboard

Developed an interactive Customer Behavior Dashboard featuring:

- Total Customers
- Average Purchase Amount
- Average Review Rating
- Customer Subscription Distribution
- Revenue by Product Category
- Sales by Product Category
- Revenue by Age Group
- Sales by Age Group

Interactive filters include subscription status, gender, category, and shipping type.

## 📊 Key Business Insights

- **Customer Base:** Analyzed 3,900 customer purchase records.
- **Gender Analysis:** Male customers generated 157,890 in revenue, while female customers generated 75,191.
- **Shipping Analysis:** Express shipping customers had a higher average purchase amount (60.48) compared to standard shipping (58.46).
- **Subscription Analysis:** 1,053 customers were subscribers, while 2,847 were non-subscribers.
- **Customer Segmentation:** Identified 3,116 loyal customers, 701 returning customers, and 83 new customers.
- **Product Ratings:** Gloves achieved the highest average product rating of 3.86.
- **Age Group Analysis:** Young adults contributed the highest revenue among the four age groups.

## 💡 Business Recommendations

1. **Boost Subscriptions:** Introduce exclusive benefits and offers to encourage subscription adoption.
2. **Customer Loyalty Programs:** Reward repeat customers to strengthen customer retention.
3. **Review Discount Policy:** Evaluate discount strategies to balance sales growth and profitability.
4. **Product Positioning:** Promote highly rated and best-selling products.
5. **Targeted Marketing:** Focus marketing campaigns on high-revenue customer segments.

## 📁 Project Structure

```text
Customer-Shopping-Behavior-Analysis/
│
├── README.md
├── Customer_Shopping_Behavior_Analysis.ipynb
├── customer_behavior_sql_queries.sql
├── customer_behavior_dashboard.pbix
│
└── Dataset/
    └── shopping_behavior.csv
```

*Note: Update the file names above to match your actual GitHub repository files.*

## 🚀 Skills Demonstrated

- Data Cleaning & Data Preprocessing
- Exploratory Data Analysis (EDA)
- Python Programming
- Pandas Data Manipulation
- SQL Queries & Business Analysis
- PostgreSQL Database Integration
- Data Visualization
- Power BI Dashboard Development
- Business Insights & Recommendations

## 👨‍💻 Author

**Varun Sharma**

Aspiring Data Analyst | BCA Graduate

- GitHub: [Varun Sharma](https://github.com/varun6395752645-collab)
- LinkedIn: [Connect with me](https://www.linkedin.com/in/varun-sharma-a93927327/)

---

⭐ If you find this project useful, feel free to explore the repository!
