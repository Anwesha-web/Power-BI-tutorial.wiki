# SQL, Power BI/DAX, and Excel Interview Questions & Answers

# 1. SQL (Core + Advanced) – Answers

---

## 1. What is the difference between WHERE and HAVING?

| WHERE | HAVING |
|---|---|
| Filters rows before aggregation | Filters groups after aggregation |
| Used with normal rows | Used with GROUP BY |
| Cannot use aggregate functions directly | Can use aggregate functions |

### Example
```sql
-- WHERE
SELECT * 
FROM employees
WHERE salary > 50000;

-- HAVING
SELECT department, AVG(salary)
FROM employees
GROUP BY department
HAVING AVG(salary) > 50000;