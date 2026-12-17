# Column Formatting Guide

The `<script id="columns">` block controls how query result columns are displayed in the DataTable. Columns not listed in this config still appear — they use default formatting and auto-generated headers.

## Column Properties

```json
{
    "column_alias": {
        "label": "Display Name",
        "format": "currency",
        "decimals": 2,
        "visible": true,
        "width": "120px"
    }
}
```

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `label` | string | Auto from key | Column header text. Default converts `snake_case` to `Title Case` |
| `format` | string | none | Formatting function: `currency`, `number`, `percent`, `date`, `datetime` |
| `decimals` | number | page default | Decimal places, 0 to 6, for `currency`, `number` and `percent`. Overrides `amount_unit_format` / `qty_unit_format` for this column |
| `visible` | boolean | `true` | Set to `false` to hide the column (data is still available for export/hooks) |
| `width` | string | auto | CSS width for the column |

## Format Types

`currency`, `number` and `percent` columns are right-aligned, header and
totals included, so the digits line up. Every formatted column sorts on its
value, not its text (see [Sorting](#sorting)).

### `currency`

Formats numbers as US dollars using `Intl.NumberFormat`.

```json
{ "total_price": { "format": "currency" } }
```

| Raw Value | Displayed |
|-----------|-----------|
| `15.5` | `$15.50` |
| `1234.567` | `$1,234.57` |
| `0` | `$0.00` |

Decimal places are controlled by the `amount_unit_format` setting. Default is 2 decimals.

```json
// In settings:
{ "amount_unit_format": "$0.0000" }  // → 4 decimal places
```

One column can set its own count with `decimals`:

```json
{ "unit_price": { "format": "currency", "decimals": 4 } }  // → $9.4325
```

### `date`

Formats date strings using the browser's locale via `Date.toLocaleDateString()`.

```json
{ "date_issued": { "format": "date" } }
```

| Raw Value | Displayed (en-US) |
|-----------|-----------|
| `2024-06-15` | `6/15/2024` |
| `2024-06-15T14:30:00` | `6/15/2024` |

If the value cannot be parsed as a date, it is displayed as-is.

### `datetime`

A date with its time, for MySQL `DATETIME` values (`YYYY-MM-DD HH:MM[:SS]`,
with a space or a `T`). The value is read as local wall-clock time, with no
time-zone shift. Seconds are not shown.

```json
{ "date_scheduled": { "format": "datetime" } }
```

| Raw Value | Displayed (en-US) |
|-----------|-----------|
| `2026-12-16 14:05:33` | `12/16/2026 2:05 PM` |
| `2026-12-16` | `12/16/2026` |

XLSX exports get a real date-time cell (`mm/dd/yyyy h:mm AM/PM`).

### `number`

Formats numbers with locale-aware thousands separators and configurable decimal places.

```json
{ "qty_fulfilled": { "format": "number" } }
```

| Raw Value | Displayed |
|-----------|-----------|
| `10.5` | `10.50` |
| `1234` | `1,234.00` |

Decimal places are controlled by the `qty_unit_format` setting. Default is 2 decimals.

```json
// In settings:
{ "qty_unit_format": "0.0000" }  // → 4 decimal places
```

For whole quantities and counts, keep the separators and drop the decimals:

```json
{ "qty": { "format": "number", "decimals": 0 } }  // 1234 → 1,234
```

### `percent`

Multiplies by 100 and appends `%`. Assumes the raw value is a decimal (e.g., `0.15` = 15%).

```json
{ "margin": { "format": "percent" } }
```

| Raw Value | Displayed |
|-----------|-----------|
| `0.234` | `23.40%` |
| `0.5` | `50.00%` |
| `1.0` | `100.00%` |

`"decimals": 1` gives `23.4%`.

## Column Header Labels

By default, column headers are generated from the SQL alias by converting `snake_case` to `Title Case`:

| SQL Alias | Default Header |
|-----------|---------------|
| `so_num` | `So Num` |
| `date_issued` | `Date Issued` |
| `qty_to_fulfill` | `Qty To Fulfill` |
| `customer_name` | `Customer Name` |

Override with the `label` property:

```json
{
    "so_num": { "label": "SO #" },
    "qty_to_fulfill": { "label": "Qty Open" }
}
```

## Hidden Columns

Hide columns from the table while keeping the data available for hooks and export:

```json
{
    "internal_id": { "visible": false },
    "sort_key": { "visible": false }
}
```

Hidden columns are:
- Not displayed in the DataTable
- Still present in the data passed to `onRenderRow` and `onExport` hooks
- Included in XLSX/CSV exports (unless filtered by `onExport`)

## Column Width

Set explicit widths to prevent columns from auto-sizing:

```json
{
    "description": { "width": "300px" },
    "so_num": { "width": "100px" }
}
```

## Record Links

`link` makes a cell open a record in Fishbowl when the user clicks it.

```json
"order_num": { "label": "Order #", "link": { "module": "Sales Order" } },
"description": { "label": "Description", "link": { "module": "Product", "key": "product_num" } }
```

- `module` is the module name as Fishbowl spells it: "Sales Order", not
  "SalesOrder".
- Fishbowl opens a record by its **number or name, never its id**. By default
  the cell's own value is used, so put `link` on the number column. `key`
  names another column in the row that holds the number.
- A row whose number is blank gets plain text.
- Links exist only inside the Fishbowl client. In demo mode and on the web the
  cell is plain text.
- Sorting, search and exports use the cell's value, as before.

## Grand Total Row

`grand_totals` in `#settings` adds one total row under the table.

```json
{ "grand_totals": ["qty", "total_price"] }
```

- Each listed column is summed and shown in that column's own format. The
  first visible column that is not a total reads "Total".
- The row sums the rows that match the current search, across all pages.
- A double rule sets it apart from the group subtotals.
- It works together with `group_by` and `group_totals`:

```json
{ "group_by": "customer", "group_totals": ["qty", "amount"], "grand_totals": ["qty", "amount"] }
```
- XLSX and Markdown exports end with a total row. It sums every exported row,
  because an export holds all the rows and not the searched ones. CSV stays
  flat data and gets no total row.

## Sorting

Clicking a header sorts on the column's value, so `$900.00` comes before
`$1,030.00` and dates sort by date. Search still matches the text shown.

`order_by` in `#settings` sets the order the table first draws in:

```json
{ "order_by": [ { "column": "ship_date", "dir": "desc" }, { "column": "customer" } ] }
```

- `dir` is `asc` (the default) or `desc`. A hidden column can be a sort column.
- Clicking a header replaces it.
- In a grouped table the groups come first, and `order_by` sorts the rows
  inside each group.
- Exports write the rows in the order shown on screen. They hold every row,
  not only the searched ones.
- Keep an `ORDER BY` in the SQL as well: an older cloudpages.js ignores
  `order_by`.

## Grouping

`group_by` in `#settings` groups the rows under a header per value.
`group_totals` adds a subtotal row to each group. It requires the DataTables
RowGroup extension vendored, version 1.1 or later for two levels.

```json
{
  "group_by": ["customer", "so_num"],
  "group_totals": ["qty", "amount"],
  "grand_totals": ["qty", "amount"],
  "group_options": ["customer", "so_num", "part"],
  "group_order": { "by": "amount", "dir": "desc" }
}
```

- **Levels.** `group_by` is one column key, or an array of two (outer,
  inner). Subtotals appear at every level, each labelled "*group* total"
  (for example "Acme Supply total"). The outer subtotal is bold. The first
  column steps in one level per group.
- **Folding.** Click a group header to fold it. A folded group shows as one
  row, "▸ 5109 (2)", with its totals. Click that row to unfold it. A group
  with no `group_totals` keeps its header row when folded.
- **The Groups menu**, next to Columns, offers:
  - *Expand all*.
  - *Collapse all*: every level folds, which gives a summary view.
  - *Show <inner> totals* (two levels only).
  - *Order groups by*: name A to Z or Z to A, or each `group_totals` column
    high to low or low to high.
  - *Group by* and *Then by*: these appear only when `group_options` lists
    the columns a user may group by. "None" is always offered.
- **`group_order`** sets the order the groups open in. `by` is `"name"` or a
  `group_totals` key, and `dir` is `asc` or `desc`. Ordered by a total, the
  inner groups follow their own totals too.
- Folding changes only the screen. Totals, search and exports cover every
  row. Exports hold no subtotal rows.
- A grouped table renders whole, with no paging, so folded rows don't count
  toward a page. Set `paginate_grouped: true` to page it anyway.
- A new run unfolds every group and keeps the grouping the user picked.

On an older cloudpages.js, `group_options`, `group_order` and folding are
ignored. **An array `group_by` is not safe there**: it groups wrongly. Use a
single key until the page loads a build that supports two.

## Auto-Detected Columns

Columns returned by your SQL query that are **not** listed in the columns config still appear in the table. They use:
- Header: `snake_case` → `Title Case`
- Format: none (raw value displayed as-is)
- Visible: `true`
- Width: auto

This means you only need to configure columns that need special formatting, labels, or visibility control.

## Full Example

```html
<script id="columns" type="application/json">
{
    "so_num": {
        "label": "SO #",
        "width": "100px"
    },
    "customer_name": {
        "label": "Customer"
    },
    "total_price": {
        "label": "Total",
        "format": "currency"
    },
    "total_tax": {
        "label": "Tax",
        "format": "currency"
    },
    "date_issued": {
        "format": "date"
    },
    "qty_fulfilled": {
        "label": "Qty Shipped",
        "format": "number"
    },
    "margin": {
        "format": "percent"
    },
    "internal_id": {
        "visible": false
    }
}
</script>
```
