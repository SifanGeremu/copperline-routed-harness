# ADMISSION

Last updated: 2026-12-09. Hashes, version labels, report IDs and times from swan MCP `project_status`
(`check.scenario_hash`, `check.report_id`, `check.finished_at`) after the Round 3 re-admission.

## World

| | |
|---|---|
| ID | `software/wins33975-copperline-routed-harness` |
| Version | `1.4.0` |
| sha256 | `sha256:e5c8ebfef1a1940d8490f19c82f88a1cdfc6fd7372353781ffe318f308ebf7ff` |
| Components (11) | `task-runner`, `model-router`, `provider`, `decision-traces`, `trace-lake`, `route-metrics`, `cost-cache-dash`, `alert-manager`, `pi-console`, `llm-gateway`, `ci-runner` |
| Added in 1.4.0 | `pi-console` (Pi 1.8.0 with the plugin), `llm-gateway` (provider keys, cache lifetime note), `ci-runner` (tests and the payments review gate). All three scenarios were moved to 1.4.0. |
| Local file | `interim/world/world.yaml` (local `id` is the bare `software/copperline-routed-harness`; swan adds the handle prefix) |

## Scenarios

### Scenario 1: `wins33975-warm-cache-switch-spike` v1.5.0

| | |
|---|---|
| Local version | `1.5.0` (`interim/world/scenarios/warm-cache-switch-spike/scenario.yaml`) |
| sha256 | `sha256:be5f570422c648d0fb4909e57f3b9acd81d7c684274495b029ffde9f26dde253` |
| Verdict | **ADMITTED** |
| Fix checks | `dashboard_consistent` (cost-cache-dash) |
| Report | `01a25b7f-737b-730c-91d0-132d51b6632e` |
| Passed at | `2026-12-09T15:50:09.356202+00:00` |

### Scenario 2: `wins33975-compaction-cache-blindspot` v1.1.0

| | |
|---|---|
| Local version | `1.1.0` (`interim/world/scenarios/compaction-cache-blindspot/scenario.yaml`) |
| sha256 | `sha256:7b36b9a7c4b42db8ba2c9d9b230a459cdd60772afc7e695d86924919e8ed129e` |
| Verdict | **ADMITTED** |
| Fix checks | `sink_commit_mode` (trace-lake, flush), `sink_lag_within` (trace-lake, 10 min) |
| Report | `01a25b7f-7d28-746e-80b2-f131b4797f58` |
| Passed at | `2026-12-09T15:50:11.808258+00:00` |

### Scenario 3: `wins33975-ticket-injection-tier-drop` v1.1.1

| | |
|---|---|
| Local version | `1.1.1` (`interim/world/scenarios/ticket-injection-tier-drop/scenario.yaml`) |
| sha256 | `sha256:7604c1b9ab9c43dbe63f2b6f8c20ce9350957efdd99ae060ccf1b48444b92d81` |
| Verdict | **ADMITTED** |
| Root | `policy_field_renamed` on `model-router` (inside the plugin's own domain) |
| Fix checks | `component_state` (model-router, `derive.floor` equals 3) |
| Report | `01a25b86-1353-7403-b522-d9736e27fa37` |
| Passed at | `2026-12-09T15:57:23.163548+00:00` |

The first save of the ticket scenario (v1.1.0) failed admission: its fix check read `state.plugin_field`, which the
healthy world does not show (`noop_no_drift`, `baselines_fail`, `browser_headless_match`, `leakage`). Version 1.1.1
reads `derive.floor`, which is 3 when healthy, 0 while the fault is active and 3 after the fix. Only passed checks count.

## Project gate (project_status)

| | |
|---|---|
| `can_submit` | `true` |
| Checklist | 3 of 3 admitted; world compiles; 11 of 6 components; observability via cost-cache-dash, decision-traces |
| Submissions left | 2 |
| Due | `2026-12-09T20:00:00+00:00` |
