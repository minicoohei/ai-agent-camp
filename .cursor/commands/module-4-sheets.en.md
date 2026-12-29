---
description: When the user says /module-4-sheets (assists Module 4 Lesson 4-5 Google Sheets with gog sheets)
nonInteractiveMode: compliant
---
## Start Here (Shortest Path)

Run **`/module-4-sheets`** in chat to load all the instructions for this lesson at once.

# Module 4: Sheets (Lesson 4-5)

The user is working on the course material "Module 4: Data Integration". Use `gog sheets` to read and preview a range, and export CSV.

## Steps

1. Confirm the spreadsheet ID and range. Ask the user for anything missing.
2. Read the range and preview the first rows. Split large data into smaller ranges.

```bash
gog sheets get <spreadsheetId> "Sheet1!A1:D10" --account <email>
```

3. To save as CSV, show the destination and get approval before running it.

```bash
gog drive download <spreadsheetId> --account <email> --format csv --out ./downloads/sheet.csv
```

4. To write data, check the command with `gog sheets --help`, show the range and values to change, and get approval before running it.

## Safety Rules

- Before sending email, creating events, or changing files, show the content and get approval.
- Do not list all calendars or all email. Narrow the request to one account and a time range.

## References

- Course: `slideId=lesson-4-5` (e.g., `/en/course/module-4?slideId=lesson-4-5`)
