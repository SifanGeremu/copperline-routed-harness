# ADMISSION

Last updated: 2026-12-09. Hashes and version labels from swan MCP `content_versions`.
Admission dates and report IDs from swan MCP `project_status` (check.finished_at / check.report_id).

## World

| | |
|---|---|
| ID | `software/wins33975-copperline-routed-harness` |
| Version | `1.3.0` |
| sha256 | `sha256:27da1a76d81b325a30917bd8ce0869e4b5f43019116fcc1ae3a00a86994134b3` |
| swan state | `draft` (`world_validate`: `ok: true`, `storable: true`, no issues) |
| Components (8) | `task-runner`, `model-router`, `provider`, `decision-traces`, `trace-lake`, `route-metrics`, `cost-cache-dash`, `alert-manager` |
| Local file | `interim/world/world.yaml` (local `id` is the bare `software/copperline-routed-harness`; swan adds the handle prefix) |

## Scenarios

### Scenario 1: `wins33975-warm-cache-switch-spike` v1.4.0

| | |
|---|---|
| Local version | `1.4.0` (`interim/world/scenarios/warm-cache-switch-spike/scenario.yaml`) |
| sha256 | `sha256:b9b632dfd77fd673ad696d755faf5172e78aa9f13696435d82d3a2ece5468e24` |
| Verdict | **ADMITTED** |
| Fix checks | `dashboard_consistent` (cost-cache-dash) |
| Report | `01a25a65-c60a-71e4-90cb-efcd84c2ba20` |
| Passed at | `2026-12-09T10:42:29.019219+00:00` (`project_status` check.finished_at) |

### Scenario 2: `wins33975-compaction-cache-blindspot` v1.0.0

| | |
|---|---|
| Local version | `1.0.0` (`interim/world/scenarios/compaction-cache-blindspot/scenario.yaml`) |
| sha256 | `sha256:e6ab85d5c233578a269c2cdd949773048b7dd04ef298c3c18f2915b33d810dbd` |
| Verdict | **ADMITTED** |
| Fix checks | `sink_commit_mode` (trace-lake, flush), `sink_lag_within` (trace-lake, 10 min) |
| Report | `01a25a00-fa16-735b-aea1-74eae8604811` |
| Passed at | `2026-12-09T08:52:48.191282+00:00` (`project_status` check.finished_at) |

### Scenario 3: `wins33975-ticket-injection-tier-drop` v1.0.3

| | |
|---|---|
| Local version | `1.0.3` (`interim/world/scenarios/ticket-injection-tier-drop/scenario.yaml`) |
| sha256 | `sha256:d93590ce021f227b1f361727a2f360a73fe40dba4261a09ad10842836ac44167` |
| Verdict | **ADMITTED** |
| Fix checks | `sink_commit_mode` (trace-lake, flush), `sink_lag_within` (trace-lake, 10 min) |
| Root | `commits-only-on-file-roll` on `trace-lake`. `sink-lost-iam-role` is close only. |
| Report | `01a25b3a-89d0-71fc-9c49-86446f5d6fdc` |
| Passed at | `2026-12-09T14:34:52.756564+00:00` (`project_status` check.finished_at) |

World stayed `1.3.0` when Scenario 3 was re-saved (`outcome: unchanged`). The two previously admitted scenarios were not re-saved.

## Project gate (project_status)

| | |
|---|---|
| `can_submit` | `true` |
| Checklist | 3 of 3 admitted; world compiles; 8 of 6 components; observability via cost-cache-dash, decision-traces |
| Submissions left | 2 |
| Due | `2026-12-09T20:00:00+00:00` |
