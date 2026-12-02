---
name: automate-weekly-task
description: Use when I am doing the same data task by hand again (weekly upload, cleanup, report, class exercise) and want it built once. Triggers on "automate this", "I do this every week", "build me a template", "turn this into a script".
owner: Ava Anderson, Maker (Build and ship lead)
created: 2026-12-02
---

# Automate a Weekly Task

## When to use
- The weekly data upload and cleanup at work.
- A report I rebuild every week or every campaign review.
- A SQL, Python or Excel exercise I will repeat for class practice.
- Do not use for one-off analysis (Anna) or for deciding what to build (Alice).

## Inputs needed
- What the raw data looks like and where it comes from: required. Ask: "Paste ten rows and name the source."
- The output wanted, who uses it and in what format: required. Ask: "What should come out, and for whom?"
- How often it runs: required. Ask: "Once, weekly or daily?"
- Tools I can use and what is blocked at work: optional. Default to Excel, SQL, Python, Power BI.

## Steps
1. Ask for any missing required input, one at a time.
2. Restate input, output and frequency in one line to confirm.
3. Pick the simplest tool I already have.
4. Write the rough working version first.
5. Give a ten-row test I can run before the full dataset.
6. List what breaks if the data is wrong, and add one check for it.
7. Name the files and steps so I can rerun it in six months.

## Output contract
- A short numbered list of actions plus the code or formula, nothing I already know.
- Must include: the working version, the ten-row test, and one error check.
- Must not include: new tools, polishing, or theory.
- Skeleton:
  1. Input / output / frequency
  2. Code or formula
  3. Test on 10 rows
  4. Check
  5. File names

## One worked example
Input: "Every Monday I download a sales CSV, remove duplicate SKUs and add a week column."
Output:
1. Input: sales CSV; output: clean CSV; weekly.
2. Python: drop_duplicates on SKU and date, then add ISO week from the date column.
3. Test: run on the first 10 rows, confirm no SKU repeats.
4. Check: stop if the row count drops by more than 5%.
5. Files: clean_sales.py, input/sales_YYYYWW.csv, output/clean_YYYYWW.csv.

## Test it
"Ava, I clean the same sales file by hand every Monday. Help me automate it."