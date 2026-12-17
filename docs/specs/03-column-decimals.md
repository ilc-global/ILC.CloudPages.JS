# Spec 03: Per-column decimals

**Status:** accepted 2026-12-16, built on feature/report-converter-gaps. **Asked by:** the Jasper report converter, request 3.

## Key

`decimals` on a column: a whole number from 0 to 6.

```json
{ "qty":    { "format": "number", "decimals": 0 },
  "price":  { "format": "currency", "decimals": 4 },
  "margin": { "format": "percent", "decimals": 1 } }
```

## Behaviour

- It applies to `number`, `currency` and `percent`, and is ignored on any
  other format or on a column with no format.
- It overrides the page-wide decimal count: `qty_unit_format` for `number` and
  `amount_unit_format` for `currency`. Without it, nothing changes: the
  page-wide count, or 2 decimals for percent.
- Thousands separators stay on. `"decimals": 0` gives `1,250`.
- Group subtotals and the grand total use the column's `decimals`.
- XLSX exports use it in the cell format: `#,##0`, `$#,##0.0000`, `0.0%` and
  so on. Only the display changes; the value in the cell is not rounded.
- A value outside 0 to 6, or not a whole number, is ignored with a console
  warning.

## On an older build

The key is ignored, so the column shows the page-wide decimals (2 by
default). It stays readable: no error, and still a number.

## Check

- Each format at 0, 2 and 6 decimals, in the table, the subtotals, the grand
  total and the XLSX file.
- A column without `decimals` looks the same as it does today.
