# Royal Bank of Canada (RBC) Client Project Experience – Data Analyst Interview Explanation

## Project Overview

I was working for the **Royal Bank of Canada (RBC)** client in the **Banking Operations / Business Intelligence / Reporting Analytics** domain. The project focused on transforming raw operational and financial data into actionable insights for management, compliance teams, operations leaders, and senior stakeholders.

The main objective was to improve reporting accuracy, automate manual MIS processes, track KPIs, identify risks, monitor service levels, and support business decisions using data.

RBC being a large banking client, data came from multiple systems such as:

- Core banking transaction systems  
- Customer onboarding systems  
- Loan / mortgage systems  
- Credit card systems  
- CRM tools  
- Excel trackers  
- CSV flat files  
- SQL databases  
- Shared business reports  

My role was to collect, clean, validate, analyze, and visualize this data using **Excel, SQL, Power BI, and basic Python automation where required**.

---

# My Key Responsibilities

# Daily Activities

## 1. Daily MIS / Operations Reporting

Every morning, I prepared daily performance reports for operations managers.

### Examples:

- Number of customer requests processed  
- Pending cases backlog  
- SLA breached requests  
- TAT (Turnaround Time) performance  
- New accounts opened  
- Loan applications processed  
- Rejected transactions count  
- Region-wise service volumes  

### How I Did It

## SQL Query Example

```sql
SELECT process_date,
       region,
       COUNT(*) AS total_cases,
       SUM(CASE WHEN status='Completed' THEN 1 ELSE 0 END) completed_cases,
       SUM(CASE WHEN sla_flag='Breached' THEN 1 ELSE 0 END) breached_cases
FROM operations_data
WHERE process_date = CURRENT_DATE
GROUP BY process_date, region;