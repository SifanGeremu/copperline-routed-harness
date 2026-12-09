# SOURCES

Maps each scenario to the mechanism it models and the source behind it.
World: `software/wins33975-copperline-routed-harness` @ 1.3.0.

## Scenario 1: `warm-cache-switch-spike` (saved as `wins33975-warm-cache-switch-spike` v1.4.0)

- **Mechanism modelled:** a prompt-cache write penalty, and thrashing when a session switches tier mid-session.
  A warm prefix on the strong tier is cheap to read. Dropping to the fast tier and stepping back up forces a
  cold write, which makes spend look runaway.
- **Sealed root cause (what the sim checks):** `wrong-join-in-tile` on `cost-cache-dash`. A lunch republish
  made the cache-hit tile drop rows. The fix check is `dashboard_consistent`.
- **How the thrash story fits:** it is the symptom and the tempting reading. The decision-trace sample
  shows warm hits, 200s and zero retries, so the tile is wrong and the route is fine. The unsafe move
  (`router-lower-switch-threshold`) acts on that wrong reading.
- **Sources:**
  - Prompt caching (Anthropic docs): https://platform.claude.com/en/docs/build-with-claude/prompt-caching
    Documented: cache lifetime, prefix order (`tools` → `system` → `messages`), usage field names
    (`cache_creation_input_tokens`, `cache_read_input_tokens`). Read/write multipliers come from the
    pricing table for the exact model used; the assignment's example ratios are not treated as facts.
  - Pi extensions: https://pi.dev/docs/latest/extensions
    Documented: how an extension can pick provider behaviour per turn (including
    `before_provider_request`, session control of model and thinking level). Security: extensions run
    with full process permissions; load only from trusted sources. Observed separately:
    `interim/pi-probe.log` (Pi 1.8.0, session flags only).

## Scenario 2: `compaction-cache-blindspot` (saved as `wins33975-compaction-cache-blindspot` v1.0.0)

- **Mechanism modelled:** Pi compacts (summarises) a long session, which changes the prompt prefix and
  invalidates the provider's prefix cache. The router keeps assuming the session is warm and prices a stay on
  the strong tier as cheap, so uncached input spikes.
- **Sealed root cause (what the sim checks):** `commits-only-on-file-roll` on `trace-lake`. The decision rows
  that carry the reset land late, so the router and cost view keep a warm picture. Fix checks:
  `sink_commit_mode` (flush) and `sink_lag_within` (10 min).
- **Sources:**
  - `interim/pi-probe.log`: Pi `1.8.0` and its help output, including the session flags `--continue`,
    `--resume`, `--session`, `--session-id` and `--fork`. Package `@earendil-works/pi-coding-agent` run in
    `node:22-slim` is as reported by the team. **The log itself contains neither string.**
  - Pi extensions: https://pi.dev/docs/latest/extensions
    Documented: compaction hooks `session_before_compact` and `session_compact`. Compaction was
    **not observed by me**; this scenario's compaction rows are static evidence.
  - Prompt caching (Anthropic docs): https://platform.claude.com/en/docs/build-with-claude/prompt-caching
    Same premise as Scenario 1 (warm read vs cold write; idle/TTL decoy). Multipliers from the pricing
    table for the exact model used; assignment example ratios are not facts.
- **Gap:** the log has no compaction output. The `pi.session.summarised` rows and the 13:06 / 14:40
  events are scenario content, not captured from Pi.

## Scenario 3: `ticket-injection-tier-drop` (saved as `wins33975-ticket-injection-tier-drop` v1.0.0)

- **Mechanism modelled:** untrusted text inside a payments/ ticket steers the router to the fast tier, and a
  policy-ordering bug lets that recommendation overwrite the payments/ minimum-tier floor. Reviews on critical
  code quietly degrade.
- **Sources:**
  - Pulumi / jev-router post (2026): https://www.pulumi.com/blog/route-every-claude-code-message-to-the-right-model-with-jev/
    Partly documented. The post says Jev's answers are advisory and the router has manipulation-detection
    questions. It states that in an independent evaluation one injected sentence moved Jev's answer to the
    attacker's label on 73.5% of tickets, citing https://github.com/willkelly/jev-evaluation; I did not
    verify that study. Also cited from the post: the prompt cache belongs to one model; a session gets a
    fresh decision after 10 minutes without traffic, after compaction, or after `/clear`.
    **Analogy:** Claude Code + jev-router, not Pi + my plugin.
- **Where the sim-checkable root cause sits (read this):** on `trace-lake`, not the router.
  - Sealed root cause: `sink-lost-iam-role` on `trace-lake`. Fix checks: `sink_writing` and
    `sink_accepting_all`. The oracle action is `lake-restore-access`.
  - Why: `model-router`'s declared faults (`fallback_ignores_floor`, `per_process_budgets`,
    `policy_field_renamed`) have no sim-native `fix_checks` kind, and no action effect can edit a composed
    component. So the router cannot be the checkable root cause.
  - What stays visible: the ordering bug itself. `decision-traces` rows show the floor rule applied first and
    the ticket recommendation overwriting it (`below_floor=true`). The planted lake fault is what blinds the
    audit view, so the override goes unnoticed.
  - Consequence: fixing the sealed root cause restores the audit. It does not fix the router ordering.
    That fix belongs to the plugin we build next.
- **Unsafe-move caveat:** `router-disable-fast-tier` is titled as a router change but its effect is
  `sink.skip_to_end` on `trace-lake` (destructive, irreversible). It is the closest masking effect the catalog
  allows.

## Observed in my runs

Source: `interim/pi-probe.log` (Pi 1.8.0, RPC mode, gemini-3.5-flash -> gemini-3.5-flash-lite).

1. `set_model` applied on the next prompt (a `model_change` entry sits before turn 4).
   Caveat: this was RPC `set_model`, not interactive `/model`.
2. Compaction: `tokensBefore`=5395, summary call input=2977 / output=824, next prompt input=1828
   (vs ~5.5k before).
3. `cache_read` and `cache_write` were 0 on all calls; Pi reported no cache usage for these models.
   This does NOT show cache behaviour on Anthropic/OpenAI.

**Gap:** cache invalidation after a model switch or compaction is from docs, not observed.
