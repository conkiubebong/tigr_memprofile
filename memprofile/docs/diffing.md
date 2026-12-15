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

## Machine-readable output

`render_report_json(deltas, top)` and `render_summary_json(deltas)` are the same data as
`render_report`/`render_summary`, as JSON instead of a text table — for a CI step that parses
the result instead of grepping it:

```tigr
print(render_report_json(leak_suspects(deltas), 20))
# [{"site_id":2,"delta_bytes":4500,"delta_count":50,"live_bytes":5000,"label":"cache_put(): Node(...)","is_new":false}]
print(render_summary_json(deltas))
# {"sites":3,"grown":1,"shrank":1,"unchanged":1,"net_bytes":4200}
```

`render_report_json`'s `top` caps the row count the same way as `render_report`, but it has no
"N more site(s) not shown" line — that line is presentation, not data.

## Ranking by growth RATE, and thresholds to cut noise

A site that leaked 100 bytes over one second is a worse sign than one that leaked 100,000
bytes in a one-time startup allocation three hours earlier. `rank_by_growth`/`leak_suspects`
only ever look at the absolute byte delta, so they cannot tell the two apart. When both
snapshots carry a `captured_at` timestamp (see `docs/file-format.md`), `memprofile` can rank -
and filter - by bytes *per second* instead:

```tigr
from memprofile import diff_elapsed_seconds, delta_bytes_per_sec, rank_by_growth_rate, leak_suspects_above

elapsed: int = diff_elapsed_seconds(before.snapshot, after.snapshot)  # seconds, or -1 if unknown
ranked = rank_by_growth_rate(deltas, elapsed)   # worst bytes/sec first
rate: float = delta_bytes_per_sec(ranked[0], elapsed)

# Only sites that grew more than 1000 bytes AND at least 10 bytes/sec - cuts noise from
# one-time allocations that are large but not actually still growing:
suspects = leak_suspects_above(deltas, 1000, 10.0, elapsed)
```

`diff_elapsed_seconds` returns `-1` when either snapshot has no `captured_at`, when it does not
parse (see `docs/file-format.md` for the two recognized shapes), or when `after` is not later
than `before`. Every rate-aware function treats `-1`/non-positive elapsed seconds as "no rate
available": `delta_bytes_per_sec` then returns `0.0`, `rank_by_growth_rate` falls back to the
deltas' original relative order, and `leak_suspects_above`'s rate condition is skipped (only
`threshold_bytes` filters). `leak_suspects_above(deltas, 0, 0.0, elapsed)` reproduces
`leak_suspects(deltas)` exactly.
