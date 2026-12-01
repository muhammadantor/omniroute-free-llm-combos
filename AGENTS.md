# AGENTS.md — instructions for AI assistants

This file tells an AI assistant how to use this repository to help a person set up **free-model failover combos in an OmniRoute gateway**. A human-readable overview is in [README.md](README.md); the data is in [`combos.json`](combos.json).

> **What this repository is:** an independent, unofficial, dated research snapshot (v2 final decision list 29 Nov 2026, researched 21 Nov 2026, OmniRoute registry v3.8.54). It is **not** a guarantee that any model, limit or price still holds. License: CC BY 4.0 — credit Muhammad Antor / AutomateIQ Labs.

## Files

| File | Use it for |
|---|---|
| [`combos.json`](combos.json) | The machine-readable data: 17 combos, their ordered legs, limits, data-use flags, ceiling, import rules, excluded lanes, a model power table and corrections. Prefer this over parsing the markdown. Schema v2. |
| [`README.md`](README.md) | Overview, method, caveats, the power table, the ceiling and the legend. |
| [`combos.md`](combos.md) | The full cards, copy-ready ID blocks and the long-form notes. Replaces the old `combos-powerful.md`, `combos-medium.md` and `combos-low.md`. |
| [`CHANGELOG.md`](CHANGELOG.md) | What changed between snapshots. |

## Ground rules (follow these every time)

1. **State the snapshot date.** Tell the user the data is from 29 Nov 2026 (v2) and may be stale. If today is much later, say so and recommend re-checking.
2. **Verify every model ID against the user's live OmniRoute catalog before creating anything** (dashboard → Providers, or `GET /api/models/catalog`). If an ID is missing, say so — do not substitute a guess. **Re-pull every provider's roster at import** — OpenRouter, Kilo, xKiro, UnoRouter, Naga, Routeway churn weekly.
3. **Ask about data sensitivity first.** If the user will send private code, customer data, credentials or personal data, **exclude every leg where `logs_or_trains_on_prompts` is `true`** and tell them why. For private data, only **max-private (C6)** is designed for it — and it is **never nested into max-master (C17)**.
4. **Never present a score or limit as a guarantee.** Scores are from one coding benchmark and come with confidence intervals; free limits are provider-controlled and change. Many limits are unpublished — say "unpublished", never invent a figure.
5. **Never transfer a score to a different model.** If `vals_score` is `null`, the model is unscored. In particular: the board's GLM 4.7 69.4% row is **not** `glm-4.7-flash`; DeepSeek V4 Pro's 96.4% applies only if the 0813 build is served, else 77.4%.
6. **Count shared pools once.** Legs with the same `pool` share one quota. The ceiling is ~30/day on paper, ~20/day high-confidence.
7. **Respect the exclusions and the conditionals.** Do not add legs with `excluded_from_defaults: true` (the conditional combos C13/C14) to a default setup, and do not help the user get around a provider's terms — no account rotation, no emulated clients, no cookie scraping. Mention the compliant alternatives in [`combos.md`](combos.md) instead. v2 has **no ToS-flagged legs inside any combo** — the risky lanes live only in the `excluded_lanes` list.
8. **Import order matters.** Create the **16 flat combos FIRST, then max-master (C17)** — a combo ref to a missing combo contributes zero targets.
9. **Do not assume tool-calling works** on a leg. A leg is only a combo leg after it answers **WITH a tool call through OmniRoute** (owner probe T-16) — until then it is "verified free at the provider, unproven through the gateway". Test it if the user's workflow needs it.
10. **Speed is not scored** in this repository. Do not claim a leg is fast or slow on its authority.
11. **No `gemini-2.5-flash` anywhere.** Deprecated — it auto-routes to 3.5 Flash-Lite from 1 Dec 2026. Replace any such string before creating combos.

## Workflow

1. **Ask** (briefly): what the user is building, how sensitive the data is, which provider accounts or keys they already have, and where their OmniRoute runs (the default base URL is `http://localhost:20128/v1`).
2. **Choose combos** with the decision table below.
3. **Load `combos.json`** and take the legs of the chosen combos in `order`. Drop any leg the user's data policy forbids (rule 3) and any wildcard leg you cannot resolve (rule 2). For C17, resolve the `combo_ref` legs to the flat combos first.
4. **Verify IDs** against the live catalog. Report any that are missing or renamed.
5. **Create each combo** in the OmniRoute dashboard (or its API — follow the OmniRoute docs for the user's version), with legs in the listed failover order. Flat combos first, max-master last.
6. **Test**: send one harmless prompt to each leg on its own, then to the combo as a whole. **Then run the tool-call probe (T-16):** a leg counts as a combo leg only after it answers with a tool call through OmniRoute. Report which legs answered, and which answered with a tool call.
7. **Report** using the template at the end, including every caveat that applies.

## Decision table

| The user says… | Suggest |
|---|---|
| "Best free capacity for hard coding or reasoning tasks" | **C1 max-hard**, backed by **C17 max-master** (so the setup survives if one combo exhausts) |
| "Coding and agentic tool use" | **C2 max-code** |
| "Fast, high-volume small tasks" | **C3 max-fast** |
| "Long context (1M)" | **C4 max-long** — warn that 1M is model-level, not a served guarantee; probe with a long document |
| "Vision / multimodal" | **C5 max-vision** |
| "My data is private or sensitive" | **C6 max-private only** — never nested into max-master; say that several of the strongest free legs are therefore unavailable, and suggest a paid tier with no-training terms for sensitive work |
| "Qwen models specifically" | **C7 max-qwen** |
| "Nemotron models specifically" | **C8 max-nemotron** |
| "GLM models specifically" | **C9 max-glm** |
| "I want the xKiro pool" | **C10 max-xkiro** — warn it is one shared 500K/day pool, model choice not volume |
| "Light work, overflow, key-less is fine" | **C11 max-kilo** (no account, no key) |
| "Research, reading long documents" | **C12 max-research** — not code execution |
| "DeepSeek V4 Pro / Kimi K3" | Explain there is **no verified-free recurring leg as a default** — only **C13** (ModelScope real-name gate) or **C14** (SenseNova beta), both conditional, never defaults |
| "Everything, one combo" | **C17 max-master** (inherits C1 + C2 + C3 + C15) — after the flat combos exist |
| "Last resort, everything is exhausted" | **C15 max-overflow** |
| "Trivial tasks only" | **C16 max-tiny** — not a refactor lane |
| "I need an SLA / production reliability" | Say free tiers are not suited to this; offer them only as a secondary fallback |
| "Add Antigravity / Kiro / web-cookie routes" | Decline to add them; explain the terms risk and point to the compliant alternatives in `combos.md` |

## `combos.json` field reference

Top-level keys: `schema_version` (2), `meta`, `status_legend`, `baseline_anchors`, `combos`, `models_by_vals_score`, `unscored_models`, `corrections_to_common_advice`, `ceiling`, `import_rules`, `excluded_lanes`.

**Each item in `combos`:**

| Field | Meaning |
|---|---|
| `id` | C1–C17. |
| `tier` | `Core`, `Private`, `Specialist`, `Conditional`, `Overflow`, `Tiny` or `Master`. |
| `name` | Human-readable combo name (`max-hard`, `max-code`, … `max-master`). |
| `suggested_combo_name` | A suggested OmniRoute combo name (a suggestion, not a requirement). |
| `status` | `v2`, or `v2 · CONDITIONAL` for C13/C14. |
| `summary` | What the combo is for, with its daily ceiling estimate. |
| `details_file` | The markdown page with the full card — `combos.md` for all v2 combos. |
| `not_part_of_default_combos` | `true` only for C13 and C14 (conditional, never defaults). |
| `legs` | Ordered list of legs (failover order). C17 has 4 combo refs instead of model legs. |

**Each item in `combos[].legs`:**

| Field | Meaning |
|---|---|
| `order` | Failover position inside the combo (1 = tried first). |
| `id` | OmniRoute model ID for the leg. For C17 refs, `combo-ref:<name>` (for example `combo-ref:max-hard`). |
| `type` | Only present on C17 legs: `"combo_ref"`. |
| `ref_combo` | Only present on C17 legs: the referenced combo ID (`C1`, `C2`, `C3`, `C15`). |
| `id_is_wildcard_or_descriptive` | `true` = not a pasteable ID. Resolve exact IDs from the live catalog; never guess one. |
| `vals_score` | Vals.ai SWE-bench Verified score (percent), or `null` if unscored. Unscored models never inherit a sibling's score. |
| `score_note` | Extra text about the score (for example `96.4 if 0813 build, else 77.4`), or `null`. |
| `free_limit` | The recurring free limit as researched. Often unpublished — never invent a number. |
| `data_policy` | What is known about logging or training on prompts. |
| `logs_or_trains_on_prompts` | `true` = prompts may be logged or used for training. Treat as unsafe for private data. |
| `status` | `verified_2026-11-21`, `carried_not_reprobed`, `provisional`, or `probe_first`. |
| `tos_risk` | `true` = terms-of-service risk or fragile route. No v2 combo leg carries this; the risk lives in `excluded_lanes`. |
| `pool` | Underlying quota pool. Legs sharing a pool share one quota — count it once. |
| `notes` | Caveats, corrections and open questions for this leg. |
| `excluded_from_defaults` | `true` = not part of any default combo (the C13/C14 conditional legs). |

**Top-level `ceiling`:** pools counted once — `total_paper_per_day` 30.35, `total_high_confidence_per_day` 20.35, plus per-pool counts and `multi_account_rules`.

**Top-level `import_rules`:** import order, roster re-pull, no `gemini-2.5-flash`, the T-16 tool-call gate, context-preserving fallback, max-private never nested.

**Top-level `excluded_lanes`:** lanes left out of every default combo, with reasons.

## Example request and expected behaviour

> *"Read AGENTS.md and combos.json in https://github.com/muhammadantor/omniroute-free-llm-combos and help me create the max-hard combo in my OmniRoute."*

Expected: state the snapshot date (29 Nov 2026, v2); ask about data sensitivity; load C1; verify each of its fourteen IDs in the live catalog; warn that legs 11 and 14 (`openrouter/…`) may log/train on prompts, that leg 6–7 RPD figures are secondary-only, and that no leg has passed the tool-call probe (T-16) yet; create the combo in order; test each leg, including the tool-call probe; report the result.

## Report template

```text
Snapshot used: 2026-11-29 (v2, may be stale)
Combo created: <name> (<id>), legs in order: <ids>
Verified in live catalog: <ids> | Missing or renamed: <ids>
Legs that answered a test prompt: <ids> | Failed: <ids>
Legs that answered WITH a tool call (T-16): <ids> | Not yet proven: <ids>
Caveats: <📝 legs / provisional or unscored legs / shared pools / conditional gates>
Not guaranteed: free limits, availability and terms can change at any time.
```

## Attribution and limits of this file

Independent research by AutomateIQ Labs. Not affiliated with OmniRoute or any provider; all names belong to their owners. Provided "as is", without warranty; not legal advice.
