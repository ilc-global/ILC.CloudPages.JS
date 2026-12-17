# Spec 04: Sort by value, and a default sort

**Status:** accepted 2026-12-16, built on feature/report-converter-gaps. **Asked by:** the Jasper report converter, request 4.

## 4a. Sort on the raw value (fix)

Columns with the `number`, `currency`, `percent`, `date` or `datetime` format
sort on the underlying value, not the displayed text: `$900.00` comes before
`$1,030.00`, and dates sort by date. Search still matches the displayed text.
Blank values sort first in ascending order. There is no new key.

## 4b. `settings.order_by`

```json
{ "order_by": [ { "column": "ship_date", "dir": "desc" }, { "column": "customer" } ] }
```

- An array of `{ column, dir }`. `dir` is `asc` or `desc`, and `asc` when left
  out. A hidden column can be a sort column.
- This is the order when the table first draws. Clicking a header replaces it,
  as it does today.
- With `group_by`, the group column sorts first and `order_by` sorts the rows
  inside each group.
- A column not in the result is skipped, with a console warning.

## 4c. Exports follow the table's sort

XLSX, CSV and Markdown exports write the rows in the table's current order:
`order_by`, or the header the user last clicked. They still hold every row,
not only the searched ones. With no sort set, the SQL order is kept.

## On an older build

`order_by` is ignored and the table shows the SQL order. The converter should
also keep the `ORDER BY` in the SQL. Older builds keep sorting formatted
columns by text.

## Check

- Currency, number, percent and date columns sort correctly in both
  directions, with blanks present.
- `order_by` with and without `group_by`. After clicking a header, the export
  follows the new order.
