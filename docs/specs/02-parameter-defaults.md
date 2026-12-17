# Spec 02: Defaults for date ranges and multi dropdowns

**Status:** accepted 2026-12-16, built on feature/report-converter-gaps. **Asked by:** ilcreports-dev, request 2.

## 2a. Date range `default`

A date range parameter (`"type": "date", "mode": "range"`) takes `default` as a preset key:

```json
{ "type": "date", "mode": "range", "label": "Date", "default": "today" }
{ "type": "date", "mode": "range", "label": "Date", "default": "last_n", "default_n": 90, "default_unit": "days" }
```

- Valid keys are the existing preset keys: `all`, `today`, `yesterday`,
  `this_week`, `this_week_td`, `last_week`, `last_week_td`, `next_week`,
  `next_4_weeks`, `this_month`, `this_month_td`, `last_month`,
  `last_month_td`, `next_month`, the same five forms for `quarter` and
  `year`, `last_30`, `last_365`, `next_30`, `next_365`, plus `last_n` and
  `next_n`. `custom` means no default. (Corrected 2026-12-16: the first list
  sent to ilcreports-dev left out `next_4_weeks` and the four day-count keys.)
- `default_n` (a whole number of 1 or more, default 7) and `default_unit`
  (`days`, `weeks`, `months`, `quarters` or `years`, default `days`) apply only
  to `last_n` and `next_n`. "Last 30 days" is `"last_30"`; any other window,
  such as 90 days, is `"last_n"` + `90` + `"days"`.
- On load, the preset picker shows the preset and the start and end inputs
  are filled, exactly as if the user had picked it. The dates are worked out
  on the day the page opens.
- An unknown key is ignored, with a console warning. The range opens empty.

## 2b. Multi dropdown `default`

A `"mode": "multi"` dropdown takes `default` as an array of values:

```json
{ "type": "dropdown", "mode": "multi", "sql": "...", "value": "id", "default": ["20", "25"] }
```

- Values are compared as strings. A single value that is not an array is
  treated as a one-item array.
- Options that match are ticked as they are added, whether the options come
  from a static list or from SQL. The summary then reads "N selected".
- A default value that never appears among the options is skipped, with a
  console warning. If none match, the control reads "All".
- **Early run:** until the option list has loaded, `getValue` returns the
  configured default array, so a report run before the load still filters.

## On an older build

Both keys are ignored. The range opens empty and the multi dropdown reads
"All". There is no error, but the report runs unfiltered, as it does today.

## Check

- Demo page with each preset as a default: the dates match `presetDates` for
  today's date.
- Multi dropdown with static options and with SQL options. A default with one
  missing value. Pressing Run before the SQL options load sends the defaults.
- The parameter summary in exports shows the default preset name.
