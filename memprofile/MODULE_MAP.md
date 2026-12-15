# Module map

## Capabilities

Distribution `tigr_memprofile` exposes `import memprofile`.

| Capability | Public API | Verified targets |
| --- | --- | --- |
| TMPROF file format | `Snapshot`, `Site`, `parse_text`, `format_text`, `read_file`, `write_file`, `FORMAT_VERSION` | windows-x64 |
| Live/outstanding accounting | `site_live_bytes`, `site_live_count` | windows-x64 |
| Before/after diff | `SiteDelta`, `diff`, `delta_bytes`, `delta_count`, `rank_by_growth`, `leak_suspects` | windows-x64 |
| Growth rate + noise filtering | `parse_captured_epoch_seconds`, `diff_elapsed_seconds`, `delta_bytes_per_sec`, `rank_by_growth_rate`, `leak_suspects_above` | windows-x64 |
| Text report | `render_report`, `render_summary` | windows-x64 |
| JSON report | `render_report_json`, `render_summary_json` | windows-x64 |

## Source ownership

| File | Owns |
| --- | --- |
| `_record.tg` | `Site`, live-byte/live-count helpers |
| `_file.tg` | `Snapshot`, TMPROF parsing and writing |
| `_time.tg` | `captured_at` timestamp parsing (epoch seconds or ISO-8601 UTC) |
| `_diff.tg` | `SiteDelta`, before/after diff, byte-delta ranking, rate-based ranking, threshold filtering |
| `_report.tg` | Text table/summary rendering, JSON array/object rendering |

## Dependencies

- `fs` (standard library): `read_text`/`write_text` in `_file.tg`.
- No other `tigr_*` module.
