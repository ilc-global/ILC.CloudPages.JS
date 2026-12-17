# Spec 07: Row cap (`max_rows`), declined

**Status:** declined 2026-12-16. **Asked by:** the Jasper report converter, request 7.

The request was to show the first N rows with a "showing N of M" notice.

It was declined for three reasons:

- A cap in the browser doesn't make the query or the bridge transfer any
  cheaper. Every row is still fetched.
- The table already paginates results of 100 rows or more.
- The defaults in spec 02 stop the main cause, a converted report opening
  unfiltered.

Revisit if large results still cause trouble after spec 02. The fix to look
at then is a SQL-side limit with a "more rows exist" notice.
