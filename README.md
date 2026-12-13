# Retail Sales Analysis

### Sales Performance, Customer Behaviour and Product Analysis

An end-to-end data analytics project focused on exploring retail transaction data, identifying business patterns, and generating actionable insights using Python.

---

## 1. Project Overview

This project analyzes retail transaction data to understand overall sales performance, customer purchasing behaviour, and product trends.

The objective is to transform raw transactional data into meaningful business insights through data cleaning, feature engineering, exploratory data analysis, and visualization.

The analysis is structured around 20 business questions covering three major analytical areas:

- Sales Performance
- Customer Analysis
- Product Analysis

The project also prepares a cleaned dataset for further reporting and visualization in Microsoft Power BI.

## 2. Business Objectives

The project aims to answer important business questions related to retail operations.

### Sales Performance
- What is the total revenue generated?
- How many units have been sold?
- What is the average order value?
- How does revenue change over time?
- Which month generates the highest revenue?
- Which regions and stores generate the most revenue?
- What is the month-over-month sales growth?
- Which product categories contribute the most revenue?
- Which products show declining sales?

### Customer Analysis
- How many unique customers are there?
- Who are the top 10 customers by revenue?
- Which age groups contribute the most revenue?
- How is revenue distributed by gender?
- Which cities have the highest number of unique customers?
- What is the average customer spending?

### Product Analysis
- Which products sell the most units?
- Which products generate the highest revenue?
- Which products have the highest average selling prices?
- Which product categories sell the highest quantities?

## 3. Technologies and Tools

| Technology | Purpose |
|---|---|
| Python | Data analysis and programming |
| Pandas | Data cleaning and manipulation |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Jupyter Notebook | Interactive analysis |
| Microsoft Power BI | Further reporting and visualization |
| Git & GitHub | Version control and project management |

## 4. Project Workflow

The project follows a structured data analytics workflow.

1. Data Understanding and Initial Inspection
2. Data Cleaning and Preprocessing
3. Duplicate Record Removal
4. Missing Value Handling
5. Data Standardization
6. Feature Engineering
7. Exploratory Data Analysis
8. Sales Performance Analysis
9. Customer Behaviour Analysis
10. Product Performance Analysis
11. Data Visualization
12. Business Insights and Recommendations
13. Cleaned Dataset Export for Power BI

## 5. Data Cleaning and Feature Engineering

The dataset undergoes several preparation steps before analysis:

- Removal of duplicate transaction records.
- Standardization of city names by removing unnecessary whitespace and applying consistent capitalization.
- Replacement of missing discount values with zero.
- Imputation of missing customer ages using the median age.
- Recalculation of total sales using quantity, unit price, and discount.
- Extraction of year, month, month name, and year-month features from transaction dates.
- Creation of customer age groups for demographic analysis.

### Sales Calculation

The project recalculates total sales using:

`Total_Sales = Quantity × Unit_Price × (1 - Discount)`

This ensures that the sales metric accounts for the applied discount.

## 6. Exploratory Data Analysis

The analysis is divided into three major sections.

### 6.1 Sales Performance Analysis

Examines revenue generation, sales trends, and business performance across different dimensions.

Key analyses include:

- Total Revenue
- Total Quantity Sold
- Average Order Value
- Monthly Revenue Trends
- Highest-Revenue Month
- Revenue by Region
- Best-Performing Stores
- Month-over-Month Revenue Growth
- Revenue by Product Category
- Products with Declining Sales

### 6.2 Customer Analysis

Explores customer purchasing patterns, spending behaviour, and demographic characteristics.

Key analyses include:

- Unique Customer Count
- Top 10 Customers by Revenue
- Revenue by Age Group
- Revenue Distribution by Gender
- Cities with the Highest Number of Customers
- Average Customer Spending

### 6.3 Product Analysis

Evaluates product performance to identify popular and high-revenue products.

Key analyses include:

- Top Products by Units Sold
- Top Products by Revenue
- Products with the Highest Average Selling Price
- Quantity Sold by Product Category

## 7. Key Findings

The notebook investigates several important business performance indicators.

- Revenue and average order value establish the overall sales baseline.
- Monthly revenue analysis identifies sales patterns and the highest-performing month.
- Regional and store-level analysis highlights differences in revenue contribution.
- Customer analysis identifies high-value customers and spending patterns.
- Product analysis identifies products contributing the most revenue and sales volume.
- Declining product sales highlight potential areas for further investigation.
- Category-level analysis provides insight into product demand and inventory planning.

Detailed numerical results and supporting visualizations are available in the Jupyter Notebook.

## 8. Data Visualization

The project uses Matplotlib and Seaborn to communicate analytical findings through visualizations.

The notebook includes:

- Monthly Revenue Trend
- Revenue by Region
- Top Stores by Revenue
- Month-over-Month Revenue Growth
- Revenue by Product Category
- Declining Product Sales
- Revenue by Customer Age Group
- Revenue Distribution by Gender
- Customer Distribution by City
- Top Products by Units Sold
- Top Products by Revenue
- Products with Highest Average Selling Prices
- Quantity Sold by Category
- Discount Impact Analysis

## 9. Repository Structure

```text
Retail-Sales-Analysis/
│
├── Retail_Sales_Analysis.ipynb
│
├── data/
│   └── README.md
│
├── charts/
│   └── Generated visualizations
│
├── README.md
│
└── .gitignore
```

The original dataset and exported cleaned CSV are kept outside the GitHub repository to avoid uploading large data files.

## 10. How to Run the Project

### Step 1: Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### Step 2: Navigate to the Project Directory

```bash
cd Retail-Sales-Analysis
```

### Step 3: Install Dependencies

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

### Step 4: Prepare the Dataset

Download the original retail dataset and place it inside the `data` directory.

Expected location:

```text
data/Retailer sales Project.csv
```

### Step 5: Open Jupyter Notebook

```bash
jupyter notebook
```

Open `Retail_Sales_Analysis.ipynb` and execute the cells sequentially.

The notebook performs data preparation, analysis, visualization, and exports a cleaned dataset for Power BI.

## 11. Project Deliverables

| Deliverable | Description |
|---|---|
| Jupyter Notebook | Complete analysis, Python code, and explanations |
| Data Cleaning | Cleaned and transformed transaction data |
| Visualizations | Graphical analysis of business metrics |
| Business Analysis | Answers to 20 analytical questions |
| Cleaned Dataset | Analysis-ready data for Power BI |

## 12. Author

**Naveed Ahmad**

Data Analyst | Python | Data Analytics | Data Visualization | Business Intelligence

Interested in exploring data, identifying meaningful patterns, and transforming raw information into actionable business insights.

---

*Retail Sales Analysis — From Raw Data to Business Insights.*
