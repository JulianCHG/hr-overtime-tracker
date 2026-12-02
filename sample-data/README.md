# Sample data

`clocking-export.csv` is **invented sample data** for a fictional company, Harbour Plant Pte Ltd. It is not taken from any real person or company.

- 18 people: Employee A to Employee R, IDs E001 to E018
- Departments: Production, Quality, Warehouse, HR, IT
- One sample week: Monday 2 March 2026 to Friday 6 March 2026 (90 rows)

## Columns

| Column | Example | Notes |
|---|---|---|
| Employee ID | E001 | |
| Employee Name | Employee A | |
| Department | Production | |
| Date | 2026-03-02 | One row per person per day |
| Clock In | 08:00 | 24-hour time |
| Clock Out | 19:08 | 24-hour time; a time after midnight counts as the next morning |

## How to paste the export

1. Open the CSV (or your clocking-system export) and copy all rows **below** the header row.
2. Open `workbook/hr-overtime-tracker.xlsx` and go to the **Paste** sheet.
3. Clear the old rows from A2 down to column F.
4. Click cell **A2** and paste. Keep the same column order as the header.
5. Go to **Daily Summary**, type the date you want to check in the yellow cell (B3) and review the red rows.

The workbook handles up to 500 rows. If your export has columns in a different order, rearrange them first so they match the table above.
