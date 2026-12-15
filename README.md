# tigr_memprofile

The TMPROF allocation-record snapshot format, and a before/after diff and text report for
diagnosing memory/resource leaks in any Tigr program (UMDH-like), grouped by call site.

This is a library: it parses, compares and displays TMPROF snapshot files. It does not read
process memory, does not instrument an allocator, and is not a standalone application — the
[tigr_resource_inspector](https://github.com/conkiubebong/tigr_resource_inspector) CLI is built
on top of it. Any Tigr program that writes a TMPROF file, by whatever mechanism, can be
diagnosed with either one.

## Install

```sh
daomai install tigr_memprofile
```

## Import

```python
import memprofile
```

## Quick start

```tigr
from memprofile import Snapshot, Site, write_file, read_file, diff, leak_suspects, render_report

# Until a real exporter exists, build a snapshot by hand (see docs/file-format.md):
before = Snapshot()
before.sites.append(Site(1, "app_frame(): list(...)", 100, 100, 10000, 10000))
write_file("before.tmprof", before)

after = Snapshot()
after.sites.append(Site(1, "app_frame(): list(...)", 500, 100, 50000, 10000))
write_file("after.tmprof", after)

deltas = diff(read_file("before.tmprof").snapshot, read_file("after.tmprof").snapshot)
print(render_report(leak_suspects(deltas), 20))
```

See [memprofile/docs/README.md](memprofile/docs/README.md) for the full guide: the file format
spec and the diff/report API.

## Capabilities

- `Snapshot`/`Site` and `read_file`/`write_file`: TMPROF snapshots.
- `diff`, `rank_by_growth`, `leak_suspects`: before/after leak analysis.
- `render_report` and JSON report helpers: deterministic diagnostics output.

Runtime: DaoMai/Tigr on Windows x64; standard `fs` and `sys` only. This module
does not inspect live process memory or instrument allocations; it consumes
caller-produced TMPROF files.
