# Personal Expenses Analysis

## Project Overview

This project focuses on analyzing personal expenses using Python. The main objective is to understand spending patterns, identify major expense categories, and explore monthly, weekly, and daily expense trends through data analysis and visualization.

The analysis was performed using Python libraries such as Pandas, Matplotlib, and Seaborn in Jupyter Notebook.

## Why I Made This Project

I created this project to practice the complete data analysis workflow, including data understanding, data cleaning, feature creation, exploratory data analysis, and data visualization.

The project helped me understand how raw expense data can be transformed into meaningful insights that support better understanding of personal spending habits.

## Key Questions This Project Answers

1. Which expense category accounts for the highest spending?
2. How do expenses change from month to month?
3. Which months have the highest and lowest expenses?
4. How are expenses distributed across different payment methods?
5. How does daily spending vary?
6. Which days of the week show higher spending?
7. How does weekly spending vary within each month?
8. Which categories contribute most to monthly expenses?

## About the Dataset

The dataset contains 120 personal expense records with 6 original columns.

| Column | Description |
|---|---|
| Date | Date of the transaction |
| Category | Expense category |
| Description | Description of the expense |
| Amount_INR | Expense amount in Indian Rupees |
| Payment_Mode | Payment method used |

Additional date-related features such as Month and Day were created during the analysis.

The dataset covers transactions from January to November 2026.

## Steps I Followed

### 1. Loading and Understanding the Data

- Imported the required Python libraries.
- Loaded the dataset using Pandas.
- Checked the first few rows and dataset structure.
- Examined data types, column names, and dataset dimensions.
- Checked missing values and duplicate records.

**Why:** Understanding the dataset structure helps identify data quality issues before starting the analysis.

### 2. Data Preparation and Cleaning

- Checked and handled missing values.
- Checked duplicate records.
- Converted the Date column into datetime format.
- Created additional Month and Day columns for time-based analysis.

**Why:** Proper data preparation ensures that the data is suitable for grouping, analysis, and visualization.

### 3. Exploratory Data Analysis (EDA)

The following charts were created to explore different expense patterns.

#### 1. Payment Mode Distribution
- Shows the percentage distribution of transactions across payment methods.
- Helps understand which payment methods are used more frequently.

#### 2. Monthly Expenses
- Shows the total expenses for each month.
- Helps identify changes in spending over time.

#### 3. Payment Mode Wise Spending
- Compares total spending across different payment methods.
- Helps understand how much money is spent through each payment method.

#### 4. Expense Distribution
- Shows the distribution of individual transaction amounts.
- Helps understand common expense ranges and unusually high expenses.

#### 5. Daily Expenses
- Shows total expenses recorded on each transaction date.
- Helps identify daily spending fluctuations.

#### 6. Top 5 Highest Expense Months
- Highlights the five months with the highest total expenses.
- Helps identify periods with comparatively higher spending.

#### 7. Category Wise Expenses
- Compares total spending across different expense categories.
- Helps identify the major contributors to overall expenses.

#### 8. Top 10 Expense Descriptions by Payment Mode
- Compares the top expense descriptions across payment methods.
- Helps explore how different types of expenses are distributed across payment methods.

#### 9. Day Wise Expense Distribution
- Uses a box plot to compare expense distributions across weekdays.
- Helps understand median spending, variation, and unusually high transactions on different days.

#### 10. Category Wise Monthly Spending
- Uses a heatmap to compare category-wise expenses across months.
- Helps identify monthly spending patterns for different categories.

#### 11. Month Wise Weekly Expenses
- Compares total expenses across different weeks within each month.
- Helps identify which weeks had higher or lower spending in each month.

## Key Insights

- Total recorded expenses were ₹164,685.
- Average transaction amount was approximately ₹1,372.
- Shopping was the highest spending category, with total expenses of ₹47,693.
- Health expenses accounted for ₹25,720.
- Travel expenses accounted for ₹24,636.
- The highest recorded individual transaction was ₹4,971.
- The dataset contains 120 transactions from January to November 2026.
- No December transactions were available in the dataset.

## Summary of Findings

- **Category Analysis:** Shopping contributed the highest share of total expenses.
- **Monthly Analysis:** Monthly spending varied across the recorded period.
- **Payment Analysis:** Different payment methods contributed differently to overall spending.
- **Daily Analysis:** Daily expenses showed variations across transaction dates.
- **Weekly Analysis:** Weekly comparisons helped identify spending differences within individual months.
- **Data Quality:** The dataset was checked for missing values and duplicate records.

## Limitations

- The dataset contains only 120 transactions.
- The analysis covers January to November 2026, with no December records.
- The findings represent only the available dataset and may not reflect all personal spending behavior.
- The analysis is descriptive and does not predict future expenses.

## Project Files

- `personal_expense_analysis.ipynb` – Jupyter Notebook containing the complete analysis, code, charts, and insights.
- `smart_expense_tracker_dataset.csv` – Dataset used for the analysis.
- `README.md` – Project documentation.

## Tools and Technologies

- Python 3
- Pandas – Data manipulation and analysis
- Matplotlib – Data visualization
- Seaborn – Statistical data visualization
- Jupyter Notebook – Development environment

## How to Run This Project

1. Download or clone this repository.
2. Install the required libraries:

   ```bash
   pip install pandas matplotlib seaborn jupyter
   ```

3. Keep the notebook and CSV dataset in the same folder.
4. Start Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

5. Open `personal_expense_analysis.ipynb`.
6. Run all cells from top to bottom.

Make sure the dataset file is available in the same folder so the notebook can load it successfully.
