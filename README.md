# DVA
Contains projects on Data Visualization and Analysis
Customer Analysis for Retail

Exploratory data analysis of a retail store's customers, products and transactions using Python (pandas, NumPy, Matplotlib). This is a case study from AnalytixLabs.

Table of Contents
Objective
Dataset
Tools & Libraries
Approach: Step-by-Step
Key Findings
Notes & Limitations
How to Run
Repository Structure
Objective

A retail store wants to track its day-to-day transactions and customers across locations, including purchases and returns across product categories. The goal is to build a report of calculated metrics and inferences that answers these business questions:

How do the three source tables combine into one customer-level view?
What does the merged data look like (data types, distributions, missing values)?
What is the time span of the data, and how many transactions are returns (negative amounts)?
Which product categories are most popular by gender?
Which city has the most customers?
Which store type sells the most by value and by quantity?
How much revenue do specific category, store, gender and age segments generate?
How many customers are repeat buyers (more than 10 transactions)?
Dataset

The data comes as three tables (originally sheets in Retail Data.xlsx, loaded here as CSVs):

File	Description	Key columns
Customer.csv	Customer demographics	customer_Id, DOB, Gender, city_code
prod_cat_info.csv	Product hierarchy	prod_cat_code, prod_cat, prod_sub_cat_code, prod_subcat
Transactions.csv	Transaction records	transaction_id, cust_id, tran_date, prod_subcat_code, prod_cat_code, Qty, Rate, Tax, total_amt, Store_type

The dataset belongs to AnalytixLabs and is not included in this repository.

Business logic: a negative Qty / total_amt represents a returned item.

Tools & Libraries
Python 3
pandas, numpy: data wrangling and aggregation
matplotlib: histograms and bar charts
datetime: age calculation
Jupyter Notebook
Approach: Step-by-Step
1. Merge the datasets into Customer_final

The requirement was to keep every customer who has made a transaction, so Transactions is the base table and both joins are left joins.

Transactions ⟕ Customer on cust_id = customer_Id
Result ⟕ Product Hierarchy on both prod_subcat_code = prod_sub_cat_code and prod_cat_code

Sub-category codes repeat across categories (for example, code 1 exists under Clothing, Footwear and others). Joining on the sub-category code alone would create wrong matches and duplicate rows, so the composite key is needed.

Result: 23,053 rows × 17 columns.

2. Summary report of the merged data
a. Column names & data types: DataFrame.info(). There are 8 integer, 3 float and 6 object columns. Gender has 9 nulls and city_code has 8 nulls.
b. Top / bottom 10 observations: head(10) and tail(10).
c. Five-number summary (min, Q1, median, Q3, max) for continuous variables: implemented with a custom create_summary() function using quantile(), and cross-checked against describe().
d. Frequency tables for all categorical variables: value_counts() in a loop over the object columns.
3. Visualisations
Histograms for all numeric columns: num_df.hist()
Frequency bar charts for every categorical column: value_counts().plot(kind='bar')
4. Time period and returns
a. Minimum and maximum of tran_date.
b. Count of rows where total_amt < 0.
5. Product category popularity by gender

A cross-tabulation of Gender × prod_cat (pd.crosstab), plotted as a grouped bar chart.

6. City with the most customers

value_counts() on city_code, taking the top city and its share of all records with a city code.

7. Best store type by value and quantity

groupby('Store_type') with sum of Qty and total_amt, then idxmax() on each.

8. Electronics & Clothing revenue from Flagship stores

Filter Store_type == 'Flagship store' and prod_cat ∈ {Electronics, Clothing}, then sum total_amt by category.

9. Revenue from male customers in Electronics

Filter Gender == 'M' and prod_cat == 'Electronics', then sum total_amt.

10. Customers with more than 10 transactions (excluding negative amounts)

Remove rows with total_amt <= 0, count transactions per cust_id, and keep customers with a count greater than 10.

11. Customers aged 25–35
Convert DOB to datetime and derive Age from the current date ((today − DOB).days // 365).
a. Filter Age 25–35 and prod_cat ∈ {Electronics, Books}, then sum total_amt by category.
b. Parse tran_date and filter 1 Jan 2014 to 1 Mar 2014, then sum total_amt.
Key Findings
Data overview
Item	Value
Transactions (rows)	23,053
Columns after merge	17
Transaction period	25 Jan 2011 to 28 Feb 2014
Return transactions (total_amt < 0)	2,177
Five-number summary (selected continuous variables)
	Qty	Rate	Tax	total_amt
Min	-5	-1,499	7.35	-8,270.93
Q1	1	312	98.28	762.45
Median	3	710	199.08	1,754.74
Q3	4	1,109	365.72	3,569.15
Max	5	1,500	787.50	8,287.50
Frequency tables (highlights)
Store type	Transactions		Product category	Transactions
e-Shop	9,311		Books	6,069
MBR	4,661		Electronics	4,898
Flagship store	4,577		Home and kitchen	4,129
TeleShop	4,504		Footwear	2,999
			Clothing	2,960
			Bags	1,998

Gender split: M 11,811 and F 11,233.

Answers to the business questions
#	Question	Answer
4a	Time period	25 Jan 2011 to 28 Feb 2014
4b	Negative-amount transactions	2,177
5	Category popularity by gender	Shown in the grouped bar chart (Gender × Category). Books is the most frequent category overall
6	City with most customers	City code 4, with 2,422 records, which is 10.51%
7	Top store type	e-Shop by both quantity (22,763 units) and value (about 19.82M)
8	Flagship store revenue	Electronics: 2,215,136.04; Clothing: 1,194,423.23
9	Male customers, Electronics	5,703,109.43
10	Customers with more than 10 unique transactions (no negatives)	6
11a	Age 25–35 spend	Books: 1,462,226.61; Electronics: 1,158,222.33
11b	Age 25–35 spend, 1 Jan to 1 Mar 2014	Books: 1,211,371.72; Electronics: 955,717.82 (see note below)
Business takeaways
e-Shop is the dominant channel. It handles roughly twice the units and revenue of any other store type, which suggests investing in online experience and logistics.
Books and Electronics lead in transaction volume and are also the top categories among the 25–35 segment.
About 9% of transactions are returns (2,177 of 23,053), so return rates by category and store are worth a deeper look.
Repeat buying is rare: only 6 customers exceed 10 purchases, so there is room for loyalty and retention programmes.
Notes & Limitations
Revenue figures are net of returns (negative amounts are included) unless a step says otherwise.
Age is computed relative to the date the notebook is run, so the 25–35 results will shift if re-run later. For reproducibility, use a fixed reference date.
Step 6 measures the share of transaction records per city, not of unique customers.
Step 10 counts rows per customer after removing negative-amount rows.
Step 11b: the tran_date parsing should be re-verified (dates are stored as dd-mm-yyyy strings, so they should be converted to datetime before taking min/max or filtering).
9 rows lack Gender and 8 lack city_code. They were left as-is.
