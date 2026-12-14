---
title: "WHERE f = 0.1 returned zero rows: a file-pruning bug in PyIceberg"
description: "How a 32-bit float bound and a 64-bit literal made PyIceberg skip the only file that held the row, and what to test in any engine that prunes files."
---

# `WHERE f = 0.1` returned zero rows: a file-pruning bug in PyIceberg

*Ethan Wang, December 2026*

A table had a row where `f` was `0.1`. The query `f = 0.1` returned nothing. No error,
no warning, and `count()` said 0. The query `f IN (0.1, 0.2)` returned the row.

This is the story of that bug in PyIceberg, why it happened, and what I now check in
any engine that skips files.

## The reproduction

One Iceberg table, one `float` column, one data file with three rows:

```python
tbl.append(pa.table({
    "id": pa.array([1, 2, 3], pa.int32()),
    "f":  pa.array([0.1, 0.5, 0.2], pa.float32()),
}))
```

| Filter | ids returned | expected |
|---|---|---|
| `f = 0.1` | `[]` | `[1]` |
| `f = 0.5` | `[2]` | `[2]` |
| `f != 0.1` | `[2, 3]` | `[2, 3]` |
| `f IN (0.1, 0.2)` | `[1, 3]` | `[1, 3]` |
| `f >= 0.1` | `[1, 2, 3]` | `[1, 2, 3]` |

`=` and `IN` disagreed about the same row. `0.5` worked and `0.1` did not. Those two
facts point at the cause.

## Two implementations of one predicate

A scan in PyIceberg evaluates a filter twice.

1. **Pruning.** Each data file records the minimum and maximum of every column. Before
   opening a file, PyIceberg compares the filter value with those bounds. If the value
   is below the minimum or above the maximum, the file is skipped.
2. **Row filtering.** For files that survive, the filter runs on the rows themselves,
   through PyArrow.

The row filter was correct. It converted `0.1` to a 32-bit Arrow scalar, which equals
the stored value.

The pruning step was not. An Iceberg `float` is a 32-bit IEEE 754 number, and `0.1` has
no exact 32-bit form. The nearest one is `0.10000000149011612`. That is the value in
the file, and so it is the file's recorded minimum. The filter literal was still the
64-bit `0.1`. The check was:

```python
if lower_bound > literal.value:
    return ROWS_CANNOT_MATCH
```

`0.10000000149011612 > 0.1` is true, so the only file that held the row was skipped.

The rest of the table follows from this:

- `0.5` is exact in 32 bits, so the bound and the literal were equal.
- `IN (0.1, 0.2)` kept the file because `0.2` was still inside the bounds. Once the
  file was read, the row filter found both rows.
- The bug needed the value to be the file's minimum (or, for values that round down
  such as `0.7`, the maximum). A `0.1` in the middle of a file's range was found.

That last point is why this could sit unnoticed. Most `float` lookups worked.

## It was worse for deletes

Deletes use the same bounds. The fix's author showed that `delete("value != 0.1")`
decided no row in the file could be `0.1`, and dropped the whole file, including the
row that should have been kept. A wrong `SELECT` is a wrong answer. A wrong `DELETE`
is lost data.

## How I found it, and what I got wrong

I found it with a small differential tester: build a tiny table with random values, run
random filters through `tbl.scan()`, and compare the result with the same predicate
applied directly to the rows. Any difference is a bug in one of the two.

I filed it as [issue 4727](https://github.com/apache/iceberg-python/issues/4727) on
December 11. What I had missed is that a fix was already open:
[pull request 4108](https://github.com/apache/iceberg-python/pull/4108) by hzmsh, from
October, with a better write-up than mine, including the delete case. It was merged on
December 13. The fix narrows the literal to 32 bits when it is created, which is also
what the Java implementation does.

So the credit for the fix is not mine. My part was an independent report and a
confirmation that the reproduction passes on main after the merge. The lesson on
process is simple: search open pull requests, not only open issues, before filing.

## What I check now

Pruning is a second implementation of your predicate. It runs on summaries (min, max,
null counts, partition values) instead of rows, usually in different code, often with
different types. When the two disagree, the pruning side wins, silently, because the
rows are never read.

Three checks that would have caught this one:

- **Use boundary values.** Test filters where the literal equals the file's minimum
  and maximum, not only values in the middle.
- **Use values that do not round-trip.** `0.1` and `0.7` for `float`; large integers
  near type limits; timestamps at a coarser precision than the literal.
- **Compare operators against each other.** `x = v` and `x IN (v)` must agree. So must
  `x = v` and `NOT (x != v)` on non-null rows. These need no reference engine at all.

None of this is specific to Iceberg. Parquet row-group statistics, zone maps and
partition pruning all have the same shape: a fast path that answers "can this chunk
match?" from metadata. It is worth testing that fast path as if it were a separate
query engine, because it is one.

---

[More writing](./)
