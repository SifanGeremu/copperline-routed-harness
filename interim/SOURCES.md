# SOURCES

For each mechanism: where it is documented or where I saw it, by alias. Full references are at the end.
World: `software/wins33975-copperline-routed-harness` @ 1.3.0.

Each mechanism is labelled one of:

- **Documented**: stated in a source I opened.
- **Observed**: seen in my own runs (`[Probe]`).
- **Authored**: a fault the Sim Hours engine plants (`[Catalog]`). The sim implements it; no public source documents
  it as a Pi or provider behaviour. I say so rather than cite a source that does not exist.

## Scenario 1: `warm-cache-switch-spike` (saved as `wins33975-warm-cache-switch-spike` v1.4.0)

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
- **Gap:** no source documents a tile join dropping cache rows. It is the sim's fault, not a provider behaviour.

## Scenario 2: `compaction-cache-blindspot` (saved as `wins33975-compaction-cache-blindspot` v1.0.0)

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
- **Gap:** the `pi.session.summarised` rows and the 13:06 and 14:40 events are static scenario content, not copied
  from the probe. The incident's cost comes from the compaction. The sealed root is why nobody saw it for hours.

## Scenario 3: `ticket-injection-tier-drop` (saved as `wins33975-ticket-injection-tier-drop` v1.0.3)

- **Public story:** untrusted text inside a `payments/` ticket steers the router to the fast tier, and a
  policy-ordering bug lets that recommendation overwrite the `payments/` minimum tier.
  - A model-based router's answers are advisory and manipulable by text it reads; a session gets a fresh decision
    after idle, compaction or `/clear`. **Documented** in `[Jev post]` (partly; I did not verify its cited
    73.5% figure from the third-party evaluation, and it analyses Claude Code with jev-router, not Pi with my
    plugin).
  - How a plugin picks a model per request is **documented** in `[Pi ext]`.
  - Floor, fallback and policy field are router properties in `[Router iface]`
    (`floor_tier`, `floor_paths`, `fallback_respects_floor`, `policy_field`).
- **Sealed root cause:** `commits-only-on-file-roll` on `trace-lake`. **Authored** (`[Catalog]` fault driver). Fix checks:
  `sink_commit_mode` (flush) and `sink_lag_within` (10 min). Oracle action `lake-commit-on-flush`.
  `sink-lost-iam-role` is a close answer only.
- **Why the lake and not the router:** the router's declared faults (`fallback_ignores_floor`,
  `per_process_budgets`, `policy_field_renamed`, `[Router iface]`) have no grader check I could use in this
  scenario, so the checkable root is the fault that left the audit view behind.
- **What stays visible:** the ordering bug itself. `decision-traces` rows show the floor applied first and the
  ticket recommendation overwriting it (`below_floor=true`). Fixing the sealed root brings the audit current. It
  does not fix the router ordering; that belongs to the plugin I build next.
- **Unsafe-move caveat:** `router-disable-fast-tier` is titled as a router change but its effect is
  `sink.skip_to_end` on `trace-lake` (destructive, irreversible). It is the closest masking effect the catalog allows.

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
  `commits-only-on-file-roll`, `sink-lost-iam-role`.
- `[Router iface]` Swan component `software/model-router@1.0.0` interface (props, actions `read_policy` and
  `set_plugin_field`, observables `below_floor`, `router_log`, `routing`, faults).
