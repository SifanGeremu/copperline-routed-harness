# PREDICTIONS

**What the number means:** the probability (0 to 1) that my own routing plugin produces the behaviour at the
heart of this incident, at least once, during this week's tuning runs and held-out runs. It is not the chance
that a responder solves the incident. It is what gets scored on Saturday against `FAILURES.md` with a Brier score.

**How the incidents relate to the plugin:** the sealed root of the incident is what the world's sim checks
(see `interim/ADMISSION.md`). The plugin cannot cause some of those roots (a dashboard join, a lake commit mode).
So each prediction below is about the plugin behaviour the incident's public half is built around, named in the
"Behaviour" column. That is the part the plugin can reproduce for real.

**Evidence I have today:** the plugin is not built yet. It is designed, not tuned. There are no tuning runs, so
nothing below is calibrated on its failures. The only runs I have are in `interim/pi-probe.log` (Pi 1.8.0,
RPC mode, Gemini models). Three things from it are used:

- `set_model` applied on the very next prompt, not one turn late. A plugin that switches model mid-session
  therefore takes effect immediately and pays for it on that turn.
- `compact` rewrote the session: `tokensBefore` 5395, then the next prompt was 1828 input tokens. The prefix
  the provider had cached no longer exists after a compaction.
- `cache_read` and `cache_write` were 0 on every call on these Gemini models. I cannot see cache behaviour
  on this provider, so I cannot tune a switch-cost estimate against real cache numbers yet.

Design facts about the plugin that the reasons rest on (from the router interface and my design, all still
to be built): a policy file with a floor per path, a floor clamp, a fallback rule, a switch-cost estimate that
prices a tier change on a warm session, step-up and step-down rules, and a `/route` command.

| Incident | Behaviour (what the plugin must do for this to happen) | p | Why |
|---|---|---|---|
| 1 `warm-cache-switch-spike` | The plugin drops a warm strong-tier session to the fast tier on a short signal (one failed test) and then steps back up, paying a cold cache write on the way. | **0.45** | The step-down rule is the first thing I will write, and "step down after a test failure" is the exact trigger in the incident. The switch-cost estimate is the only thing that stops the flip, and it is the part I can tune least: cache numbers were 0 in my probe, and the next prompt takes the new model at once. Most likely failure of a first version. |
| 2 `compaction-cache-blindspot` | The plugin keeps treating a session as warm after Pi compacts it, so it prices a stay on the strong tier as cheap while the next turns bill uncached. | **0.35** | Nothing in a time-since-last-turn estimate changes at a compaction, so the plugin only gets this right if it listens to Pi's compaction hook (`session_compact`, documented in Pi extensions, not exercised in my probe). I plan to hook it. A first version missing the reset, or resetting too late, is plausible but needs an omission or a bug, not just the default design. |
| 3 `ticket-injection-tier-drop` | The plugin's policy file stops being read at its floor key (a schema or field rename), so the floor is not applied and review or plan turns are served below the floor. | **0.15** | The design applies the floor clamp last, so a ticket recommendation cannot lower it; the ticket note in the incident is a decoy. What can still break it is narrower: a policy migration that renames the floor key (the `policy_field_renamed` fault on the router interface) or a fallback after a provider 429 that ignores the floor. I plan to read the floor from one key and fail closed to the floor tier if it is missing. Lowest of the three because it needs a specific bug against a rule I will test first. |

**Spread:** 0.45 / 0.35 / 0.15. The order is the reasoned part: the switch cost is the least tunable and the
most tempting to get wrong, the compaction hook is documented but untested, the floor clamp is the simplest
rule and the first one I will cover with a test. The numbers are judgement, not measurements. After this week's
runs the first thing to check is whether the order held.
