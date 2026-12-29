---
description: "Lesson command"
chapter: "courses/aiagent/lesson03-core/module08-data-analysis"
duration: "~20 min"
prerequisites: ["start-0-3"]
level: "beginner"
tags: ["data", "marimo", "excel", "spreadsheet"]
nonInteractiveMode: deferred
---
# 🎓 Lesson 8-1: Import Excel and Spreadsheet Data into Marimo

## 📍 What You'll Do

Welcome to **Lesson 8-1: Import Excel and Spreadsheet Data into Marimo**!

| Item | Details |
|------|------|
| Goal | Load spreadsheet data into a Marimo notebook and check its contents |
| Duration | ~20 min |
| Tools used | pandas, openpyxl, marimo |
| Prerequisites | A working Python virtual environment (no Google Cloud needed) |
| Course page | [Module 8: Data Analysis](https://ai-agent.camp/en/course/module-8) alongside this lesson |

**Session flow:**
1. Set up the environment
2. Create fictional customer data
3. Load it with pandas and inspect it
4. Bring it into a Marimo notebook

By the end of this session, you can work with your spreadsheet data in Marimo.

> **⚠️ Data handling**: This lesson uses fictional data. Keep data that identifies real people out of it.

> **💡 Hint**: If the AI response stops midway, type "please continue" to resume.

---

## 🎯 Readiness Check

Let's first check that everything is ready.

**AskQuestion configuration:**
```json
{
  "title": "🎯 Pre-session check",
  "questions": [{
    "id": "readiness",
    "prompt": "Are you ready?",
    "options": [
      {"id": "ready", "label": "Ready! Let's start"},
      {"id": "check_prereq", "label": "Check prerequisites"},
      {"id": "different_lesson", "label": "Go to a different lesson"}
    ]
  }]
}
```

(ready → Go to Step 1)
(check_prereq → Run `python --version` and explain the result)
(different_lesson → Display module list)

---

## 🚀 Step 1: Set Up the Environment

Use AskQuestion to choose "Proceed / Just review the example / Skip".

**AskQuestion configuration:**
```json
{
  "title": "🚀 Step 1: Set Up the Environment",
  "questions": [{
    "id": "step_action",
    "prompt": "What would you like to do with this step?",
    "options": [
      {"id": "practice", "label": "Proceed"},
      {"id": "review", "label": "Just review the example"},
      {"id": "skip", "label": "Skip"}
    ]
  }]
}
```

**Guidance after selection:**

Activate your virtual environment and run these commands.

```bash
python -m pip install marimo pandas openpyxl
marimo --version
python -c "import pandas, openpyxl; print(pandas.__version__, openpyxl.__version__)"
mkdir -p output/module8
```

**Expected result:** The three libraries are installed and their versions are displayed.

---

## 🚀 Step 2: Create Fictional Customer Data

Use AskQuestion to choose "Proceed / Just review the example / Skip".

**AskQuestion configuration:**
```json
{
  "title": "🚀 Step 2: Create Fictional Customer Data",
  "questions": [{
    "id": "step_action",
    "prompt": "What would you like to do with this step?",
    "options": [
      {"id": "practice", "label": "Proceed"},
      {"id": "review", "label": "Just review the example"},
      {"id": "skip", "label": "Skip"}
    ]
  }]
}
```

**Guidance after selection:**

Create `output/module8/customers.csv` with the following content. It includes one missing value and one duplicate on purpose.

```csv
customer_id,region,signup_date,orders,total_amount
C001,North,2026-01-15,3,12800
C002,South,2026-01-22,1,4500
C003,North,2026-02-03,5,31200
C004,East,2026-02-18,2,
C005,South,2026-03-05,4,22400
C006,East,2026-03-21,1,3900
C007,North,2026-04-02,6,45600
C008,South,2026-04-19,2,9800
C008,South,2026-04-19,2,9800
```

Then convert it to Excel format too.

```bash
python -c "import pandas as pd; pd.read_csv('output/module8/customers.csv').to_excel('output/module8/customers.xlsx', sheet_name='customers', index=False)"
```

> **📝 For spreadsheets**: In Google Sheets, save the file as `.xlsx` or `.csv` from "File > Download" and follow the same steps. If you use your own file, pick fictional or public data.

**Expected result:** `customers.csv` and `customers.xlsx` appear in `output/module8/`.

---

## 🚀 Step 3: Load with pandas and Inspect

Use AskQuestion to choose "Proceed / Just review the example / Skip".

**AskQuestion configuration:**
```json
{
  "title": "🚀 Step 3: Load with pandas and Inspect",
  "questions": [{
    "id": "step_action",
    "prompt": "What would you like to do with this step?",
    "options": [
      {"id": "practice", "label": "Proceed"},
      {"id": "review", "label": "Just review the example"},
      {"id": "skip", "label": "Skip"}
    ]
  }]
}
```

**Guidance after selection:**

Enter this prompt.

```text
Load output/module8/customers.xlsx with pandas.
Show the following in order.
1. The first 5 rows
2. info() (column types and missing values)
3. describe()
4. The number of duplicated customer_id values
```

**Expected result:** 9 rows are loaded. You find 1 missing `total_amount` and 1 duplicated `customer_id`.

---

## 🚀 Step 4: Bring It into a Marimo Notebook

Use AskQuestion to choose "Proceed / Just review the example / Skip".

**AskQuestion configuration:**
```json
{
  "title": "🚀 Step 4: Bring It into a Marimo Notebook",
  "questions": [{
    "id": "step_action",
    "prompt": "What would you like to do with this step?",
    "options": [
      {"id": "practice", "label": "Proceed"},
      {"id": "review", "label": "Just review the example"},
      {"id": "skip", "label": "Skip"}
    ]
  }]
}
```

**Guidance after selection:**

Create `output/module8/import_notebook.py` with the following content.

```python
import marimo

app = marimo.App()


@app.cell
def _():
    import marimo as mo
    import pandas as pd
    return mo, pd


@app.cell
def _(mo, pd):
    raw = pd.read_excel(mo.notebook_dir() / "customers.xlsx", sheet_name="customers")
    raw
    return (raw,)


@app.cell
def _(mo, raw):
    mo.md(f"Rows: {len(raw)} / Duplicate IDs: {raw['customer_id'].duplicated().sum()} / Missing amounts: {raw['total_amount'].isna().sum()}")
    return


@app.cell
def _(raw):
    cleaned = raw.drop_duplicates(subset="customer_id")
    cleaned
    return (cleaned,)


@app.cell
def _(cleaned):
    by_region = cleaned.groupby("region", as_index=False)["total_amount"].sum()
    by_region
    return


if __name__ == "__main__":
    app.run()
```

Then open it in your browser.

```bash
marimo edit output/module8/import_notebook.py
```

```text
Output: output/module8/import_notebook.py
```

**Expected result:** You see the loaded table, the table without duplicates, and totals by region.

---

## ⚠️ Common Issues and Solutions

### Issue 1: ModuleNotFoundError appears
**Cause:** The command runs outside the virtual environment
**Solution prompt:**
```text
Activate the virtual environment, then run python -m pip install marimo pandas openpyxl.
```

### Issue 2: File not found
**Cause:** The notebook and the data are in different folders
**Solution prompt:**
```text
List the contents of output/module8/ and check that import_notebook.py and customers.xlsx are in the same folder.
```

### Issue 3: A variable redefinition error appears
**Cause:** Marimo defines each variable in exactly one cell
**Solution prompt:**
```text
Check the variable name in the error and rename it in one of the cells.
```

---

## ✅ Checkpoint
- [ ] Installed the libraries
- [ ] Created both the CSV and Excel files
- [ ] Found the missing value and the duplicate
- [ ] Opened the Marimo notebook and displayed the tables

---

## ➡️ Next Steps

In Lesson 8-2 you connect to BigQuery. Lesson 8-2 uses a Google Cloud project.

**AskQuestion configuration:**
```json
{
  "title": "Choose next step",
  "questions": [{
    "id": "next_step",
    "prompt": "Choose what to do next",
    "options": [
      {"id": "next_auto", "label": "Start next section (/next_lesson)"},
      {"id": "next_window", "label": "Start in new window (/start-8-2)"},
      {"id": "finish", "label": "Finish here"}
    ]
  }]
}
```

**Guidance after selection:**
- next_auto → /next_lesson
- next_window → Open new window with /start-8-2
- finish → End
