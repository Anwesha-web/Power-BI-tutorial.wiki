# Wyndham Hotels & Travelport Client Project Experience  
## 8 Years Experience – Operations Analyst / Business Analyst / Data Analyst  
## Travel & Hospitality Domain Reporting Version

---

# Project Overview

Before working on the RBC banking project, I worked in the **Travel & Hospitality domain** supporting **Wyndham Hotels** and **Travelport Flights** clients.

The project focused on improving operational reporting, booking analytics, revenue visibility, customer experience metrics, SLA monitoring, partner performance, and management dashboards.

This environment involved high-volume transactional data coming from:

- Hotel booking systems  
- Flight reservation systems  
- GDS platforms (Travelport)  
- Customer support tools  
- CRM systems  
- Excel trackers  
- CSV files  
- SQL databases  
- Vendor / partner reports  
- Finance settlement files  

My role was to manage reporting processes, automate MIS reports, perform business analysis, identify booking trends, improve service KPIs, and support management decision-making.

I used **Excel, SQL, Power BI, Power Query, VBA (where needed), and Python automation**.

---

# My Core Responsibilities (8 Years Level)

- Owned end-to-end MIS and KPI reporting  
- Managed hotel / flight operations dashboards  
- Performed booking and cancellation analysis  
- Automated recurring reports  
- Supported revenue and occupancy reporting  
- Tracked SLA and customer service metrics  
- Created executive dashboards  
- Worked with global stakeholders / offshore teams  
- Improved reporting accuracy and turnaround time  
- Mentored junior analysts  
- Supported audits and reconciliations  

---

# Daily Responsibilities

## 1. Daily Booking Operations Dashboard

Every morning, I published daily reports for managers covering:

- Total hotel bookings  
- Flight tickets issued  
- Cancellations  
- Modifications / reschedules  
- No-show counts  
- Revenue generated  
- Pending refund cases  
- SLA breaches  
- Customer escalations  
- Region-wise booking volumes  

### SQL Example

```sql
SELECT booking_date,
       business_unit,
       COUNT(*) AS total_bookings,
       SUM(CASE WHEN status = 'Cancelled' THEN 1 ELSE 0 END) AS cancelled_bookings,
       SUM(CASE WHEN status = 'Completed' THEN amount ELSE 0 END) AS revenue,
       SUM(CASE WHEN sla_flag = 'Breached' THEN 1 ELSE 0 END) AS breached_cases
FROM bookings
WHERE booking_date = CURRENT_DATE
GROUP BY booking_date, business_unit;
```

### Excel Final Report Preparation

Used formulas such as:

```excel
=SUMIFS()
=COUNTIFS()
=XLOOKUP()
=IFERROR()
=TEXT()
=TODAY()
=NETWORKDAYS()
```

### Example

```excel
=COUNTIFS(Status,"Cancelled",Region,"US")
=SUMIFS(Revenue,Brand,"Wyndham")
=XLOOKUP(A2,Booking_ID,Customer_Name)
```

---

## 2. Data Quality & Control Checks

Before sending reports, I validated:

- Duplicate booking IDs  
- Missing customer records  
- Wrong hotel codes  
- Negative revenue values  
- Invalid travel dates  
- Refund mismatches  
- Missing airline confirmations  

### Excel Example

```excel
=COUNTIF(A:A,A2)>1
=ISBLANK(B2)
```

---

## 3. Stakeholder Calls & Ad-hoc Analysis

Managers often asked:

- Why cancellations increased today?  
- Which region has lowest occupancy?  
- Which airline has highest delays?  
- Why refund backlog increased?  
- Which hotel brand underperformed?  

Used SQL extracts + Pivot analysis for quick response.

---

# Weekly Responsibilities

## 1. Weekly Business Review Dashboard

Prepared leadership packs showing:

- Week-on-week bookings trend  
- Cancellation trend  
- Occupancy %  
- Revenue trend  
- Customer complaints trend  
- Refund TAT  
- SLA performance  
- Top performing hotels / routes  
- Underperforming regions  

### Power BI Dashboard

Created dashboards using:

- KPI cards  
- Trend charts  
- Slicers  
- Matrix reports  
- Drill-through pages  
- Region / brand comparisons  

### DAX Example

```DAX
Total Bookings = COUNTROWS(Bookings)
Cancellation % = DIVIDE([Cancelled Bookings],[Total Bookings])
Revenue = SUM(Bookings[Amount])
Avg Refund TAT = AVERAGE(Refunds[TAT_Days])
```

---

## 2. Root Cause Analysis

When metrics dropped, I investigated.

### Example Findings:

- Seasonal travel decline  
- Weather disruptions  
- Airline schedule changes  
- System downtime  
- Overbooking issues  
- Delayed refund processing  
- Low room inventory  

Then shared action plans with managers.

---

# Monthly Responsibilities

## 1. Executive MIS Pack

Prepared monthly reports for senior leadership including:

- Total bookings  
- Occupancy %  
- ADR (Average Daily Rate)  
- RevPAR (Revenue Per Available Room)  
- Cancellation %  
- Refund backlog  
- Customer satisfaction trend  
- Region-wise revenue  
- Forecast next month demand  

---

## 2. Capacity Planning

Used historical trends to estimate:

- Expected booking volumes  
- Support staffing requirement  
- Seasonal demand spikes  
- Refund queue load  
- Peak travel season capacity  

Used Excel Forecast Sheet + trend analysis.

---

## 3. Reconciliation / Audit Support

Supported finance and audit teams with:

- Booking vs settlement reports  
- Refund payout reports  
- Revenue variance reports  
- Partner commission checks  
- Historical data evidence  

---

# Wyndham Hotels Specific Responsibilities

Worked on hotel analytics such as:

- Occupancy %  
- Room nights sold  
- Cancellation %  
- No-show %  
- Revenue by property  
- Brand-wise performance  
- Customer complaint trends  
- Loyalty bookings  

### SQL Example

```sql
SELECT hotel_brand,
       COUNT(*) AS bookings,
       SUM(room_revenue) AS revenue
FROM hotel_bookings
GROUP BY hotel_brand;
```

---

# Travelport Flights Specific Responsibilities

Worked on airline / GDS reporting such as:

- Tickets issued  
- Route-wise bookings  
- Cancellation / reschedule volume  
- Refund aging  
- Airline performance  
- Fare trends  
- Agent productivity  
- Support SLA  

### SQL Example

```sql
SELECT airline_code,
       COUNT(*) AS tickets_issued,
       SUM(fare_amount) AS total_sales
FROM flight_bookings
GROUP BY airline_code;
```

---

# Tools Used

## Excel

Used for:

- Final MIS packs  
- Reconciliation  
- Revenue analysis  
- Occupancy reports  
- What-if scenarios  
- Ad-hoc reporting  

## SQL

Used for:

- Large data extraction  
- Booking trend analysis  
- Revenue calculations  
- Joins across booking systems  
- Historical performance reporting  

## Power BI

Used for:

- Executive dashboards  
- Hotel / airline scorecards  
- Self-service analytics  
- Drill-through reports  

## Python

Used for repetitive reporting tasks:

```python
import pandas as pd

df = pd.read_csv("bookings.csv")
df.drop_duplicates(inplace=True)
df.fillna(0, inplace=True)
```

---

# Automation Improvements Delivered

Previously many reports were manual and took hours.

I improved them using:

- Power Query auto-refresh  
- SQL scheduled extracts  
- Power BI dashboards  
- Dynamic templates  
- Standard KPI logic  
- Macro/VBA where needed  

### Business Impact

- Reporting time reduced from 4 hours to 40 minutes  
- Manual errors reduced significantly  
- Faster business decisions  
- Better revenue visibility  
- Improved stakeholder confidence  

---

# Leadership Responsibilities

As an experienced analyst, I also:

- Reviewed junior analysts’ reports  
- Standardized templates  
- Coordinated with IT for source issues  
- Gathered new reporting requirements  
- Presented findings in review meetings  
- Suggested process improvements  

---

# Real Scenario Example

Refund backlog increased by **28%** after mass flight cancellations.

I analyzed queue trends and found:

- Sudden spike in cancellation requests  
- Limited processing capacity  
- Manual approval dependency  

I proposed:

- Priority queue segregation  
- Cross-trained temporary support  
- Daily dashboard monitoring  

### Result

- Backlog reduced by **18%** in next cycle  
- SLA improved from **79% to 92%**

---

# Strong Interview Closing Line

My role was not limited to reporting. I acted as a bridge between operations, management, and data by converting hotel and flight transactional data into business insights, automation opportunities, revenue visibility, and measurable performance improvements for Wyndham Hotels and Travelport.