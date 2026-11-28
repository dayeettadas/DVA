# DVA

Contains projects on Data Analysis using Python

# 🛒 Retail Case Study

> Exploratory data analysis of a retail store's **customers, products and transactions** using **Python (pandas, NumPy, Matplotlib)**. Case study from **AnalytixLabs**.

---

## 📑 Table of Contents
1. [Objective](#-objective)
2. [Dataset](#-dataset)
3. [Tools & Libraries](#-tools--libraries)
4. [Approach: Step-by-Step](#-approach-step-by-step)
5. [Key Findings](#-key-findings)
6. [Notes & Limitations](#-notes--limitations)
7. [How to Run](#-how-to-run)
8. [Repository Structure](#-repository-structure)

---

## 🎯 Objective

A retail store wants to track its **day-to-day transactions** and **customers across locations**, including **purchases and returns** across product categories. This project builds a report of metrics and inferences to answer:

- How do the **three source tables** combine into one customer-level view?
- What does the merged data look like (**data types, distributions, missing values**)?
- What is the **time span** of the data, and how many transactions are **returns** (negative amounts)?
- Which **product categories** are most popular by **gender**?
- Which **city** has the most customers?
- Which **store type** sells the most by **value** and by **quantity**?
- How much **revenue** do specific category, store, gender and age segments generate?
- How many customers are **repeat buyers** (more than 10 transactions)?

---

## 📂 Dataset

The data comes as **three tables** (originally sheets in `Retail Data.xlsx`, loaded here as CSVs):

| File | Description | Key Columns |
|------|-------------|-------------|
| `Customer.csv` | Customer demographics | `customer_Id`, `DOB`, `Gender`, `city_code` |
| `prod_cat_info.csv` | Product hierarchy | `prod_cat_code`, `prod_cat`, `prod_sub_cat_code`, `prod_subcat` |
| `Transactions.csv` | Transaction records | `transaction_id`, `cust_id`, `tran_date`, `prod_subcat_code`, `prod_cat_code`, `Qty`, `Rate`, `Tax`, `total_amt`, `Store_type` |

**Business logic:** a **negative** `Qty` / `total_amt` represents a **returned** item.

---

## 🛠 Tools & Libraries

- **Python 3**
- **pandas**, **NumPy**: data wrangling and aggregation
- **Matplotlib**: histograms and bar charts
- **datetime**: age calculation
- **Jupyter Notebook**

---

## 🔍 Approach: Step-by-Step

### 1️⃣ Merge datasets into `Customer_final`
The requirement was to **keep every customer who has made a transaction**, so `Transactions` is the base table and both joins are **left joins**.

- `Transactions` ⟕ `Customer` on `cust_id = customer_Id`
- Result ⟕ `Product Hierarchy` on **both** `prod_subcat_code = prod_sub_cat_code` **and** `prod_cat_code`

> 💡 Sub-category codes **repeat across categories**, so joining on sub-category alone would create wrong matches and duplicate rows. A **composite key** is needed.

**Result:** **23,053 rows × 17 columns**

### 2️⃣ Summary report of the merged data
- **a. Column names & data types**: `DataFrame.info()` (8 integer, 3 float, 6 object columns; `Gender` has 9 nulls and `city_code` has 8 nulls)
- **b. Top / bottom 10 observations**: `head(10)` and `tail(10)`
- **c. Five-number summary** (min, Q1, median, Q3, max): custom `create_summary()` function using `quantile()`, cross-checked against `describe()`
- **d. Frequency tables** for all categorical variables: `value_counts()` in a loop

### 3️⃣ Visualisations
- **Histograms** for all numeric columns using `hist()`
- **Frequency bar charts** for every categorical column using `value_counts().plot(kind='bar')`

### 4️⃣ Time period & returns
- **a.** Minimum and maximum of `tran_date`
- **b.** Count of rows where `total_amt < 0`

### 5️⃣ Category popularity by gender
- **Cross-tabulation** of `Gender × prod_cat` (`pd.crosstab`), plotted as a **grouped bar chart**

### 6️⃣ City with the most customers
- `value_counts()` on `city_code`, taking the **top city** and its **percentage share**

### 7️⃣ Best store type by value and quantity
- `groupby('Store_type')` with the **sum** of `Qty` and `total_amt`, then `idxmax()` on each

### 8️⃣ Flagship store revenue: Electronics & Clothing
- Filter `Store_type == 'Flagship store'` and `prod_cat ∈ {Electronics, Clothing}`, then **sum** `total_amt` by category

### 9️⃣ Male customers: Electronics revenue
- Filter `Gender == 'M'` and `prod_cat == 'Electronics'`, then **sum** `total_amt`

### 🔟 Customers with more than 10 unique transactions
- Remove rows with `total_amt <= 0`
- Count transactions per `cust_id`
- Keep customers with **count > 10**

### 1️⃣1️⃣ Customers aged 25–35
- Convert `DOB` to datetime and derive **Age** (`(today − DOB).days // 365`)
- **a.** Filter Age 25–35 and `prod_cat ∈ {Electronics, Books}`, then **sum** `total_amt` by category
- **b.** Filter transactions from **1 Jan 2014 to 1 Mar 2014** and **sum** `total_amt`

---

## 📊 Key Findings

### Data overview
| Metric | Value |
|--------|-------|
| **Transactions (rows)** | 23,053 |
| **Columns after merge** | 17 |
| **Transaction period** | 25 Jan 2011 to 28 Feb 2014 |
| **Return transactions** (`total_amt < 0`) | **2,177** |

### Five-number summary (selected continuous variables)
| | Qty | Rate | Tax | total_amt |
|---|---:|---:|---:|---:|
| **Min** | -5 | -1,499 | 7.35 | -8,270.93 |
| **Q1** | 1 | 312 | 98.28 | 762.45 |
| **Median** | 3 | 710 | 199.08 | 1,754.74 |
| **Q3** | 4 | 1,109 | 365.72 | 3,569.15 |
| **Max** | 5 | 1,500 | 787.50 | 8,287.50 |

### Frequency tables (highlights)

**Store type**
| Store Type | Transactions |
|---|---:|
| **e-Shop** | 9,311 |
| MBR | 4,661 |
| Flagship store | 4,577 |
| TeleShop | 4,504 |

**Product category**
| Category | Transactions |
|---|---:|
| **Books** | 6,069 |
| Electronics | 4,898 |
| Home and kitchen | 4,129 |
| Footwear | 2,999 |
| Clothing | 2,960 |
| Bags | 1,998 |

**Gender:** **M** 11,811 | **F** 11,233

### ✅ Answers to the business questions

| # | Question | Answer |
|---|----------|--------|
| **4a** | Time period of data | **25 Jan 2011 to 28 Feb 2014** |
| **4b** | Negative-amount transactions | **2,177** |
| **5** | Category popularity by gender | See grouped bar chart. **Books** is the most frequent category overall |
| **6** | City with most customers | **City code 4**: 2,422 records, **10.51%** |
| **7** | Top store type (value & quantity) | **e-Shop** (22,763 units, about 19.82M) |
| **8** | Flagship store revenue | **Electronics: 2,215,136.04** / **Clothing: 1,194,423.23** |
| **9** | Male customers, Electronics | **5,703,109.43** |
| **10** | Customers with more than 10 unique transactions | **6** |
| **11a** | Age 25–35 spend | **Books: 1,462,226.61** / **Electronics: 1,158,222.33** |
| **11b** | Age 25–35 spend, 1 Jan to 1 Mar 2014 | Books: 1,211,371.72 / Electronics: 955,717.82 |

### 💼 Business takeaways
- **e-Shop dominates**, handling roughly **2× the units and revenue** of any other store type. Invest in the online experience and logistics.
- **Books** and **Electronics** lead in transaction volume and are the top categories for the **25–35 age group**.
- About **9% of transactions are returns** (2,177 of 23,053). Return rates by category and store are worth a closer look.
- **Repeat buying is rare**: only **6 customers** exceed 10 transactions, so there is room for **loyalty and retention programmes**.

---

## ⚠️ Notes & Limitations

- Revenue figures are **net of returns** (negative amounts included) unless stated otherwise.
- **Age** is calculated relative to the date the notebook is run, so the 25–35 results will shift on re-run.
- **Step 6** measures the share of **transaction records** per city, not unique customers.
- **Step 10** counts rows per customer after removing negative-amount rows.
- `tran_date` is stored as a `dd-mm-yyyy` **string**, so it must be converted to datetime before taking min/max or filtering by date.
- **9 rows** lack `Gender` and **8 rows** lack `city_code`. They were left as-is.

---

## ▶️ How to Run

```bash
# 1. Clone the repository
git clone https://github.com/<your-username>/<repo-name>.git
cd <repo-name>

# 2. Install dependencies
pip install pandas numpy matplotlib jupyter

# 3. Place Customer.csv, prod_cat_info.csv and Transactions.csv in the data/ folder

# 4. Launch the notebook
jupyter notebook Case_Study1_Solution.ipynb
```

> Update the `filepath` variable in the notebook (for example, `filepath = "data/"`) to point to your local data folder.
---

⭐ If you found this useful, feel free to star the repo!
