# The TMPROF file format

TMPROF is a plain-text, line-based snapshot of per-call-site allocation counters. It is the
file `memprofile` reads and writes; any Tigr program — compiled with any debug/profile
instrumentation, or even a test script building the file by hand — can produce one.

## Shape

```
TMPROF 1
# program: my_app.tg
# captured: 2026-12-15T10:00:00Z
SITE 1 120 118 15360 15104 app_frame(): list(...)
SITE 2 4   0   512   0     cache_put(): Node(...)
SITE 3 9   9   900   900   once(): {}
```

- Line 1 is always `TMPROF <version>`. This module implements version `1`.
- A line starting with `#` is a comment. Two keys are recognized, `program` and `captured`
  (free text / an ISO-8601-ish timestamp); any other `# ...` line is ignored, so an exporter is
  free to add its own.
- Every other non-blank line is `SITE <site_id> <allocs> <frees> <bytes> <bytes_freed> <label>`:
  - `site_id`: an integer identifying the call site. How IDs are assigned is entirely up to the
    exporter — hand-assigned constants, a hash of a source location, anything consistent
    across the two snapshots being compared.
  - `allocs`, `frees`: cumulative counts since the program started (or since the counters were
    last reset — the format does not mandate a reset policy).
  - `bytes`, `bytes_freed`: cumulative bytes moved, same counting rule as `allocs`/`frees`.
  - `label`: the rest of the line, free text (may contain spaces, may be empty). Typically a
    source location or function name, but `memprofile` never interprets it — it is only ever
    displayed.
- Blank lines are ignored. Fields are separated by single spaces; `memprofile.format_text`
  always writes exactly one space.

## Why cumulative counters, not "live bytes" directly

Live bytes at a site is `bytes - bytes_freed` (`memprofile.site_live_bytes`). Keeping both raw
counters — rather than only the subtraction — lets a diff between two snapshots also show
alloc/free *churn* (`allocs`/`frees` both large but canceling out) separately from a true leak
(`bytes` growing with `bytes_freed` flat). Same reasoning as `heaptrack`/UMDH-style tools.

## The `captured` timestamp, and growth rate

The `# captured: ...` comment is free text (see `docs/diffing.md` for the byte-delta vs.
growth-rate distinction it enables): `parse_captured_epoch_seconds` (used internally by
`diff_elapsed_seconds`) recognizes exactly two shapes, and returns `-1` ("unknown") for
anything else, including an empty/missing value:

- a bare decimal integer: epoch seconds (UTC), the exporter's own clock;
- the ISO-8601 UTC shape shown in the example above, `YYYY-MM-DDTHH:MM:SSZ` (always `Z`, always
  this exact field width — no fractional seconds, no `+HH:MM` offset).

A `captured` value in any other shape is accepted by the file parser (it is only ever a free
comment as far as `parse_text` is concerned) but makes `diff_elapsed_seconds` report "unknown",
same as a missing `captured` line.

## Parsing is forgiving

`parse_text`/`read_file` return a `SnapshotResult` with `ok` and `errors`. A single malformed
`SITE` line (for example a non-numeric field) is skipped and recorded in `errors`; the rest of
the snapshot still parses. Only a missing/unrecognized `TMPROF <version>` header line fails the
whole parse (`ok = False`).

## Where the real data comes from

This module does not produce TMPROF files from a running program — that is the exporter's job,
and deliberately out of scope here (see the project's design notes on a `site_id` header word
written by the allocator). Until an exporter exists, build a `Snapshot` by hand for tests or
demos:

```tigr
from memprofile import Snapshot, Site, write_file

s: Snapshot = Snapshot()
s.program = "my_app.tg"
s.sites.append(Site(1, "app_frame(): list(...)", 120, 118, 15360, 15104))
write_file("before.tmprof", s)
```

Any future exporter — whatever mechanism it uses to learn `site_id`, `allocs`, `frees`,
`bytes`, `bytes_freed` for each call site — only needs to write this text shape for
`memprofile` (and the `tigr_resource_inspector` CLI built on it) to read it.
