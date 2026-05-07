# Dashboard Storytelling

Dashboard storytelling means:

> Don’t just show charts.  
> Explain what changed, why it changed, and what action should be taken.

Most beginners build dashboards like:
- KPI cards
- random charts
- slicers

Good analysts build a flow like a story.

---

# Simple Dashboard Storytelling Structure

Use this order:

```text
1. What happened?
2. Where did it happen?
3. Why did it happen?
4. What is impacted?
5. What should business do?
```

---

# Example (Retail Sales Dashboard)

## Step 1 — Start with KPI Summary

Top section.

Show:
- Revenue
- Orders
- Profit
- Customer count
- Growth %

### Example

| KPI | Value | Change |
|---|---|---|
| Revenue | $2.3M | ↓ 8.6% |
| Orders | 18,865 | ↓ 5.2% |
| New Customers | 2,156 | ↑ 12.7% |

This answers:

> “What happened?”

---

# Step 2 — Add Trend Chart

### Example:
- daily sales trend
- month-over-month trend

### Purpose:
> Show WHEN decline/growth started.

### Example insight:
> Sales dropped sharply after April 20.

---

# Step 3 — Break Down the Problem

Now answer:

> “Where is issue coming from?”

Add:
- region analysis
- category analysis
- channel analysis

### Example:
- West region ↓ 18%
- Technology category ↓ 15%

Now business knows source.

---

# Step 4 — Add Root Cause Analysis

This is where storytelling becomes strong.

### Example visuals:
- repeat purchase trend
- churn trend
- discount analysis
- inventory issue
- return rate

Now connect metrics:

```text
Sales ↓
because repeat purchases ↓
mainly in West region
especially for Technology products
```

This is narrative building.

---

# Step 5 — Add Insight Text Boxes

Very important.

Most recruiters love this.

### Example:

```text
"Technology sales declined 15.7%, mainly due to lower accessory demand."
```

or

```text
"Customer retention weakened in the West region after pricing changes."
```

This converts dashboard → business story.

---

# Step 6 — Add Recommendations

At bottom/right side.

### Example:

```text
Recommended Actions:
• Run retention campaign in West region
• Offer bundle discounts on accessories
• Investigate pricing impact
```

Now dashboard becomes decision-making tool.

---

# How To Do This In Power BI

---

# 1. Use KPI Cards at Top

### Visuals:
- Card
- KPI visual

Add:
- conditional colors
- arrows
- variance %

---

# 2. Use Smart Layout

### Best layout:

```text
Top → KPIs
Middle → Trends + Breakdown
Bottom → RCA + Recommendations
Right panel → Story insights
```

---

# 3. Add Dynamic Insight Text

Using DAX measures.

### Example:

```DAX
Sales Insight =
IF(
    [Sales Growth] < 0,
    "Sales declined compared to last month",
    "Sales improved compared to last month"
)
```

Show this in:
- Card
- Multi-row card
- Text box

---

# 4. Use Conditional Formatting

### Example:
- red for decline
- green for growth

Helps users immediately understand story.

---

# 5. Highlight Important Problems

Use:
- reference lines
- annotations
- shaded regions
- arrows/icons

Guide user attention intentionally.

---

# 6. Keep Dashboard Focused

### Bad dashboard:
- 20 charts
- no flow
- no message

### Good storytelling dashboard:
- fewer visuals
- clear narrative
- guided insight

---

# Example Story Flow (Banking)

```text
NPA increased 12%
↓
Mostly from corporate loans
↓
South region contributed highest defaults
↓
Delayed repayments increased after policy change
↓
Recommendation:
Review high-risk corporate accounts
```

---

# Example Story Flow (Retail)

```text
Revenue dropped 8%
↓
Technology category underperformed
↓
West region sales declined heavily
↓
Repeat customers reduced
↓
Recommendation:
Launch retention campaign
```

---

# What Makes Recruiters Impressed

Not:

> “I created Power BI dashboard”

But:

> “Built interactive dashboard to identify revenue decline drivers and customer retention issues across regions.”

That sounds much more business-focused and senior.