# FinTech Payment Transaction Analysis

<img width="1901" height="738" alt="Fintech_payment_Dashboard" src="https://github.com/user-attachments/assets/db8cbd43-2dae-43ff-b6c5-40c34afc33cf" />


## Project Overview

This project analyzes **500 synthetic payment transactions** to understand payment performance, bank-wise success and failure patterns, payment-method usage, and transaction trends over time.

It was built as a Data Analyst portfolio project using **Excel** and **MySQL**.

> **Note:** The dataset is synthetic (created for practice). The findings describe this dataset only, not real-world payment data.

## Business Questions

1. What is the overall payment success rate?
2. Which payment method is used the most?
3. Which bank has the highest transaction volume?
4. Which bank has the highest failure rate?
5. What are the most common reasons for failed transactions?
6. Which customer type generates the most transactions?
7. How does transaction activity change over time?

## Dataset

**File:** `Dataset/FinTech_Payment_Transactions_500.csv` (500 rows)

| Field | Description |
|---|---|
| Transaction ID | Unique ID of each transaction |
| Transaction Date | Date of the transaction |
| Customer ID | Unique ID of the customer |
| Bank | Bank used for the payment |
| Payment Method | Method used (UPI, Debit Card, Net Banking, Wallet, Credit Card) |
| Transaction Amount | Value of the transaction (₹) |
| Status | Transaction outcome (Success, Failed, Pending) |
| Failure Reason | Reason for failure, for failed transactions |
| City | City of the customer |
| Customer Type | Type of customer |
| Device | Device used for the payment |

## Tools & Skills Used

**Excel**
- Data cleaning and validation
- KPI calculations
- Pivot Tables
- Charts and dashboard creation
- Workbook sheets: Transactions, Data_Dictionary, Analysis, Payment Method, Failure Analysis, DASHBOARD

**MySQL**
- `SELECT`, `WHERE`, `GROUP BY`, `ORDER BY`
- Aggregate functions: `COUNT()`, `SUM()`, `AVG()`
- `CASE` statements
- Date-based analysis
- Success-rate and failure-rate calculations

## Analysis Performed

1. **KPI Analysis:** total transactions, total value, successful / failed / pending counts, overall success and failure rate
2. **Payment Method Analysis:** volume, value and success rate by method
3. **Bank Performance Analysis:** volume, value and failure rate by bank
4. **Failure Analysis:** failure reasons, share of total failures, failure patterns by bank
5. **Customer & City Analysis:** transactions and value by customer type and city
6. **Monthly Trend Analysis:** transaction volume and value over time

## Key Findings

| Metric | Result |
|---|---|
| Total transactions | 500 |
| Total transaction value | ₹8,50,222.76 |
| Successful transactions | 422 (84.4%) |
| Failed transactions | 60 (12%) |
| Pending transactions | 18 (3.6%) |
| Most used payment method | UPI: 267 transactions (53.4%) |
| Highest transaction volume (bank) | HDFC Bank: 110 transactions |
| Highest failure rate (bank) | State Bank of India: 15% |
| Top failure reason | Fraud Check: 14 failures (23.3% of all failures) |

### Transactions by Payment Method

| Payment Method | Transactions |
|---|---|
| UPI | 267 |
| Debit Card | 80 |
| Net Banking | 65 |
| Wallet | 46 |
| Credit Card | 42 |

### Bank Failure Rate

| Bank | Failure Rate |
|---|---|
| State Bank of India | 15.00% |
| HDFC Bank | 12.73% |
| Axis Bank | 12.38% |
| Kotak Mahindra Bank | 12.09% |
| ICICI Bank | 7.45% |

### Payment Failure Reasons

| Reason | Failures |
|---|---|
| Fraud Check | 14 |
| Bank Declined | 12 |
| Insufficient Balance | 10 |
| Incorrect PIN | 10 |
| Network Error | 6 |
| Server Downtime | 4 |
| Daily Limit Exceeded | 4 |

## Business Recommendations

- **Review Fraud Check failures** to find possible false positives and improve payment completion.
- **Investigate State Bank of India failures**, since it has the highest failure rate, to find the root cause.
- **Monitor UPI performance closely**, as it carries over half of all transactions.
- **Track success and failure rates regularly** (for example, monthly) to catch operational issues early.

## Project Structure

```text
FinTech_Payment_Transaction_Analysis/
│
├── Dataset/
│   └── FinTech_Payment_Transactions_500.csv
│
├── Excel/
│   └── FinTech_Payment_Transactions_Analysis.xlsx
│
├── SQL/
│   └── Fintech_Payment_Analysis.sql
│
├── Dashboard/
│   └── Fintech_payment_Dashboard.png
│
└── README.md
```

## How to Use

1. Open the CSV in `Dataset/` to view the raw data.
2. Open the Excel file in `Excel/` to see the Pivot Tables, KPIs and the DASHBOARD sheet.
3. Open the SQL file in `SQL/` to see the MySQL queries used for the analysis.

## Author

**Chandani Jaiswal**, aspiring Data Analyst
GitHub: [chandanijaiswal](https://github.com/chandanijaiswal)
