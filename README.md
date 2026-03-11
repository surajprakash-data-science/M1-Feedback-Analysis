# Apple M1 Customer Feedback Analysis

## Overview
This project analyzes customer feedback related to Apple's **M1 chip** to understand the factors influencing purchasing behavior.  
The analysis focuses on identifying relationships between **customer demographics, product perceptions, brand trust, and purchasing decisions**.

The dataset contains survey responses about Apple products, user preferences, and their likelihood of purchasing devices powered by the M1 chip.

The goal of this project is to:
- Perform **exploratory data analysis (EDA)**
- Identify patterns influencing **M1 purchase decisions**
- Understand **customer behavior and product perception**

---

# Dataset Description

## Feature Types

### Numerical Features
- `age_computer`
- `appleproducts_count`

### Categorical Features
- `trust_apple`
- `user_pcmac`
- `income_group`
- `age_group`
- `gender`
- `interest_computers`
- `familiarity_m1`
- `f_batterylife`
- `f_price`
- `f_size`
- `f_multitasking`
- `f_performance`
- `f_noise`
- `f_neural`
- `f_synergy`
- `f_performanceloss`
- `m1_consideration`
- `status`
- `domain`

### Target Variable
- `Purchased`

---

# Analysis Performed

## 1. Univariate Analysis

### Numerical Features
Techniques used:
- `describe()`
- Histogram
- KDE plot
- Skewness analysis
- Null value check
- Duplicate check
- Boxplots

**Findings**

**age_computer**
- Moderately right skewed distribution.

**appleproducts_count**
- Moderately right skewed
- Contains several outliers.

---

### Categorical Features
Techniques used:
- Value Counts
- Bar Plots

**Key Observations**

- **trust_apple:** Most respondents trust the Apple brand.
- **user_pcmac:** Majority of respondents are Mac users.
- **familiarity_m1:** Slightly higher unfamiliarity but overall balanced awareness.
- **gender:** Majority of respondents are male.
- **interest_computers:** Most users have moderate to high interest in computers.

**Product Feature Preferences**

- **Battery Life:** Highly preferred.
- **Price:** Most users prefer medium to high price segments.
- **Size:** Moderate thickness is preferred.
- **Multitasking:** Highly important feature.
- **Noise:** Quiet operation is highly preferred.
- **Performance:** Mostly considered very important.
- **Neural Engine:** Moderately important.
- **Synergy (Apple Ecosystem):** Moderate to highly important.
- **Performance Loss:** Slight performance loss is moderately acceptable.

**Demographic Distribution**

- **Age Group:** Groups 2 and 3 dominate the dataset.
- **Income Group:** Groups 1–3 form the majority.
- **Status:** Mostly students and employed individuals.
- **Domain:** Mostly IT & Technology, Marketing, and Business.

**Target Variable**

- `Purchased` is **significantly imbalanced**.

---

# 2. Bivariate Analysis

### Techniques Used

**Numerical vs Numerical**
- Scatter Plots
- Histograms
- Boxplots

**Numerical vs Categorical**
- Side-by-side Boxplots
- Bar Charts

**Categorical vs Categorical**
- Crosstabs
- Success Ratio Analysis

Intiutively observed good predictors:

- domain
- status
- income_group
- age_group
- trust_apple
- interest_computers
- user_pcmac
- appleproducts_count
- familiarity_m1

---

## Relationship Between Product Features and Purchase

| Feature | Observation |
|------|------|
| **Battery Life** | No strong pattern observed |
| **Price** | Higher purchase likelihood when low price sensitivity exists |
| **Size** | Moderate thickness increases purchase likelihood |
| **Multitasking** | Strong positive impact on purchase |
| **Neural Engine** | Purchase higher when rated either very important or not important |
| **Synergy** | Seamless ecosystem increases purchase interest |
| **Performance Loss** | Buyers tolerate small performance loss |
| **Performance** | Extremely performance-focused users purchase slightly less |
| **Noise** | No clear pattern |

---

# Key Behavioral Insights

- Income Group **1 represents lowest income** and **7 highest income**.
- Higher income groups mainly consist of **employed IT & Technology professionals**.
- **Higher age groups tend to have higher incomes**.

Customer behavior patterns:

- Users highly considering M1 are also **familiar with the chip**.
- Respondents with **maximum familiarity and consideration score (5)** are most likely to purchase.
- **Mac users often own multiple Apple products**.
- Users who **trust Apple** usually have **moderate to high interest in computers**.
- Mac users show **higher interest in technology**.

Purchase intent indicators:

- Users with **moderate to high computer interest** are more likely to purchase.
- **Long-term users (2–7 years)** are mostly Mac users.
- **Users with <1 year usage are also heavily Mac users**, indicating **recent strong Mac sales**.
- Strong **brand trust among Mac users**, indicating high customer satisfaction.

---

# 3. Multivariate Analysis

### Technique Used
- **Correlation Heatmap**

### Key Findings

- Strong positive correlation between:
  - `appleproducts_count`
  - `user_pcmac`

  → Users with Macs typically own more Apple products.

- Moderate correlation between:
  - `age_group`
  - `income_group`

  → Older respondents tend to have higher incomes.

- `familiarity_m1` positively correlates with:
  - `interest_computers`
  - `m1_consideration`

  → Tech-savvy users are more aware of M1 and consider it more.

- Performance-related features show internal correlations:
  - `f_multitasking`
  - `f_noise`
  - `f_performance`
  - `f_neural`

  → Users evaluate technical specifications together.

- `Purchased` shows **weak correlations overall**, with slight positive links to:
  - Being a **Mac user**
  - Prior **M1 consideration**

---

# Tools & Libraries Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

---

# Project Workflow

1. Data Understanding
2. Data Cleaning
3. Univariate Analysis
4. Bivariate Analysis
5. Multivariate Analysis
6. Insight Extraction

---

# Key Takeaways

- Apple ecosystem loyalty strongly influences purchase decisions.
- Mac users are significantly more likely to own multiple Apple devices.
- Interest in computers correlates with purchase intent.
- Performance features tend to be evaluated as a combined package.
- Purchase behavior is influenced more by **ecosystem trust and familiarity** than by individual hardware specifications.

---

# Future Work

- Handle class imbalance in `Purchased`.
- Build predictive models:
  - Logistic Regression
  - Random Forest
  - Gradient Boosting
- Apply **PCA** to combine feature preference variables.
- Perform **feature importance analysis** to identify strongest purchase drivers.

---

# Author

**Suraj Prakash Singh**

Data Analytics | Machine Learning | Data Visualization