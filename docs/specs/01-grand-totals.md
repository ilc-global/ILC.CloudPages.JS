# Spec 01: Grand total with group subtotals

**Status:** accepted 2026-12-16, built on feature/report-converter-gaps. **Asked by:** ilcreports-dev (Jasper converter), request 1.

## Setting

`settings.grand_totals`: an array of column keys. It already exists (commit
`dfbd51b`, 2026-11-12). No new key, and no `true` form.

```json
{ "group_by": "customer", "group_totals": ["qty", "amount"], "grand_totals": ["qty", "amount"] }
```

## Change

1. **Style.** The grand total row gets a heavy top border (CSS class
   `cp-grand-total`, which already exists) and bold text. That way it can't be
   read as the last group's subtotal.
2. **Docs.** `docs/column-formatting.md` gets an example that uses
   `group_by`, `group_totals` and `grand_totals` together.

Behaviour that stays the same: the row sums the rows that match the current
search, across all pages. Each column uses its own format. XLSX and Markdown
exports end with the total row. CSV gets no total row.

## On an older build

A build from before 2026-11-12 ignores the key and shows no total row. There
is no error.

## Check

- Demo page with `group_by` and `grand_totals`: the grand total equals the sum
  of the subtotals, and the border is visible.
- Search narrows the total. Toggling a column keeps "Total" in the first
  visible column.
