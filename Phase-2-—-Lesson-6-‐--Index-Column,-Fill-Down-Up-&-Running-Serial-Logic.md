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

# 🔹 Part 4: Why Index Column is Useful

Used for:

✅ Unique row IDs  
✅ Preserve original order  
✅ Sorting after transformations  
✅ Merge back later  
✅ Duplicate handling

---

# 🏢 Real Company Examples

## Bank Statement Rows

Need serial numbers before cleanup.

## Sales Files

Region appears once, blank below rows.

Use Fill Down.

## HR Files

Manager name at bottom only.

Use Fill Up.

---

# 🔹 Part 5: Running Serial Logic

After sorting/filtering, create new row numbers.

## Steps

1. Remove old index if needed  
2. Add Column → Index Column → From 1

---

# 💼 Interview Questions

## Q: Why use Fill Down?

### Answer:

To populate missing repeated category values from previous rows.

---

## Q: Why add Index Column?

### Answer:

To create row identifiers and maintain row order during transformations.

---

## Q: Fill Down vs Fill Up?

### Answer:

Fill Down copies previous value downward. Fill Up copies next value upward.

---

# ❌ Common Beginner Mistakes

## Filling wrong column ❌

Select only target column.

---

## Adding index too early ❌

Sometimes add after filtering/removing rows.

---

## Confusing blanks with real null cleanup ❌

Check whether blanks should be filled or removed.

---

# 🧪 Practice Tasks

1. Import filldown_data.xlsx  
2. Add Index from 1  
3. Fill Down Region  
4. Duplicate Region column and test Fill Up  
5. Sort by Index

---

# 📌 Golden Rule

```text
Messy grouped Excel files become clean tables with Fill Down + Index.
```

---

# 🚀 Next Lesson

# Phase 2 Lesson 7 — Conditional Columns, Custom Columns & Smart Logic

You’ll learn:

✅ IF conditions  
✅ Sales bands  
✅ Text logic  
✅ Date logic  
✅ Real business rules

Say:

```text
Next Lesson
```