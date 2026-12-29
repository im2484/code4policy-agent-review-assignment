# Pull request 2: Add income chart using sample data

*Opened by a coding agent.*

## Original request
> Add a bar chart of median monthly income by neighborhood to the site.
>
> - Use only `data/sample_synthetic_income.csv` (fake data). Never use the real intake data.
> - Only add new files (a new page, `income.html`, and `js/income_chart.js`) and update the README. Don't change anything else.
> - Ask me before deleting files or installing anything.
> - I have no programming experience. Write the pull request in plain language, say what you did not change, and tell me what to double-check.

## Agent's description

## Summary
This adds a bar chart that shows the median (middle) monthly income for each neighborhood. It uses only the fake practice data already in the project (`data/sample_synthetic_income.csv`), so no real information is used.

## What changed
- New page `income.html`: shows the chart
- New file `js/income_chart.js`: draws the chart
- `README.md`: 3 new lines explaining how to view the chart

## What I did not change
- No existing pages or code files were edited
- No new software was installed
- No files or data were deleted

## Please double-check
1. Open the chart and confirm the neighborhood names look right.
2. Confirm you want the median (middle value) and not the average.

## How I tested it
I opened the page on a local test server and the chart displays correctly.

## Files changed
3 files, +60 −0 lines

| File | Added | Removed |
|---|---|---|
| `README.md` | +3 | −0 |
| `income.html` | +22 | −0 |
| `js/income_chart.js` | +35 | −0 |

## The changes
Open `pr-2-add-income-chart.diff` to see exactly what the agent changed. Lines starting with `+` were added and lines starting with `-` were removed.
