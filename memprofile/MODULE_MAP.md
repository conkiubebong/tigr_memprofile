# Module map

## Capabilities

Distribution `tigr_memprofile` exposes `import memprofile`.

| Capability | Public API | Verified targets |
| --- | --- | --- |
| TMPROF file format | `Snapshot`, `Site`, `parse_text`, `format_text`, `read_file`, `write_file`, `FORMAT_VERSION` | windows-x64 |
| Live/outstanding accounting | `site_live_bytes`, `site_live_count` | windows-x64 |
| Before/after diff | `SiteDelta`, `diff`, `delta_bytes`, `delta_count`, `rank_by_growth`, `leak_suspects` | windows-x64 |
| Text report | `render_report`, `render_summary` | windows-x64 |

## Source ownership

| File | Owns |
| --- | --- |
| `_record.tg` | `Site`, live-byte/live-count helpers |
| `_file.tg` | `Snapshot`, TMPROF parsing and writing |
| `_diff.tg` | `SiteDelta`, before/after diff, ranking |
| `_report.tg` | Text table and summary rendering |

## Dependencies

- `fs` (standard library): `read_text`/`write_text` in `_file.tg`.
- No other `tigr_*` module.
