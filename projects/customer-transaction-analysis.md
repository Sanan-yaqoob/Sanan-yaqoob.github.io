# FinTech Customer Behaviour & Transaction Analysis

An end-to-end data analytics project investigating transaction performance, payment failures, unusual transaction activity and customer churn within a fictional fintech banking environment.

**Technologies:** Python | Pandas | NumPy | SQL | Power BI | DAX

[View the source code on GitHub](https://github.com/Sanan-yaqoob/customer-transaction-analysis)

---

## 1. Project Overview

Financial technology companies rely on transaction data to understand payment performance, monitor customer activity and identify potential risks to customer retention.

This project simulates a fintech banking environment using **100,000 fictional transaction records across 5,000 customers**. The objective is to explore transaction behaviour, investigate payment failures, analyse customer churn and translate the findings into actionable business recommendations.

The project follows a practical data analytics workflow, starting with data exploration and preparation in Python, progressing through SQL-based analysis, and concluding with interactive Power BI dashboards.

Rather than focusing solely on numerical summaries, the analysis aims to understand the business implications behind the data.

### Project Objectives

The investigation focuses on the following questions:

- Which transaction types and channels are most frequently used?
- How successful are transactions, and what are the most common reasons for failure?
- How does transaction activity change over time?
- Which customer segments and regions demonstrate different behavioural patterns?
- Is there an association between repeated transaction failures and customer churn?
- Which customers or transaction patterns may require further investigation?

---

## 2. Dataset Description

The project uses two related datasets containing fictional banking information.

### Transaction Dataset

The transaction dataset contains 100,000 records, with each row representing an individual transaction.

| Column | Description |
|---|---|
| transaction_id | Unique transaction identifier |
| customer_id | Identifier linking transactions to customers |
| transaction_timestamp | Date and time of transaction |
| transaction_type | Type of financial transaction |
| channel | Channel used to complete the transaction |
| amount_gbp | Transaction amount in GBP |
| transaction_status | Successful or Failed |
| failure_reason | Reason recorded for unsuccessful transactions |
| fee_revenue_gbp | Revenue generated through transaction fees |
| is_unusual_amount | Indicator identifying unusual transaction amounts |

### Customer Dataset

The customer dataset contains 5,000 individual customer records.

| Column | Description |
|---|---|
| customer_id | Unique customer identifier |
| customer_segment | Customer classification |
| region | Customer's geographical region |
| age | Customer age |
| tenure_months | Length of customer relationship in months |
| is_churned | Indicates whether a customer has churned |

The two datasets are connected using `customer_id`, allowing transaction-level activity to be analysed alongside customer-level characteristics.

---

## 3. Tools & Technologies

| Technology | Purpose |
|---|---|
| Python | Data exploration and analytical processing |
| Pandas | Data cleaning, manipulation and aggregation |
| NumPy | Numerical operations |
| Matplotlib | Data visualisation |
| SQL | Structured querying and analytical investigation |
| Power BI | Interactive reporting and dashboard development |
| DAX | Measures and calculated columns |
| Git & GitHub | Version control and project documentation |

---
## 4. Python Analysis & Data Exploration

Python was used to analyse transaction performance, customer behaviour, payment failures, revenue patterns and unusual transactions. Pandas handled data manipulation and aggregation, while Matplotlib supported data visualisation.

### 4.1 Data Quality & Validation

Data integrity checks were performed to identify duplicate records, invalid transaction amounts, incorrect status values and transactions linked to non-existent customers.

**Example – Validation checks**
```python
assert customers["customer_id"].is_unique
assert transactions["transaction_id"].is_unique
assert transactions["customer_id"].isin(customers["customer_id"]).all()
assert transactions["amount_gbp"].ge(0).all()
assert transactions["transaction_status"].isin(
    ["Successful", "Failed"]
).all()
```

### 4.2 Transaction Performance Analysis

Key performance indicators were calculated to establish an overview of transaction activity and payment reliability.

**Key findings:**
- Total transactions: 100,000
- Successful transactions: 91,905 (91.91%)
- Failed transactions: 8,095 (8.09%)
- Total fee revenue: £53,946.15

### 4.3 Transaction Type & Failure Analysis

Transactions were grouped by type to compare activity volumes, failure rates and common failure reasons.

Failure rates were calculated using the proportion of failed transactions relative to total transactions within each category, allowing fair comparisons across transaction types.

### 4.4 Customer Activity & Behaviour

Customer-level aggregation was used to examine transaction frequency, total transaction values and failed payments.

The analysis also identified the 20 most active customers and compared transaction activity and fee revenue across customer segments.

### 4.5 Customer Churn & Failure Rate Analysis

A key investigation examined the relationship between payment failures and customer churn.

Individual customer failure rates were calculated, and customers were classified into four groups:

- No failures
- Below 5% failure rate
- 5% to under 10%
- 10% or higher

**Key findings:**

| Failure Band | Customers | Churn Rate |
|---|---:|---:|
| No failures | 1,062 | 6.78% |
| Below 5% | 721 | 7.77% |
| 5%–under 10% | 1,548 | 7.69% |
| 10% or higher | 1,669 | 11.98% |

Customers experiencing higher transaction failure rates demonstrated a higher observed churn rate, highlighting a potential relationship between payment reliability and customer retention.

### 4.6 Fee Revenue Analysis

Fee revenue was aggregated by customer segment to compare:

- Customer numbers
- Transaction volumes
- Total fee revenue
- Average fee revenue per transaction

This helped identify differences in financial contribution across customer segments.

### 4.7 Unusual Transaction Review

Transactions flagged by the unusual amount indicator were extracted, ranked by transaction value and exported for further investigation.

The top 500 flagged transactions were saved as `unusual_transactions_review.csv`.

Unusual transaction amounts were treated as investigation indicators rather than confirmed fraudulent activity.

### 4.8 Monthly Performance Analysis

Monthly transaction data was aggregated to examine changes in transaction volumes, fee revenue, failed payments and failure rates.

The results were exported to `monthly_trends.csv` for further analysis and reporting.

### 4.9 Python Visualisations

Matplotlib was used to generate three visualisations:

1. Transaction Volume by Type
![Transaction Volume by Type]([outputs/transaction_mix.png](https://github.com/Sanan-yaqoob/customer-transaction-analysis/blob/main/outputs/transaction_mix.png))
2. Fee Revenue by Customer Segment
![Fee Revenue by Customer Segment]([outputs/fee_revenue_by_segment.png](https://github.com/Sanan-yaqoob/customer-transaction-analysis/blob/main/outputs/fee_revenue_by_segment.png))
3. Customer Churn Rate by Failure Band
![Customer Churn Rate by Failure Band]([outputs/churn_by_failure_band.png](https://github.com/Sanan-yaqoob/customer-transaction-analysis/blob/main/outputs/churn_by_failure_band.png))

### Analysis Summary

The Python analysis provided insights into transaction performance, customer engagement, payment reliability, churn patterns and revenue contribution. The resulting datasets and visualisations formed the foundation for further SQL analysis and Power BI dashboard development.

## 5. SQL Analysis

SQL was used to demonstrate structured querying and investigate transaction and customer behaviour.

The SQL scripts are available in the `sql/` directory:

- `schema.sql`
- `analysis_queries.sql`

### Example 1 – Transaction status summary

```sql
SELECT
    transaction_status,
    COUNT(*) AS transaction_count
FROM transactions
GROUP BY transaction_status
ORDER BY transaction_count DESC;
```

**Explanation:**

This query groups transactions by status and calculates the number of successful and failed transactions. It provides a simple overview of transaction performance.

### Example 2 – Transaction failure reasons

```sql
SELECT
    failure_reason,
    COUNT(*) AS failure_count
FROM transactions
WHERE transaction_status = 'Failed'
GROUP BY failure_reason
ORDER BY failure_count DESC;
```

**Explanation:**

This query identifies the most frequently recorded transaction failure reasons. The results can help prioritise areas for further operational investigation.

### Example 3 – Customer transaction activity

```sql
SELECT
    customer_id,
    COUNT(*) AS total_transactions,
    SUM(
        CASE
            WHEN transaction_status = 'Failed'
            THEN 1
            ELSE 0
        END
    ) AS failed_transactions
FROM transactions
GROUP BY customer_id
ORDER BY failed_transactions DESC;
```

**Explanation:**

This query aggregates transaction activity at customer level, identifying customers with higher numbers of failed transactions.

These examples illustrate the analytical approach; the complete SQL scripts are available in the repository.

---

## 6. Key Analysis & Findings

### 6.1 Transaction Overview

The first stage of the investigation examined transaction volumes, transaction types, payment channels, transaction values and fee revenue.

**Overall transaction performance:**

| Metric | Result |
|---|---:|
| Total transactions | 100,000 |
| Successful transactions | 91,905 |
| Failed transactions | 8,095 |
| Success rate | 91.91% |
| Failure rate | 8.09% |
| Total fee revenue | £53,946.15 |
| Unusual transactions | 582 |

**Key observations:**

- The majority of transactions were completed successfully.
- Failed transactions accounted for 8.09% of total transaction activity.
- Transaction activity and fee revenue provide useful indicators of operational and financial performance.
- The unusual transaction indicator identified 582 records for additional review.

**Transaction Type Distribution**

![Transaction Type Distribution](outputs/transaction_mix.png)

The transaction mix visualisation provides an overview of how transaction activity is distributed across different transaction types.

### 6.2 Transaction Failure Analysis

The second stage investigated unsuccessful transactions to understand where payment issues were occurring.

The analysis focused on:

- Failed transaction volumes by transaction type.
- Failure rates across different payment channels.
- Most frequently recorded failure reasons.
- Changes in failed transaction volumes over time.

**Key business consideration:**

A high overall transaction success rate does not necessarily mean payment operations are performing optimally. Even a relatively small proportion of failed transactions can create customer dissatisfaction and additional operational costs.

Investigating the reasons behind failed transactions can help identify opportunities to improve payment reliability.

### 6.3 Customer Behaviour & Churn Analysis

The third stage explored customer behaviour and investigated whether transaction failure frequency was associated with customer churn.

Customer-level metrics were created by combining transaction activity with customer information.

Customers were grouped according to the number of failed transactions:

- No Failures
- 1–2 Failures
- 3–5 Failures
- 6+ Failures

**Churn analysis results:**

| Failed transaction group | Customers | Churned customers | Churn rate |
|---|---:|---:|---:|
| No failures | 1,062 | 72 | 6.78% |
| 1–2 failures | 2,818 | 226 | 8.02% |
| 3–5 failures | 1,078 | 136 | 12.62% |
| 6+ failures | 42 | 13 | 30.95% |
| **Total** | **5,000** | **447** | **8.94%** |

**Churn Rate by Failed Transaction Group**

![Churn by Failure Group](outputs/churn_by_failure_band.png)

**Key Insight**

Customers experiencing six or more failed transactions had a churn rate of 30.95%, compared with 6.78% among customers with no failed transactions.

This represents approximately 4.6 times the churn rate.

However, the six-or-more-failures group contains only 42 customers, so this result should be interpreted cautiously.

An additional finding was that customers experiencing one or two failed transactions accounted for the largest number of churned customers (226).

This makes the larger group particularly relevant for customer-retention monitoring.

The findings suggest an association between repeated transaction failures and customer churn, although they do not establish that transaction failures directly cause customers to leave.

---

## 7. Unusual Transaction Analysis

The analysis also identified transactions flagged as unusual based on transaction amount.

A total of 582 transactions were identified for additional review.

The purpose of this investigation was to highlight activity that may warrant further examination rather than automatically classify transactions as fraudulent.

The review dataset is available here:

`outputs/unusual_transactions_review.csv`

**Business relevance:**

In a real fintech environment, unusual transaction monitoring can support operational risk management and help prioritise transactions for further investigation.

An unusual transaction amount alone is not sufficient evidence of fraud. Additional information, such as customer history, transaction context and behavioural patterns, would be required before reaching a conclusion.

---

## 8. Power BI Dashboard Development

Power BI was used to transform the analytical outputs into an interactive reporting environment.

The report contains three dashboard pages, each focusing on a different area of the investigation.

### Page 1 – Transaction Overview

![Transaction Overview Dashboard](https://github.com/Sanan-yaqoob/customer-transaction-analysis/blob/main/dashboard/Transaction%20Overview.png)

This dashboard provides a high-level overview of transaction performance.

**Key components:**

- Total transaction volume.
- Successful and failed transaction counts.
- Overall transaction failure rate.
- Total transaction value.
- Total fee revenue.
- Transaction distribution by type.
- Successful versus failed transactions by type.
- Transaction volume trends over time.
- Date and channel slicers.

**Purpose:** To provide a consolidated view of transaction performance and allow users to explore activity across different dates and channels.

### Page 2 – Transaction Failure Analysis

![Transaction Failure Analysis Dashboard](https://github.com/Sanan-yaqoob/customer-transaction-analysis/blob/main/dashboard/Transaction%20Failure%20Analysis.png)

This dashboard focuses specifically on unsuccessful transactions.

**Key components:**

- Failed transactions by type.
- Failure rate by channel.
- Most common transaction failure reasons.
- Failed transaction trends over time.

**Purpose:** To help identify patterns in unsuccessful payments and highlight potential areas for operational improvement.

### Page 3 – Customer Behaviour & Churn Analysis

![Customer Behaviour & Churn Analysis Dashboard](https://github.com/Sanan-yaqoob/customer-transaction-analysis/blob/main/dashboard/Customer%20Behaviour%20%26%20Churn%20Analysis.png)

This dashboard investigates customer distribution, retention and churn behaviour.

**Key components:**

- Total customer count.
- Churned customer count.
- Customer churn rate.
- Average customer age.
- Customer distribution by region.
- Churn rate by customer segment.
- Churned versus retained customers.
- Churn rate by customer tenure.
- Churn rate by failed transaction group.
- Customer segment and region slicers.

**Purpose:** To understand customer behaviour and identify groups that may require additional retention attention.

### DAX Example – Customer Churn Rate

A DAX measure was created to calculate the proportion of customers who had churned.

```dax
Customer Churn Rate (%) =
DIVIDE(
    [Churned Customers],
    [Total Customers],
    0
)
```

**Explanation:**

The measure divides the number of churned customers by the total customer count. `DIVIDE()` provides a safe calculation by handling division by zero.

This measure was reused across customer-level visuals to maintain consistency in churn reporting.

### Dashboard Design

The report uses a consistent visual theme with navy, teal, coral and light backgrounds.

The colour choices help distinguish between general transaction performance, successful activity, failed transactions and customer churn indicators.

Interactive slicers allow users to explore different customer segments, regions, channels and reporting periods.

The complete Power BI report is available in:

`Transaction_Analysis.pbix`

---

## 9. Business Insights & Recommendations

The analysis produced several findings that could support business decision-making in a fintech environment.

| Finding | Potential business action |
|---|---|
| 8.09% of transactions failed | Investigate recurring payment failure patterns |
| Failure rates differ across transaction channels | Review channel-specific payment processes |
| Churn rates increase across higher failure groups | Monitor customers experiencing repeated failures |
| The 1–2 failure group contains 226 churned customers | Consider early customer-retention interventions |
| 582 transactions were flagged as unusual | Prioritise flagged activity for further review |

### Recommended Actions

**1. Improve payment reliability**

Investigate common failure reasons and identify whether particular transaction types or channels require operational improvements.

**2. Introduce early customer monitoring**

Monitor customers experiencing repeated failed transactions, rather than waiting until payment problems become more frequent.

**3. Prioritise retention opportunities**

The 1–2 failure group contains a substantial number of churned customers. This group could be considered for early intervention and customer-experience improvements.

**4. Strengthen transaction monitoring**

Review unusual transaction amounts alongside additional customer and transaction information to determine whether further investigation is necessary.

**5. Monitor performance regularly**

Use transaction and customer dashboards to track changes in payment success rates, failure patterns, revenue and churn.

These recommendations are based on observed patterns and should be validated through further investigation before implementation.

---

## 10. Project Limitations

Several limitations should be considered when interpreting the results:

- The datasets are fictional and do not represent real banking customers or transactions.
- The association between transaction failures and churn does not establish causation.
- The group experiencing six or more failures contains a relatively small number of customers.
- Unusual transaction amounts do not automatically indicate fraudulent activity.
- Further investigation would be needed to understand other factors influencing customer churn.

---

## 12. Conclusion

This project demonstrates how transaction-level and customer-level data can be used together to investigate operational performance and customer retention within a fintech environment.

By combining Python-based data exploration, SQL querying, customer-level analysis and interactive Power BI reporting, the project transforms raw transaction data into meaningful business insights.

One of the most notable findings was the association between repeated transaction failures and higher customer churn rates. This highlights the potential value of transaction performance monitoring as part of a wider customer-retention strategy.

Overall, the project demonstrates a practical approach to data analytics, from initial data exploration and processing through to visualisation, interpretation and business recommendations.

---
**Project Focus:** Data Analytics | FinTech | Transaction Monitoring | Customer Behaviour | Customer Retention | Business Intelligence
