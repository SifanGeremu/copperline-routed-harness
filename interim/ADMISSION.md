# ADMISSION

Last updated: 2026-12-09. Hashes below are from swan MCP `content_versions`.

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

### Scenario 2: `wins33975-compaction-cache-blindspot` v1.0.0

| | |
|---|---|
| sha256 | `sha256:e6ab85d5c233578a269c2cdd949773048b7dd04ef298c3c18f2915b33d810dbd` |
| Verdict | **ADMITTED** (as reported by the team) |
| Fix checks | `sink_commit_mode` (trace-lake, flush), `sink_lag_within` (trace-lake, 10 min) |

ADMITTED, as shown on the Sim Hours project page (world v1.3.0).

Date passed: TODO (fill from page)

### Scenario 1: `wins33975-warm-cache-switch-spike`

| | |
|---|---|
| Verdict | **PENDING (queued)** |
| Fix checks | `dashboard_consistent` (cost-cache-dash) |

Verdict as shown by Sim Hours:

```
PENDING QUEUE
```

### Scenario 3: `wins33975-ticket-injection-tier-drop` v1.0.0

| | |
|---|---|
| sha256 | `sha256:d45e847e58bb6e89fe90723d70cf4984378221d0788060d03ef3d41a32edc815` |
| Verdict | **PENDING (queued)** |
| Fix checks | `sink_writing`, `sink_accepting_all` (both on trace-lake) |

Verdict as shown by Sim Hours:

```
PENDING QUEUE
```

## Rule while queued

Do not edit or re-save any world or scenario YAML until Scenarios 1 and 3 have verdicts.
