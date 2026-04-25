# Royal Bank of Canada (RBC) Client Project Experience  
## 8 Years Experience – Operations Analyst / Business Analyst / Data Analyst / AML-KYC Reporting Version

---

# Project Overview

I worked for the **Royal Bank of Canada (RBC)** client in the **Banking Operations, AML/KYC Compliance, Business Intelligence, and Data Reporting** domain.

The project focused on supporting critical banking operations through **data-driven reporting, process improvement, regulatory tracking, risk monitoring, service-level management, and executive dashboards**.

As RBC is a global financial institution, multiple departments relied on accurate reporting such as:

- Retail Banking Operations  
- Customer Onboarding  
- AML Monitoring  
- KYC Remediation  
- Payments Operations  
- Loan / Mortgage Processing  
- Contact Center Operations  
- Risk & Compliance Teams  
- Senior Leadership / Executives  

My responsibility was to manage end-to-end reporting processes, automate recurring reports, perform business analysis, identify operational gaps, improve controls, and provide insights for decision-making.

I used **Excel, SQL, Power BI, Power Query, VBA (where needed), and Python for automation**.

---

# My Core Responsibilities (8 Years Level)

- Owned end-to-end MIS and KPI reporting  
- Managed stakeholder reporting requirements  
- Created executive dashboards  
- Performed root cause analysis for SLA misses  
- Automated manual reports  
- Supported AML / KYC compliance reporting  
- Tracked operational productivity metrics  
- Improved reporting accuracy and turnaround time  
- Worked with global teams across Canada / offshore teams  
- Mentored junior analysts  
- Supported audits and governance checks  

---

# Daily Responsibilities

## 1. Daily Operations Dashboard

Every morning, I published daily reports for managers and business heads covering:

- Cases received  
- Cases processed  
- Pending backlog  
- SLA breaches  
- Average TAT  
- Productivity by analyst  
- Escalations  
- Rework volume  
- Region-wise performance  
- Exception queue status  

### SQL Example

```sql
SELECT process_date,
       team_name,
       COUNT(*) AS received_cases,
       SUM(CASE WHEN status='Completed' THEN 1 ELSE 0 END) processed_cases,
       SUM(CASE WHEN sla_status='Breached' THEN 1 ELSE 0 END) breached_cases,
       AVG(tat_hours) AS avg_tat
FROM ops_cases
WHERE process_date = CURRENT_DATE
GROUP BY process_date, team_name;