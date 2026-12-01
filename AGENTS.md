# AGENTS.md — instructions for AI assistants

This file tells an AI assistant how to use this repository to help a person set up **free-model failover combos in an OmniRoute gateway**. A human-readable overview is in [README.md](README.md); the data is in [`combos.json`](combos.json).

> **What this repository is:** an independent, unofficial, dated research snapshot (researched 21 Nov 2026, OmniRoute registry v3.8.54). It is **not** a guarantee that any model, limit or price still holds. License: CC BY 4.0 — credit Muhammad Antor / AutomateIQ Labs.

## Files

| File | Use it for |
|---|---|
| [`combos.json`](combos.json) | The machine-readable data: 12 combos, their ordered legs, limits, data-use flags, a model power table and corrections. Prefer this over parsing the markdown. |
| [`README.md`](README.md) | Overview, method, caveats, the power table and the legend. |
| [`combos-powerful.md`](combos-powerful.md), [`combos-medium.md`](combos-medium.md), [`combos-low.md`](combos-low.md) | The full cards, copy-ready ID blocks and the long-form notes. |
| [`CHANGELOG.md`](CHANGELOG.md) | What changed between snapshots. |

## Ground rules (follow these every time)

1. **State the snapshot date.** Tell the user the data is from 21 Nov 2026 and may be stale. If today is much later, say so and recommend re-checking.
2. **Verify every model ID against the user's live OmniRoute catalog before creating anything** (dashboard → Providers, or `GET /api/models/catalog`). If an ID is missing, say so — do not substitute a guess.
3. **Ask about data sensitivity first.** If the user will send private code, customer data, credentials or personal data, **exclude every leg where `logs_or_trains_on_prompts` is `true`** and tell them why.
4. **Never present a score or limit as a guarantee.** Scores are from one coding benchmark and come with confidence intervals; free limits are provider-controlled and change. Many limits are unpublished — say "unpublished", never invent a figure.
5. **Never transfer a score to a different model.** If `vals_score` is `null`, the model is unscored.
6. **Count shared pools once.** Legs with the same `pool` share one quota.
7. **Respect the exclusions.** Do not add legs with `excluded_from_defaults: true` (the L4 lane) to a combo, and do not help the user get around a provider's terms — no account rotation, no emulated clients, no cookie scraping. Mention the compliant alternatives in [`combos-low.md`](combos-low.md) instead.
8. **Flag `tos_risk`.** OpenCode Zen (`oc/`) legs are usable but ToS-flagged and fragile. Offer a setup without them if the user wants a strictly clean one.
9. **Do not assume tool-calling works** on a leg. Per-provider tool-calling support is largely unverified; test it if the user's workflow needs it.
10. **Speed is not scored** in this repository. Do not claim a leg is fast or slow on its authority.

## Workflow

1. **Ask** (briefly): what the user is building, how sensitive the data is, which provider accounts or keys they already have, and where their OmniRoute runs (the default base URL is `http://localhost:20128/v1`).
2. **Choose combos** with the decision table below.
3. **Load `combos.json`** and take the legs of the chosen combos in `order`. Drop any leg the user's data policy forbids (rule 3) and any wildcard leg you cannot resolve (rule 2).
4. **Verify IDs** against the live catalog. Report any that are missing or renamed.
5. **Create each combo** in the OmniRoute dashboard (or its API — follow the OmniRoute docs for the user's version), with legs in the listed failover order.
6. **Test**: send one harmless prompt to each leg on its own, then to the combo as a whole. Report which legs answered.
7. **Report** using the template at the end, including every caveat that applies.

## Decision table

| The user says… | Suggest |
|---|---|
| "Best free capacity for hard coding or reasoning tasks" | **P1**, backed by **P4** (so the setup survives if Logfare or Qoder tighten) |
| "I don't want to depend on Logfare or Qoder" | **P4** |
| "Everyday tasks, keep the strong models for later" | **M1**, **M2** |
| "Light work, overflow, key-less is fine" | **L1**, **L2** |
| "My data is private or sensitive" | Only legs with `logs_or_trains_on_prompts: false`; say that several of the strongest free legs are therefore unavailable, and suggest a paid tier with no-training terms for sensitive work |
| "I need an SLA / production reliability" | Say free tiers are not suited to this; offer them only as a secondary fallback |
| "Add Antigravity / Kiro / web-cookie routes" | Decline to add them; explain the terms risk and point to the compliant alternatives in `combos-low.md` |

## `combos.json` field reference

Top-level keys: `schema_version`, `meta`, `status_legend`, `baseline_anchors`, `combos`, `models_by_vals_score`, `unscored_models`, `corrections_to_common_advice`.

**Each item in `combos`:**

| Field | Meaning |
|---|---|
| `id` | P1–P4 (Powerful), M1–M4 (Medium), L1–L4 (Low). |
| `tier` | `Powerful`, `Medium` or `Low`. |
| `name` | Human-readable combo name. |
| `suggested_combo_name` | A suggested OmniRoute combo name (a suggestion, not a requirement). |
| `status` | `new`, `carried`, `corrected`, or a mix. |
| `summary` | What the combo is for. |
| `details_file` | The markdown page with the full card. |
| `not_part_of_default_combos` | `true` only for L4. |
| `legs` | Ordered list of legs (failover order). |

**Each item in `combos[].legs`:**

| Field | Meaning |
|---|---|
| `order` | Failover position inside the combo (1 = tried first). |
| `id` | OmniRoute model ID for the leg. Some IDs are wildcards or descriptions (see the next field). |
| `id_is_wildcard_or_descriptive` | `true` = not a pasteable ID (for example `openrouter/*:free`). Resolve exact IDs from the live catalog; never guess one. |
| `vals_score` | Vals.ai SWE-bench Verified score (percent), or `null` if unscored. Unscored models never inherit a sibling's score. |
| `score_note` | Extra text about the score (for example `86.6 (xhigh)`), or `null`. |
| `free_limit` | The recurring free limit as researched. Often unpublished — never invent a number. |
| `data_policy` | What is known about logging or training on prompts. |
| `logs_or_trains_on_prompts` | `true` = prompts may be logged or used for training. Treat as unsafe for private data. |
| `status` | `verified_2026-11-21`, `carried_not_reprobed`, `provisional`, or `probe_first`. |
| `tos_risk` | `true` = terms-of-service risk or fragile route (OpenCode Zen `oc/`, and every excluded lane). |
| `pool` | Underlying quota pool. Legs sharing a pool share one quota — count it once. |
| `notes` | Caveats, corrections and open questions for this leg. |
| `excluded_from_defaults` | `true` = not part of any default combo (the L4 lane). |

## Example request and expected behaviour

> *"Read AGENTS.md and combos.json in https://github.com/muhammadantor/omniroute-free-llm-combos and help me create the P4 combo in my OmniRoute."*

Expected: state the snapshot date; ask about data sensitivity; load P4; verify each of its five IDs in the live catalog; warn that P4 leg 3 (`oc/muse-spark-1.2-contributor-free`) trains on prompts and is ToS-flagged, and that leg 4 is provisional and unscored; create the combo in order; test each leg; report the result.

## Report template

```text
Snapshot used: 2026-11-21 (may be stale)
Combo created: <name> (<id>), legs in order: <ids>
Verified in live catalog: <ids> | Missing or renamed: <ids>
Legs that answered a test prompt: <ids> | Failed: <ids>
Caveats: <📝 legs / ToS-flagged legs / provisional or unscored legs / shared pools>
Not guaranteed: free limits, availability and terms can change at any time.
```

## Attribution and limits of this file

Independent research by AutomateIQ Labs. Not affiliated with OmniRoute or any provider; all names belong to their owners. Provided "as is", without warranty; not legal advice.
