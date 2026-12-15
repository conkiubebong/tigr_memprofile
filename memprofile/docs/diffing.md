# Diffing and reporting

The UMDH workflow: take a snapshot, let the program run for a while, take another snapshot,
compare. `memprofile.diff` does the comparison; `memprofile.render_report` prints it.

## Diffing two snapshots

```tigr
from memprofile import read_file, diff, leak_suspects, render_report

before = read_file("before.tmprof").snapshot
after = read_file("after.tmprof").snapshot
deltas = diff(before, after)
```

`diff` returns one `SiteDelta` per call site that appears in *either* snapshot:

- A site present in both: `before_live_bytes`/`before_live_count` and
  `after_live_bytes`/`after_live_count` are both filled in, `is_new` is `False`.
- A site only in `after` (it started allocating after the first snapshot): the `before_*`
  fields stay `0` and `is_new` is `True`.
- A site only in `before` never appears in the output as "removed" — it simply has
  `after_live_bytes = 0`, same as any site that fully freed everything.

`delta_bytes(d)` is `d.after_live_bytes - d.before_live_bytes`; `delta_count(d)` the same for
the outstanding allocation count.

## Ranking and filtering

- `rank_by_growth(deltas)`: every delta, worst (most bytes grown) first.
- `leak_suspects(deltas)`: only deltas with `delta_bytes(d) > 0`, same ordering. This is usually
  what you want — sites that shrank or stayed flat are not leak candidates.

## Rendering

```tigr
print(render_report(leak_suspects(deltas), 20))   # top 20 rows
print(render_summary(deltas))                     # one-line totals
```

Example `render_report` output:

```
  site   delta_bytes  delta_count  live_bytes  label
---------------------------------------------------------------------
     2         4500           50        5000  cache_put(): Node(...)
     4          300            3         300  new_site(): Buffer(...) (new)
```

`render_report`'s `top` argument caps the row count (`0` or negative means no limit); the
label column is truncated past 60 characters. `render_summary` gives a one-line count of how
many sites grew, shrank, or stayed flat, plus the net byte delta — useful as the first line of
a CI check ("did total live bytes grow across this run?").
