# Bank Loan Analysis
 
A data analysis project that explores a bank's loan portfolio to evaluate lending performance, repayment trends, and borrower risk. 
Built using Python in a Jupyter Notebook with `pandas`, `matplotlib`, `seaborn`, and `plotly`.

## Dataset
 
The analysis uses `financial_loan.xlsx`, which contains loan-level records with fields including:
 
- `id`, `address_state`, `application_type`, `emp_length`, `emp_title`
- `grade`, `sub_grade`, `home_ownership`, `term`, `verification_status`
- `issue_date`, `last_credit_pull_date`, `last_payment_date`
- `loan_amount`, `total_payment`, `installment`, `int_rate`, `dti`
- `loan_status`, `purpose`, `annual_income`

## Tech Stack
 
| Category | Tools / Libraries |
|---|---|
| Language | Python 3.11 |
| Environment | Jupyter Notebook |
| Data Handling | `pandas`, `numpy` |
| Static Visualization | `matplotlib`, `seaborn` |
| Interactive Visualization | `plotly.express` |
| Data Source | Excel (`.xlsx`) |

##  Key Analyses & Visualizations
 
- **Core KPIs:** Total Loan Applications, Total Funded Amount, Total Amount Received, Average Interest Rate, Average DTI
- **MTD Metrics:** Month-to-date applications, funded amount, and amount received
- **Loan Quality:** Good Loan vs. Bad Loan breakdown (counts, amounts, percentages)
- **Monthly Trends:** Funded amount, amount received, and application volume over time
- **Regional Analysis:** Total funded amount by U.S. state
- **Loan Term Analysis:** Funded amount distribution by loan term (donut chart)
- **Employment Length Analysis:** Funded amount by years of employment
- **Loan Purpose Analysis:** Funded amount by stated purpose of the loan
- **Home Ownership Analysis:** Funded amount by home ownership status (treemap)
