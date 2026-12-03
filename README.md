# HR Overtime Tracker (sample)

A simple Excel tool that turns a clocking-system export into a daily overtime check.

> **Data notice:** All names, IDs, hours and company details in this repo are fictional sample data created for this demo. No real employee, candidate or company data is included. The tool was rebuilt from scratch to show the method, in line with data-protection practice (e.g. PDPA).

> **All data in this repository is invented sample data.** The company (Harbour Plant Pte Ltd), the people (Employee A, Employee B, ...), the IDs (E001, E002, ...) and the OT limits are fictional.

## Problem

The team checked overtime only occasionally, so overtime that ran too high was spotted late. A vendor system was being considered to fix this.

## Approach

A simple Excel file instead of a new system:

1. Export the clocking records from the clocking system.
2. Paste them into the **Paste** sheet.
3. The file works out hours worked and overtime for every person and every day, using the limits on the **Settings** sheet.
4. The **Daily Summary** sheet shows who had overtime on the chosen day, the total OT hours, and anyone over the daily or weekly flag (those rows turn red).

The workbook has four sheets:

| Sheet | What it does |
|---|---|
| Paste | Where the clocking export goes (Employee ID, Employee Name, Department, Date, Clock In, Clock Out). |
| Settings | Standard daily hours, unpaid break, daily OT flag and weekly OT flag (sample values). |
| Daily Summary | Day check box plus one row per clocking record with hours worked, OT hours, week-to-date OT and flags. |
| How to use | Export, paste, review the summary. |

Everything is ordinary Excel formulas - no macros, no add-ins.

Files:

- `workbook/hr-overtime-tracker.xlsx` - the tool, filled with sample data
- `sample-data/clocking-export.csv` - a sample clocking export to practise the paste step
- `screenshots/` - pictures of each sheet

## How AI was used

Julian designed and built the original Excel model. He uses Grok Bot and Claude Code in his daily HR work to improve tools like this one. This public sample was rebuilt with Claude Code from synthetic data only.

## Result

The team used to check overtime only occasionally and was looking at a vendor system. Julian built an Excel tool that takes an export from the clocking system (paste into the file) and now supports daily monitoring, without buying a new system.

## Screenshots

Daily Summary (day check and flags):

![Daily Summary](screenshots/3-daily-summary.png)

Paste sheet (sample clocking export):

![Paste sheet](screenshots/1-paste-sheet.png)

Settings (fictional thresholds):

![Settings](screenshots/2-settings.png)

How to use:

![How to use](screenshots/4-how-to-use.png)

## License

MIT - see [LICENSE](LICENSE).
