---
title: "Write it, read it back, compare: four round-trip bugs in dbt-duckdb"
description: "A date that moved by a month, a decimal that became text, and values under the wrong column names. What files forget, and a small test that catches it."
---

# Write it, read it back, compare: four round-trip bugs in dbt-duckdb

*Ethan Wang, December 2026*

A model wrote February 1 to a JSON file. The view over that file said January 2.
No error, no warning.

dbt-duckdb can store a model as files instead of a table. It writes Parquet, CSV or
JSON, then creates a view that reads the files back. Downstream models query the view
and assume it holds what the model produced.

I wanted to know if that was true, so I wrote 27 external models covering the write
options and compared each view with its source. That test, and the follow-up work it
led to, turned up four cases where the answer was no.

## 1. The date that moved

{% raw %}
```sql
{{ config(materialized='external', format='json',
          options={'dateformat': '%m-%d-%Y'}) }}
select date '2026-02-01' as d
```
{% endraw %}

The file holds `"02-01-2026"`. The view was created without the format, so DuckDB had
to detect one. It read the text as day first: January 2.

With `%m/%d/%Y` the column came back as text instead. That is the better failure,
because the next date function complains. The first one produces a valid, wrong date.

**Fix:** pass the write format to the reader ([#1016](https://github.com/duckdb/dbt-duckdb/pull/1016), merged).

## 2. The decimal that became text

{% raw %}
```sql
{{ config(materialized='external', format='parquet',
          options={'partition_by': 'amount'}) }}
select 1 as id, 1.50::decimal(10,2) as amount
union all select 2, 2.25
```
{% endraw %}

`select sum(amount)` on this model failed: there is no `sum(VARCHAR)`.

Parquet stores types, so this looks impossible. But a partition column is normally not
in the Parquet file. It lives in the directory name, `amount=1.50/`, and a directory
name is only text. DuckDB has to guess the type from it.

| Type in the model | Type read back |
|---|---|
| `DECIMAL(10,2)` | `VARCHAR` |
| `BOOLEAN` | `VARCHAR` |
| `SMALLINT` | `BIGINT` |

Dates and ordinary integers happened to survive the guess, which makes the problem
easy to miss.

**Fix:** pass the model's own column types to the reader as `hive_types`
([#1021](https://github.com/duckdb/dbt-duckdb/pull/1021), merged).

## 3. The values under the wrong names

A CSV file with no header has no column names, so the reader needs a list of them.
dbt-duckdb left the partition columns out of that list, since they are normally not in
the file.

With `write_partition_columns: true`, they are in the file. The list was one name
short, and every column after the partition column moved over by one. A row written as
`(1, 'a', 'x')` came back as `(1, 'a', 1)`.

**Fix:** keep the partition columns in the list when that option is on
([#1028](https://github.com/duckdb/dbt-duckdb/pull/1028), merged).

## 4. The one that depends on what you run

Bug 2 was fixed by taking the types from the model as it runs. But dbt can also run
only a downstream model, and register a view over files that an earlier run wrote. The
upstream model does not run, so there are no types to take, and the guessing is back.

I reported this as [#1025](https://github.com/duckdb/dbt-duckdb/issues/1025). Another
contributor, inanitynoupcase, fixed it in
[#1042](https://github.com/duckdb/dbt-duckdb/pull/1042), merged on December 22. I also wrote one, and only
noticed theirs after opening mine, so I closed mine and reviewed theirs. Check the open
pull requests before you write the code.

One thing from my attempt was useful in the review. The first version read the existing
view's types with `DESCRIBE`, and DuckDB binds the view again to answer that. If the
files behind the view are gone, for example after the model's location changed,
`DESCRIBE` raises an IO error. `duckdb_columns()` returns the stored types without
touching the files, and the merged fix uses it.

## What the four have in common

In each case the writer knew something that the file did not record:

| What was lost | Where it was known |
|---|---|
| The date format | the write options |
| The partition column's type | the model's query |
| The column names and their order | the model's query |
| The types, once the model is not running | the earlier run |

The reader filled the gap with a guess, and the guess was often right. That is why
these bugs last: the common cases work, and the others may not raise an error.

## The test

For any system that writes data and reads it back, three checks cover most of this.

**Compare the types**, not only the values:

```sql
describe select * from source;
describe select * from read_back;
```

**Compare the rows in both directions.** One direction misses extra rows, and `ALL`
keeps duplicates from hiding:

```sql
(select * from source except all select * from read_back)
union all
(select * from read_back except all select * from source);
```

Do the types first. A set comparison may cast both sides to a common type, so a
decimal that turned into text can still look equal.

**Choose values that expose a guess.** `2026-02-25` can only be read one way when the
day and month swap. `2026-02-01` can be read two ways, so it finds the bug. The same
goes for decimals, booleans, small integers, nulls and text that looks like a number.

Then vary the options together. Bug 3 needs three of them at once: no header, a
partition column, and that column written to the file.

## A fix can break the next reader

Bug 2 has a side that looked like a feature. If a model writes a partition key as text,
such as `'2026-02-01'`, DuckDB used to guess that it was a date. My fix made the view say
text again, which is what the model produced.

A reviewer, [luc-pimentel](https://github.com/luc-pimentel), ran the branch against a
stand-in for the AWS Glue client and found a setup that relied on the guess. The Glue
plugin matched partition keys on both name and type, so a key declared as `date` no
longer matched, and a second run stopped registering its new partition. Matching on the
name alone fixed it, in the same pull request.

Correcting a type is a behaviour change. Something downstream may have been relying on
the wrong type.

*All four fixes are on dbt-duckdb's main branch, three of them mine. The latest release when I
wrote this, 1.12.0, came out before they were merged.*
