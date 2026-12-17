# Spec 08: Folding groups

**Status:** accepted 2026-12-16, built on feature/report-converter-gaps. **Asked by:** Israel, 2026-12-16 (feature parity with grouped Jasper reports).

## Behaviour

No new key. Every grouped table (spec 05) gets these:

- **Fold one group.** Click a group header. A caret shows its state: ▾ open,
  ▸ folded. A folded group shows as **one row**: its subtotal row, labelled
  "▸ 5109 (2)", with its totals. Click that row to unfold it. Its rows and its
  inner groups are hidden. A group with no `group_totals` keeps its header row
  when folded.
- **Groups menu.** A "Groups" button sits next to "Columns" and has these
  actions:
  - *Expand all*.
  - *Collapse all*: every level folds, so opening an outer group shows its
    inner groups already folded. Only the outer rows, the outer subtotals and the grand
    total are left. This is the summary view.
  - *Show <inner> totals* (two levels only): the outer groups are open and
    every inner group is folded to its subtotal.
- Folding changes only the screen. Totals, search and exports still cover
  every row.
- A new run unfolds every group. Changing the grouping (spec 09) unfolds too.

## Paging

A grouped table renders whole, with no paging. Otherwise a page would still
count the rows of its folded groups. Set `settings.paginate_grouped: true` to
page a grouped table anyway.

## On an older build

The rows are never folded, and there's no Groups button. There's no error.

## Check

- Fold an outer group and an inner group, and fold an inner group inside a
  folded outer group, then unfold it.
- Collapse all, Show SO totals and Expand all, in the S, M and L sizes.
