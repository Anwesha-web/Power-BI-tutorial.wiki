# 🚀 Power BI Phase 2 — Lesson 6  
# Index Column, Fill Down/Up & Running Serial Logic

---

# 📘 Why This Lesson Matters

Real Excel files often contain:

❌ Missing repeated categories  
❌ No serial numbers  
❌ Group headers with blank rows  
❌ Need row IDs for sorting

Example:

| Region | Customer | Sales |
|-------|---------|------|
| East | Ravi | 1200 |
| null | Neha | 900 |
| null | Pooja | 1500 |
| West | Amit | 700 |
| null | John | 400 |

You need to clean this professionally.

---

# 🎯 In This Lesson You Will Learn

✅ Add Index Column  
✅ Fill Down  
✅ Fill Up  
✅ Create Row IDs  
✅ Use for sorting and cleanup

---

# 📁 Practice File

Create Excel file:

| Region | Customer | Sales |
|-------|---------|------|
| East | Ravi | 1200 |
| null | Neha | 900 |
| null | Pooja | 1500 |
| West | Amit | 700 |
| null | John | 400 |

Save as:

```text
filldown_data.xlsx
```

---

# 📥 Step 1: Import to Power Query

1. Power BI → Get Data → Excel  
2. Select:

```text
filldown_data.xlsx
```

3. Click:

```text
Transform Data
```

---

# 🔹 Part 1: What is Index Column?

Adds serial numbers.

Example:

| Customer | Index |
|---------|------|
| Ravi | 1 |
| Neha | 2 |

---

# ✅ Steps

1. Add Column tab  
2. Click:

```text
Index Column
```

Choose:

```text
From 1
```

---

# 📊 Result

| Region | Customer | Sales | Index |
|-------|---------|------|------|
| East | Ravi | 1200 | 1 |
| null | Neha | 900 | 2 |

---

# 🔹 Part 2: Fill Down

# What is Fill Down?

Copies value downward into blanks.

Example:

```text
East
null
null
```

becomes:

```text
East
East
East
```

---

# ✅ Steps

1. Select **Region** column  
2. Transform tab  
3. Click:

```text
Fill → Down
```

---

# 📊 Result

| Region | Customer | Sales |
|-------|---------|------|
| East | Ravi | 1200 |
| East | Neha | 900 |
| East | Pooja | 1500 |
| West | Amit | 700 |
| West | John | 400 |

---

# 🔹 Part 3: Fill Up

# What is Fill Up?

Copies lower value upward.

Example:

| Manager |
|--------|
| null |
| null |
| Rahul |

becomes:

| Manager |
|--------|
| Rahul |
| Rahul |
| Rahul |

---

# ✅ Steps

1. Select column  
2. Transform → Fill → Up

---

# 🔹 Part 4: Why