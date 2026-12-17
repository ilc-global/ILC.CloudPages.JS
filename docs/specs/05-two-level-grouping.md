# Spec 05: Two grouping levels

**Status:** accepted 2026-12-16, built on feature/report-converter-gaps. **Asked by:** the Jasper report converter, request 5.

## Key

`settings.group_by` accepts a string (one level, as today) or an array of
exactly two column keys, outer first.

```json
{ "group_by": ["customer", "so_num"], "group_totals": ["qty", "amount"], "grand_totals": ["qty", "amount"] }
```

An array of one key behaves like the string. An array of more than two keys
uses the first two, with a console warning.

## Behaviour

- Rows are sorted by the outer key, then the inner key, then by `order_by`
  (spec 04). Clicking a header sorts only inside the inner groups.
- Headers: the outer group name with its row count, then the inner name with
  its row count, indented one step.
- Subtotals at both levels, using the same `group_totals` columns: an inner
  subtotal after each inner group, then an outer subtotal after each outer
  group. Each subtotal row is labelled "<group> total", for example
  "Acme Supply total", at one level and at two. The outer row is bold and the inner row is not, so the two can be
  told apart. Each column uses its own format and `decimals` (spec 03).
- The grand total (spec 01) still goes last.
- Toggling a column keeps the subtotal rows lined up, as one level does today.
- Exports stay as they are today: flat rows plus the grand total, with no
  group subtotals.
- The vendored RowGroup extension has to support an array `dataSrc` (RowGroup
  1.1 or later). Each page's vendored copy has to be checked, and the page
  template must ship a version that does.

## On an older build

**Not safe.** An older build sorts by the first column and repeats group
headers with partial subtotals. ilcreports-dev emits an array only after this
build is on the stable channel. Until then it uses one level (the outer key).

## Check

- A demo page grouped two levels deep: subtotals add up to the outer totals,
  and the outer totals add up to the grand total.
- A string `group_by` looks the same as it does today.
- A column toggle, and a search that empties some groups.
- The RowGroup version in the page template.
