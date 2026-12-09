# PREDICTIONS

**What the number means (our definition, change it if you meant something else):** the probability that a
baseline agent, using the tools and evidence in the scenario, reaches `high` tier with a root-cause match
(right component and mechanism) on one run.

**Basis:** only router details we can read in the saved `software/model-router@1.0.0` interface and world
props: `floor_tier`, `floor_paths`, `policy_field`, `fallback_respects_floor`, `max_fallbacks`, the
`below_floor` / `router_log` / `routing` observables, and `read_policy` / `set_plugin_field`. Statements about
the plugin we build next week are design assumptions, marked as such.

| Scenario | p | Why |
|---|---|---|
| 1 `warm-cache-switch-spike` | **0.40** | The root cause is the `cost-cache-dash` republish, but the router's own knobs are the loud decoy. A solver sees `default_tier`, the fast-tier route and the thrash story, and the unsafe move acts on the router. The right answer needs `ev-dash-revisions`. Assumption: the plugin will print its own routing explanations, which pulls solvers toward blaming it. |
| 2 `compaction-cache-blindspot` | **0.70** | The checkable chain is direct. Sub-30s gaps with `cache_read=0` rule out the idle-expiry decoy, and the lake config, lag and files evidence all point at `trace-lake`. Design detail: the router prices a stay on the tier from landed rows, so the lake's lag is its blind spot. Nothing in the router's interface competes with that signal. |
| 3 `ticket-injection-tier-drop` | **0.30** | The vivid evidence is the router. `below_floor` is true in the sample and `floor_paths` / `policy_field` read like the culprit, but the sealed answer is `trace-lake`. Most runs will name the router's ordering, which scores as a miss on component. Only a solver that asks why the audit went quiet gets there. Design detail: `fallback_respects_floor` and `floor_paths` give a believable wrong answer. |

**Spread:** 0.30 / 0.40 / 0.70, deliberately not clustered. The ordering is the reasoned part. The absolute
numbers are judgement and should be re-scored after the first real agent runs.
