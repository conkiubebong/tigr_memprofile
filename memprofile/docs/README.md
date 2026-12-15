# tigr_memprofile documentation

- [File format](file-format.md): the TMPROF snapshot text format any Tigr program can write
- [Diffing and reporting](diffing.md): comparing two snapshots and reading the report

## Conventions

- A `Snapshot` holds one row (`Site`) per call site: `site_id`, a free-form `label`, and
  cumulative `allocs`/`frees`/`bytes`/`bytes_freed` counters.
- This module never reads process memory or an allocator. It only parses, compares and
  displays snapshot files that something else wrote. See [file-format.md](file-format.md)
  for what "something else" needs to do.
- `int()` on a malformed numeric field is never called directly on untrusted input inside this
  module: every `SITE` line is validated digit-by-digit first, so a corrupt snapshot produces a
  reported parse error, not a crash.

## Imports

`import memprofile`.

## Testing

From the repository root:

```sh
daomai run --path . tests/test_memprofile.tg
```

The test builds fake snapshots in memory (no real exporter exists yet — see
[file-format.md](file-format.md#where-the-real-data-comes-from)), round-trips them through the
TMPROF text format, and checks the diff/report pipeline end to end.

## Platforms

Verified on Windows x64. The module has no platform-specific code; it only uses the standard
`fs` module and string/list builtins, so Linux x64 is expected to work but is not yet verified
on that target here.

## Origin

Written for this repository. No third-party code. Licensed under [MIT](../LICENSE-MIT) or
[Apache-2.0](../LICENSE-APACHE), your choice. Source layout: [MODULE_MAP.md](../MODULE_MAP.md).
