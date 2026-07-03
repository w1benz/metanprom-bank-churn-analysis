# Metanprom Bank — Customer Churn Analysis

Exploratory data analysis identifying the profile of bank customers who
are likely to churn, based on personal characteristics and banking
product usage patterns.

> **Note on data:** this project uses a training dataset provided by
> **Yandex Practicum** (Data Analyst program) as part of a learning
> simulation. The dataset and project brief were provided by Yandex
> Practicum; all data cleaning, correlation analysis, and conclusions
> below were built and written independently.

**Notebook:** [`EDA_Metanbank_full.ipynb`](./EDA_Metanbank_full.ipynb)

---

## 1. Business Context

"Metanprom" bank wants to understand which customers are most likely to
churn (stop using the bank's services), in order to design targeted
retention strategies and reduce customer loss.

**Goal:** Conduct exploratory data analysis to identify the profile of
customers who tend to leave the bank.

**Tasks:**
1. Load the data and get familiar with its contents
2. Preprocess the data
3. Conduct exploratory data analysis — examine the data in detail and
   study the relationship between churn and other customer attributes
4. Formulate conclusions and recommendations based on the analysis

---

## 2. Tech Stack

- **Python** (pandas, numpy)
- **Matplotlib / Seaborn** — visualizations (bar charts, histograms, boxplots, KDE plots, scatter plots)
- **phik** — non-linear correlation analysis (φK coefficient) between churn and mixed categorical/numeric attributes
- **Jupyter Notebook**

---

## 3. Dataset

Two source datasets, merged into a single working dataframe (10,000
customers total).

### `bank_information.csv` — banking product usage
| Field | Description |
|---|---|
| `userid` | Customer ID |
| `score` | Credit scoring points |
| `Objects` | Number of properties owned by the customer |
| `Balance` | Customer's account balance |
| `Products` | Number of bank products the customer uses |
| `CreditCard` | Whether the customer has a credit card |
| `Loyalty` | Whether the customer is considered active |
| `estimated_salary` | Customer's estimated salary |
| `Churn` | Whether the customer left the bank |

### `clients_information.csv` — personal information
| Field | Description |
|---|---|
| `userid` | Customer ID |
| `LastName` | Customer's last name |
| `FirstName` | Customer's first name |
| `City` | City of the customer's first contact |
| `Gender` | Gender |
| `Age` | Age |

---

## 4. Methodology

1. **Preprocessing** — standardized column names from CamelCase to
   snake_case (via a custom conversion function), optimized integer data
   types, examined missing values (36% missing in `balance`, analyzed as
   MNAR/MCAR/MAR and kept rather than dropped), engineered an `is_balance`
   indicator flag, checked for explicit and implicit duplicates (none
   found), and merged both datasets into a single working dataframe
2. **Exploratory analysis**
   - Discrete numeric data (number of properties, number of products) —
     value distributions and typical ranges
   - Continuous numeric data (balance, credit score, estimated salary,
     age) — descriptive statistics, histograms, and boxplots to identify
     outliers and distribution shape
   - Binary/categorical data (gender, city, credit card, loyalty
     participation) — value-share breakdowns and visualizations
3. **Correlation analysis** — computed a **φK correlation matrix**
   specifically against the `churn` target, to identify which attributes
   are most associated with customer attrition
4. **Relationship analysis** — for each significant attribute, compared
   churn share by segment (city, gender, credit card, loyalty
   participation, number of products) against the overall average;
   compared age, balance, salary, and credit score distributions between
   loyal and disloyal customers using overlaid histograms and KDE plots;
   searched for patterns via scatter plots (age vs. balance)

---

## 5. Key Insights

**Customer base overview**
Of 10,000 customers analyzed, half are based in Yaroslavl, with the
remaining half split evenly between Rostov Veliky and Rybinsk. 54% are
women, and the average age is 39. Most customers use 1–2 bank products,
70% hold a credit card, and 51% participate in the loyalty program.
**Overall churn rate: 20%.**

**Strongest churn correlates (φK)**
1. **Number of products** (φK = 0.57) — by far the strongest signal.
   Customers with a single product churn at **27%**, vs. just **8%** for
   customers with two products.
2. **Age** (φK = 0.49) — disloyal customers skew toward **40–50 years
   old**, while loyal customers cluster around **30–40**.
3. **Loyalty program participation** (φK = 0.24) — non-participants churn
   at **27%** vs. **14%** for participants.

**Regional differences**
**Rostov Veliky** has a notably higher churn rate (**~32%**) than
Yaroslavl or Rybinsk (**~16%** each) — a clear regional outlier worth
investigating locally.

**Gender gap**
Women churn at a higher rate than men — **25% vs. 16%**.

**Counter-intuitive balance finding**
Customers with **no stated balance** are actually *more* loyal (14%
churn) than customers who do have a balance on record (24% churn) — the
opposite of what might be assumed. Estimated salary and balance amount
themselves showed no meaningful relationship with churn once this
segment effect was accounted for.

**Weak/no signal**
Number of properties owned, credit card ownership, and credit score all
showed little to no meaningful relationship with churn — despite being
intuitive candidates, they didn't hold up in the data.

---

## 6. Recommendations

1. **Prioritize retention efforts on the 40–50 age segment** — this
   group shows the clearest elevated churn risk and represents the
   highest-leverage retention target.
2. **Drive product cross-sell** — moving single-product customers to a
   second product is associated with a churn drop from 27% to 8%, making
   this the single strongest lever identified in the data.
3. **Grow loyalty program enrollment** — non-participants churn at nearly
   2x the rate of participants; targeted incentives to join could
   meaningfully reduce attrition.
4. **Investigate Rostov Veliky specifically** — its churn rate is roughly
   double that of the other two cities, suggesting a local, addressable
   cause (competition, service quality, local offering) rather than a
   company-wide issue.
5. **Consider further segmentation** — a deeper breakdown (e.g. combining
   age, product count, and region) could sharpen targeting beyond these
   individual-factor findings.

---

## 7. Repository Structure

```
.
├── README.md
└── EDA_Metanbank_full.ipynb
```

---

## Author

**Vladislav Wiesner**
[LinkedIn](https://www.linkedin.com/in/vladislav-wiesner-317048300/) · [GitHub](https://github.com/w1benz)
