# Spec 06: `datetime` column format

**Status:** accepted 2026-12-16, built on feature/report-converter-gaps. **Asked by:** the Jasper report converter, request 6.

## Key

`"format": "datetime"` on a column.

```json
{ "date_scheduled": { "label": "Scheduled", "format": "datetime" } }
```

## Behaviour

- Input: `YYYY-MM-DD HH:MM` or `YYYY-MM-DD HH:MM:SS`, with a space or a `T`
  between the date and the time. This is how MySQL returns `DATETIME`.
- The value is read as local wall-clock time, with **no time-zone shift**.
- Display: the locale date followed by a short time, without seconds, for
  example `12/16/2026 2:05 PM`.
- A date with no time is shown as the date alone. A value that can't be
  parsed is shown as it arrived. A blank shows as blank.
- It sorts on the value (spec 04).
- XLSX: a real date-time cell, formatted `mm/dd/yyyy h:mm AM/PM`. CSV and
  Markdown get the displayed text.

## On an older build

Unknown formats fall through to the raw value, so the column shows
`2026-12-16 14:05:00`. It stays readable, with no error.

## Check

- A demo row in a time zone west of UTC shows the same wall-clock time.
- Values with and without seconds, with a `T`, date only, and blank. The XLSX
  cell type.
