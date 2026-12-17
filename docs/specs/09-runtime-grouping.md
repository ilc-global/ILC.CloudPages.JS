# Spec 09: Choosing the grouping, and ordering the groups

**Status:** accepted 2026-12-16, built on feature/report-converter-gaps. **Asked by:** Israel, 2026-12-16 (feature parity with grouped Jasper reports).

## Keys

```json
{ "group_by": ["customer", "so_num"],
  "group_options": ["customer", "so_num", "part", "order_date"],
  "group_order": { "by": "amount", "dir": "desc" } }
```

- `settings.group_options`: the columns a user may group by. With this key
  set, the Groups menu shows "Group by" and "Then by" dropdowns. Each lists
  these columns plus "None". Picking the same column twice gives one level.
  Without the key there are no dropdowns.
- `group_by` stays the grouping the page opens with.
- `settings.group_order`: how the groups are ordered. `by` is `"name"` (the
  default) or a `group_totals` column, and `dir` is `asc` or `desc` (default
  `asc`). Ordering by a total puts, for example, the largest customer first,
  and the inner groups by their own totals. Ties fall back to name order.
- The Groups menu has an "Order groups by" choice: name A to Z, name Z to A,
  and each `group_totals` column high to low or low to high.
- `group_totals` and `grand_totals` stay the same whichever grouping is
  picked. Rows inside a group still follow `order_by`, or the header the user
  clicked.
- The choices last until the page closes. A new run keeps them.

## Exports

Exports write every row in the order shown on screen. They don't include the
hidden sort values used to order groups by a total.

## On an older build

Both keys are ignored. The table groups by `group_by`, with groups in name
order A to Z. There's no error.

## Check

- Switch between None, one level and two levels, and across grouping
  columns.
- Order by a total and by name in both directions. Check the order with
  folding on.
- An export after ordering by a total has no extra columns.
