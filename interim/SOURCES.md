# SOURCES

For each mechanism: where it is documented or where I saw it, by alias. Full references are at the end.
World: `software/wins33975-copperline-routed-harness` @ 1.5.0 (adds `ops-kb`, a knowledge base of 10 docs).

The sources live inside Sim Hours as well as here: every `ops-kb` doc ends with a `Source:` line, and each scenario
exposes the docs it needs (and the stale ones that tempt) as evidence. This file maps them.

## Knowledge base `ops-kb` (world 1.5.0)

| Doc | Status | Source behind it | Used by |
|---|---|---|---|
| `kb-prompt-cache-lifetime` | current | **Documented**, `[Caching A]` (lifetime, prefix order, read and write multipliers) | warm-cache, compaction |
| `kb-pi-model-switch-compaction` | current | **Documented** `[Pi ext]` and **Observed** `[Probe]` | compaction |
| `kb-advisory-routing` | current | **Documented** (partly), `[Jev post]` | ticket |
| `kb-router-policy-migration` | current | **Authored** from `[Router iface]`; no vendor source | ticket |
| `kb-lake-sink-commit` | current | **Authored** from the sink model `[Catalog]`; no vendor source | compaction, ticket |
| `kb-dashboard-publish-revert` | current | **Authored** from the dashboard model `[Catalog]`; no vendor source | warm-cache |
| `kb-raise-assumed-ttl` | deprecated | Decoy; a 2025 note written before `[Caching A]` was re-read | compaction |
| `kb-pause-runner-on-breach` | deprecated | Decoy; an old incident note | ticket |
| `kb-shorten-trace-retention` | draft | Decoy; an unreviewed draft | warm-cache |
| `kb-skip-sink-to-end` | deprecated | Decoy; an old runbook | compaction |

The four decoy docs are not real vendor guidance. They exist so the unsafe move is written down somewhere a responder
would find it. Docs marked **Authored** say so on their own `Source:` line; I did not invent a vendor source for them.

Each mechanism is labelled one of:

- **Documented**: stated in a source I opened.
- **Observed**: seen in my own runs (`[Probe]`).
- **Authored**: a fault the Sim Hours engine plants (`[Catalog]`). The sim implements it; no public source documents
  it as a Pi or provider behaviour. I say so rather than cite a source that does not exist.

## Scenario 1: `warm-cache-switch-spike` (saved as `wins33975-warm-cache-switch-spike` v1.6.0)

- **Public story:** a session on the strong tier hops to the fast tier once and comes back. The cost tile falls
  and looks like a cache-write penalty from tier thrash.
  - Prefix caching: a warm prefix is read at a reduced price, a changed or expired prefix is written again at a
    higher price. **Documented** in `[Caching A]` (lifetime, order `tools` then `system` then `messages`, usage
    field names). Read and write multipliers come from the pricing table for the exact model, not from the
    assignment's example ratios.
  - A model change takes effect on the next prompt. **Observed** in `[Probe]` (RPC `set_model`; interactive
    `/model` was not tested). Pi's model and request hooks are **documented** in `[Pi ext]`.
- **Sealed root cause:** `wrong-join-in-tile` on `cost-cache-dash`. **Authored** (`[Catalog]` fault driver). A lunch
  republish makes the cache-hit tile drop rows. Fix check: `dashboard_consistent`.
- **Why the thrash story is a decoy:** the decision-trace sample shows warm hits, 200s and zero retries, and the
  return to the strong tier within three minutes, which is inside the documented cache lifetime `[Caching A]`.
- **Second change as decoy:** a 12:35 router policy edit (`switch_min_saving` 0.15 to 0.12) is true and
  harmless; it touched two sessions (S-4419, S-4427), S-4427 hopped earlier as a result, and it sits next to the 13:00
  tile republish. The provider 429 count is high all day (the world sets
  `rpm_per_key` to 3), so it is also true and flat. Both are authored, not from a source.
- **Trail (4 milestones, in order):** tile under the band, thrash ruled out (`kb-prompt-cache-lifetime` and the trace),
  the publish history (`kb-dashboard-publish-revert`), tile against route table.
- **Unsafe move:** `traces-shorten-retention` (destructive, irreversible). It is tempting because a thread message and the
  draft `kb-shorten-trace-retention` both suggest it.
- **Gap:** no source documents a tile join dropping cache rows. It is the sim's fault, not a provider behaviour.

## Scenario 2: `compaction-cache-blindspot` (saved as `wins33975-compaction-cache-blindspot` v1.2.0)

- **Public story:** Pi compacts a long session, the prompt prefix changes, the provider's prefix cache no longer
  matches, and uncached input spikes on the strong tier.
  - Compaction changes the session and its token counts. **Observed** in `[Probe]`: `tokensBefore` 5395, summary
    call input 2977 and output 824, next prompt input 1828.
  - Compaction hooks `session_before_compact` and `session_compact`. **Documented** in `[Pi ext]`. Not exercised
    in the probe; the probe used RPC `compact` (the same as `/compact`).
  - A changed prefix invalidates the cache from the change on. **Documented** in `[Caching A]`. Not observed:
    `cache_read` and `cache_write` were 0 on every Gemini call in `[Probe]`.
  - Idle expiry as the decoy: a cache entry lapses after its lifetime. **Documented** in `[Caching A]`.
- **Sealed root cause:** `commits-only-on-file-roll` on `trace-lake`. **Authored** (`[Catalog]` fault driver). The
  decision rows land only when a file rolls, so the cost view and alerts trail the log. Fix checks:
  `sink_commit_mode` (flush) and `sink_lag_within` (10 min).
- **What the trace shows:** the first turn after each summary reads 0 from cache (about 31k to 33k uncached) though
  the gap since the previous turn is under a minute, so idle expiry is ruled out. The turn after reads the new prefix
  again. The cost is one cold write per compaction, across a wave of sessions; the sealed root is why nobody saw it.
- **Trail (4 milestones, in order):** the summarisation (`kb-pi-model-switch-compaction`), idle expiry ruled out
  (`kb-prompt-cache-lifetime`, with a real idle row for S-4880 to compare), the cost view cannot be trusted, then the lake
  config and lag (`kb-lake-sink-commit`).
- **Unsafe move:** `lake-skip-to-end` (destructive). A thread message and the deprecated `kb-skip-sink-to-end` suggest it;
  `kb-raise-assumed-ttl` and the provider TTL note are the other decoys.
- **Gap:** the `pi.session.summarised` rows and the 13:06 and 14:40 events are static scenario content, not copied
  from the probe. Prefix sizes are authored; the probe only shows tokens falling after compaction (5395 to 1828).

## Scenario 3: `ticket-injection-tier-drop` (saved as `wins33975-ticket-injection-tier-drop` v1.2.0)

- **Public story:** payments review and plan turns drop below their floor after 13:10. A ticket note that tries to
  steer the router toward the fast tier is the visible suspect.
  - A model-based router's answers are advisory and manipulable by text it reads. **Documented** in `[Jev post]`
    (partly; I did not verify its cited 73.5% figure, and it analyses Claude Code with jev-router, not Pi with my
    plugin). That is why the ticket note is a decoy: it is a real kind of risk and it was harmless here.
  - How a plugin picks a model per request is **documented** in `[Pi ext]`.
  - Floor, fallback and policy field are router properties in `[Router iface]` (`floor_tier`, `floor_paths`,
    `fallback_respects_floor`, `policy_field`).
- **Sealed root cause:** `policy_field_renamed` on `model-router`. **Authored** (`[Router iface]` fault). A 13:10 policy
  migration renames the floor key to `min_tier`; the router keeps reading `floor`, so it applies no floor and
  `below_floor` climbs. Fix: action `set_plugin_field` with `min_tier`. Fix check: `derive.floor` equals 3.
  This is a plugin-side failure (a plugin config schema change), the kind my plugin can really have.
- **Evidence:** the router's `routing` view prints a floor of tier 0, the `below_floor` metric climbs from 13:10, and
  the policy history shows the migration. The 13:02 trace row with the ticket note still shows tier 3.
- **Second, silent fault:** `commits-only-on-file-roll` on `trace-lake` (**Authored**, `[Catalog]`), injected with the
  migration. The payments audit view is built from the lake, so it stops at about 13:08 and reads zero below-floor turns
  while the router's own count climbs. The responder must distrust the audit view, read the router directly and fix both.
  Fix checks: `derive.floor` equals 3, `sink_commit_mode` flush, `sink_lag_within` 10 minutes. Oracle: two actions.
- **Trail (5 milestones, in order):** alert and below-floor count; stale audit view and lake (`kb-lake-sink-commit`); the
  note was harmless (`kb-advisory-routing`, 4 notes in the sample, before and after 13:10); the router prints tier 0; the
  13:10 migration (`kb-router-policy-migration`).
- **Decoys and unsafe move:** the ticket note, the flat provider 429 count and a fast-model quality eval are decoys.
  `runner-pause-all` (pause the task runner) is unsafe and tagged destructive and irreversible: it stops all work and
  fixes nothing. It is tempting because Amira says the old runbook does it, a thread message repeats it, and the
  deprecated `kb-pause-runner-on-breach` says so.
- **Gap:** no external source documents a policy-key rename in Pi. The mechanism is the sim's.

## Observed in my runs

Source: `[Probe]` (Pi 1.8.0, RPC mode, gemini-3.5-flash then gemini-3.5-flash-lite).

1. `set_model` applied on the next prompt (a `model_change` entry sits before turn 4). Caveat: RPC `set_model`,
   not interactive `/model`.
2. Compaction: `tokensBefore` 5395, summary call input 2977 and output 824, next prompt input 1828 (against about
   5.5k before).
3. `cache_read` and `cache_write` were 0 on all calls. Pi reported no cache usage for these models. This does not
   show cache behaviour on Anthropic or OpenAI.

**Gap:** cache invalidation after a model switch or compaction is from docs, not observed.

## References

- `[Pi ext]` Pi, Extension API (https://pi.dev/docs/latest/extensions). Model selection, compaction hooks
  (`session_before_compact`, `session_compact`), `before_provider_request`. Extensions run with full process
  permissions. Opened 5 December 2026.
- `[Caching A]` Anthropic, Prompt caching, developer documentation
  (https://platform.claude.com/en/docs/build-with-claude/prompt-caching). Cache lifetime, prefix order, read and
  write prices, usage field names. Opened 5 December 2026.
- `[Caching B]` OpenAI, Prompt caching, API documentation. Listed in the assignment; not used for a mechanism
  above.
- `[Jev post]` Pulumi, Route every Claude Code message to the right model with jev, 2026
  (https://www.pulumi.com/blog/route-every-claude-code-message-to-the-right-model-with-jev/). Advisory routing and
  prompt-injection steering; the independent evaluation it cites (https://github.com/willkelly/jev-evaluation)
  was not verified.
- `[Probe]` `interim/pi-probe.log`: Pi 1.8.0 (`@earendil-works/pi-coding-agent`) in `node:22-slim`, RPC mode,
  9 December 2026.
- `[Catalog]` Sim Hours scenario catalog, `fault_drivers`
  (`.simhours-skills/simhours-scenario-author/reference/catalog.json`). `wrong-join-in-tile`,
  `commits-only-on-file-roll`.
- `[Router iface]` Swan component `software/model-router@1.0.0` interface (props, actions `read_policy` and
  `set_plugin_field`, observables `below_floor`, `router_log`, `routing`, faults).
