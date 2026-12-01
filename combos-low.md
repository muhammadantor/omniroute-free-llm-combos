<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=160&section=header&text=Low%20Combos%20L1%20to%20L4&fontSize=34&fontColor=fff&animation=twinkling&fontAlignY=35&desc=Fillers%2C%20overflow%20and%20excluded%20lanes%20%7C%20With%20reasons&descAlignY=57&descAlign=50"/>

![Researched](https://img.shields.io/badge/Researched-21%20Nov%202026-8B5CF6?style=for-the-badge)
![Tier](https://img.shields.io/badge/Tier-Low-0EA5E9?style=for-the-badge)
![Benchmark](https://img.shields.io/badge/Benchmark-Vals%20SWE--bench%20Verified-0EA5E9?style=for-the-badge)
![Unofficial](https://img.shields.io/badge/Unofficial-Not%20Affiliated-red?style=for-the-badge)

[← Back to the main README](README.md) · [← Medium combos](combos-medium.md)

</div>

> 📌 **A dated snapshot, not a guarantee.** Researched 21 Nov 2026 · OmniRoute registry v3.8.54 · scores from one benchmark harness. Free tiers change without notice — **probe every leg yourself** (see [Test It Yourself](README.md#test-it-yourself)). Badge meanings: ✅ verified this round · 🔁 carried, not re-probed · 🧪 provisional · 🔍 probe first · 📝 prompts may be logged or trained on · ⚠️ ToS risk. Full legend: [How to Read the Combo Cards](README.md#how-to-read-the-combo-cards).

## 📌 Table of Contents

- [L1: Kilo + OC Rotating + LongCat](#l1-kilo--oc-rotating--longcat)
- [L2: OpenRouter :free + Pollinations](#l2-openrouter-free--pollinations)
- [L3: Mistral Disputed + Vibe Side Lane](#l3-mistral-disputed--vibe-side-lane)
- [L4: Opt-in Risky / Excluded](#l4-opt-in-risky--excluded)
- [Why Antigravity Is Not in Any Default Combo](#why-antigravity-is-not-in-any-default-combo)
- [MarsCode Is Now Trae](#marscode-is-now-trae)
- [Mistral Vibe Code as a Side Lane](#mistral-vibe-code-as-a-side-lane)
- [Sources](#sources)

---

The Low combos are fillers and overflow: small quotas, key-less pools and disputed lanes. **L1–L3 are ordinary combos** — useful for light work, never a scored core. **L4 is different:** it is not part of any default combo. It lists lanes that carry terms-of-service risk, tiny pools or no verified limits, with the reasons, so that leaving them out is a conscious decision rather than an oversight. Speed is not scored anywhere in this repo.

## L1: Kilo + OC Rotating + LongCat

**Status:** carried · **Suggested combo name:** `l1-kilo-oc-longcat`

Key-less fillers for light work and overflow.

| # | Model ID | Vals score | Free limit | Data use | Status | Notes |
|---:|---|---|---|---|---|---|
| 1 | `kilo-gateway (auto-free, rotating)` | unscored | 200 requests/hour per IP · no key needed | 📝 Free prompts may be logged or used for training | 🔁 carried | The lineup includes nvidia/nemotron-3-ultra-550b-a55b:free — a duplicate of the baseline, so filler only. |
| 2 | `oc/*-free (rotating set)` | unscored | No published cap · the list changes · removed IDs return 401 | 📝 Free Zen models may use data for improvement (third-party list — check OpenCode's page) | 🔁 carried | For example oc/nemotron-3-ultra-free, oc/mimo-v2.5-free, oc/hy3-free, oc/north-mini-code-free. ⚠️ OpenCode Zen is ToS-flagged and fragile: OpenCode's own docs say free chat models do not work from other clients, yet OmniRoute's passthrough worked in a 2026-07-14 probe. The list rotates and removed IDs return 401. |
| 3 | `longcat/longcat-2.5` | unscored | Audited 150M tokens/month | — not verified | 🔁 carried | Unscored. Reached via lc/. Conflicts with the 50M/day claimed in PR #516 — go with the audited figure. |

**Copy-ready leg IDs (failover order):**

```text
longcat/longcat-2.5
```

Wildcard or rotating legs (`kilo-gateway (auto-free, rotating)`, `oc/*-free (rotating set)`) cannot be pasted as-is — fill in exact IDs from your live OmniRoute catalog.

## L2: OpenRouter :free + Pollinations

**Status:** carried + corrected · **Suggested combo name:** `l2-openrouter-pollinations`

Small but dependable daily quotas.

| # | Model ID | Vals score | Free limit | Data use | Status | Notes |
|---:|---|---|---|---|---|---|
| 1 | `openrouter/*:free` | unscored | 20 RPM / 50 RPD (1,000 RPD after a one-time $10 top-up) | — not verified | 🔁 carried | DeepSeek/Qwen/GLM :free variants — confirm exact IDs in the live /v1/models. Corrected from 200 RPD. One widely used list says the quota is shared across all :free models; verify. |
| 2 | `openrouter/meta/muse-spark-1.3-contributor:free` | unscored | 50 RPD | 📝 Contributor tier — prompts used for training | 🧪 provisional | Secondary-sourced only. |
| 3 | `pollinations/*` | unscored | Key-less · no published cap | — not verified | 🔁 carried | Examples listed include GPT-5, Claude, DeepSeek, Llama 4. Exact IDs and quality are unverified. |
| 4 | `reka/*` | unscored | $10/month recurring free API credit | — not verified | 🔍 probe first | From FREE_TIERS v3.8.12 — not re-verified against v3.8.54. |

**Copy-ready leg IDs (failover order):**

```text
openrouter/meta/muse-spark-1.3-contributor:free
```

Wildcard or rotating legs (`openrouter/*:free`, `pollinations/*`, `reka/*`) cannot be pasted as-is — fill in exact IDs from your live OmniRoute catalog.

## L3: Mistral Disputed + Vibe Side Lane

**Status:** new · **Suggested combo name:** `l3-mistral-vibe`

One disputed API pool, and one parallel lane that lives outside OmniRoute.

| # | Model ID | Vals score | Free limit | Data use | Status | Notes |
|---:|---|---|---|---|---|---|
| 1 | `mistral/* (large-latest, small-latest, devstral-latest, codestral-latest)` | unscored | Disputed pool — probe first (Issue #16279) | — not verified | 🔍 probe first | New free accounts may get 403 tier_not_allowed or 429. Devstral 2 left the API on 2026-07-31. |
| 2 | `Mistral Vibe Code — side lane, not an OmniRoute leg` | unscored | Free: $10/month API credit + limited sessions + 2 web sessions/day | — not verified | ✅ verified | Runs in Vibe's own CLI/IDE. Set active_model = "mistral-large-4-0" and avoid the deprecated Medium 3.5. Do not count its credit as combo tokens. |

**Copy-ready leg IDs (failover order):**

```text
```

Wildcard or rotating legs (`mistral/* (large-latest, small-latest, devstral-latest, codestral-latest)`) cannot be pasted as-is — fill in exact IDs from your live OmniRoute catalog.

## L4: Opt-in Risky / Excluded

**Status:** new · not in default combos · **Suggested combo name:** `l4-opt-in-risky-excluded`

Not part of any default combo. Listed with reasons so that leaving them out is a conscious decision.

| # | Model ID | Vals score | Free limit | Data use | Status | Notes |
|---:|---|---|---|---|---|---|
| 1 | `agy/* (Antigravity)` | Opus 78.2 · Sonnet 77.4 · Gemini 80.0 | Google publishes no number — a weekly refreshing quota only | — | ⛔ excluded | Not recommended. Terms §6 prohibits accessing the service through third-party tools; suspensions are documented (Feb and Nov 2026); the Claude models are being removed on 2026-11-30. |
| 2 | `muse-spark-web / ms-web` | unscored | Key-less · 3 models · no published limits | — | ⛔ excluded | Meta's terms prohibit automated access; cookie-based route with emulated tool calls. Fragile — excluded. |
| 3 | `kr/* (Kiro)` | unscored | ~25K tokens/month in total | — | ⛔ excluded | kr/claude-sonnet-4.5, kr/deepseek-3.2, kr/glm-5, kr/qwen3-coder-next. ToS flagged. Emergency use only — a few prompts a month. |
| 4 | `tr/auto (Trae)` | unscored | Trae Free: Auto mode only · 5,000 autocompletions/month · 2 concurrent cloud tasks · no SOLO mode | — not verified | ⛔ excluded · 🧪 provisional | Confirm the exact ID live. Autocompletions only (~167/day if spread evenly) — not agent-task capacity. |

> ⛔ **No copy-ready block for this lane.** These legs are not recommended and are not part of any default combo.

## Why Antigravity Is Not in Any Default Combo

*Verified against Google's own pages on 2026-11-21.*

**What it is.** Google's agent-first development platform, launched in November 2025 with Gemini 3. Plans: Free $0/month, Google AI Plus $4.99, Pro $19.99, Ultra $99.99 (5× Pro) or $199.99 (20× Pro), Business from $30/seat/month.

**What the free tier holds.** Free and Plus include Gemini 3.8 Flash, plus Claude Sonnet 4.6 (thinking), Claude Opus 4.6 (thinking) and GPT-OSS-120b — but **those three are being removed on 2026-11-30** (the removal date has already moved twice: Nov 2 → Nov 18 → Nov 30). After that, Free/Plus keep one reasoning model: Gemini 3.8 Flash. Google publishes no numeric limit — only a "meaningful" quota that refreshes weekly, plus a weekly rate limit; no card is needed, and Bangladesh is on the FAQ's Asia list (43 countries/regions). A community figure of ~20 agent requests/day is unverified.

**What the terms say.** Section 6 of the Antigravity terms says that using third-party software, tools or services to access the service — its own example is OpenClaw with Antigravity OAuth — is a breach and may lead to suspension or termination of the Antigravity and/or Gemini CLI accounts. The FAQ repeats the warning. Wrapping the official CLI inside a third-party agent, or automating account rotation, is not supported on consumer plans.

**The bans are documented — "no risk" does not hold up.**

- **February 2026:** a wave of bans from about 2026-02-12 and 2026-02-21 to 02-23, including paid Ultra accounts, returning `403 PERMISSION_DENIED` without warning. A Google DeepMind representative attributed it to a surge in malicious use of the backend.
- **November 2026:** a report filed 2026-11-15 describes stricter detection from about 14 November, `403 TOS_VIOLATION`, and the lock extending to the whole account — including the official CLI. At least one third-party tool stopped its Antigravity provider after several verified suspensions.
- **Appeals:** a Google AI Developers Forum thread (opened 2026-11-06, staff reply 2026-11-09) describes a single appeal that takes 48–72 hours; a repeat violation after restoration is a permanent suspension. The thread names OmniRoute, Claude Code, OpenCode and OpenClaw as not authorized.

**Compliant alternatives.** First-party Antigravity surfaces only. For third-party agents, Google points to a **Google AI Studio API key** (free tier, no card), Vertex AI, or Gemini Enterprise. In OmniRoute, `agy` and `antigravity` both exist as OAuth providers, and the free-tier catalog marks `agy` as key-less, 16 models, `tos: avoid`.

## MarsCode Is Now Trae

*Verified 2026-11-21.* MarsCode and Mistral Vibe Code were both candidates for this map. The assumption that both live inside OmniRoute is only half true — **neither exists as a provider.**

- **Identity.** MarsCode was ByteDance's coding assistant (Doubao-based). In 2025 it was folded into Trae; the old site redirects there, and MarsCode accounts log in directly to Trae.
- **In OmniRoute.** There is no `marscode` provider. Its successor exists as `trae` / `tr` (OAuth) — but the registry has no model list, the free-tier catalog has no entry, and Trae's Auto pool has no Vals score. The exact `tr/<model>` ID, free limit, context window and tool-calling support are all unverified; after connecting, read them live from Dashboard → Providers → Trae → Available Models.
- **Trae Free (international, trae.ai).** $0 — Auto mode only (manual model choice requires a paid plan), 5,000 autocompletions/month, 2 concurrent cloud tasks, no SOLO mode. Pro is $20/month. Secondary claims about extra Free allowance conflict — unverified, do not budget on them.
- **Decision.** Not eligible for a Powerful or Medium leg (no same-harness score, no exact ID, no verified free limit). A provisional entry only: `tr/auto` in L4. Whether Bangladesh is among Trae's 59 sale countries is unverified.

## Mistral Vibe Code as a Side Lane

*Verified 2026-11-21.*

- **What it is.** Mistral AI's coding agent (formerly Mistral Code): an open-source CLI (Apache 2.0, v3.1.3, 2026-11-18), a VS Code extension, a web app, and Vibe Desktop (since 2026-11-17). It is a different thing from the Mistral API provider.
- **In OmniRoute.** There is no `vibe` / `mistral-vibe` / `mistral-code` provider. Its models are reachable only through the existing API-key provider `mistral/`.
- **Models and power.** Built-ins: Mistral Large 4, GLM 5.3, GLM 5.3 Flash and Mistral Medium 3.5; the default is Large 4 from v3.1.3. On Vals, Medium 3.5 scores 66.4% (below Nemotron 3 Ultra's 69.0%) and Devstral 2 scored 62.8% but left the API on 2026-07-31. Large 4 has no Vals score (released after the board froze), so its power on the same harness is unverified. Medium 3.5 is deprecated (2026-10-31) and retires 2027-04-30.
- **Free plan.** $0 — "limited coding sessions", a $10/month API credit, and 2 Vibe Code Web sessions/day (web only). No plan publishes the size of the monthly Vibe budget, so daily output cannot be measured; the only hard number is 2 web sessions/day.
- **Decision.** Not a combo leg — a **parallel side lane inside Vibe's own CLI** (L3). Set `active_model = "mistral-large-4-0"` and avoid the deprecated Medium 3.5. Do not count Vibe's $10 credit as combo tokens.

## Sources

Selected from the full list in the [main README](README.md#sources); the primary Vals.ai leaderboard was also consulted directly.

- [Provider registry (PROVIDER_REFERENCE.md)](https://github.com/cheaper-inference/OmniRoute/blob/main/docs/reference/PROVIDER_REFERENCE.md)
- [Free tiers catalog (FREE_TIERS.md)](https://github.com/cheaper-inference/OmniRoute/blob/main/docs/reference/FREE_TIERS.md)
- [Issue #16279 (Mistral free tier)](https://github.com/cheaper-inference/OmniRoute/issues/16279)
- [PR #516 (Scaleway / LongCat / Pollinations)](https://github.com/cheaper-inference/OmniRoute/pull/516)
- [Vals.ai — SWE-bench Verified leaderboard (primary)](https://www.vals.ai/benchmarks/swebench)
- [Pricing](https://antigravity.google/pricing)
- [Models](https://antigravity.google/docs/models/)
- [Plans](https://antigravity.google/docs/plans/)
- [Terms (§6)](https://antigravity.google/terms)
- [Removal-date history (enjoy.dev)](https://enjoy.dev/blog/antigravity-claude-november-2/)
- [cortexkit/antigravity-auth — Issue #74](https://github.com/cortexkit/antigravity-auth/issues/74)
- [Google AI Forum — 403 TOS_VIOLATION thread](https://discuss.ai.google.dev/t/request-for-manual-review-antigravity-account-disabled-403-tos-violation/198675)
- [Indian Express report](https://indianexpress.com/article/technology/artificial-intelligence/google-bans-antigravity-users-openclaw-10547187/)
- [Kiro pricing](https://kiro.dev/pricing/)
- [MarsCode → Trae (baipiaoji)](https://baipiaoji.com/en/c/coding)
- [ByteDance report, Sept 2026 (Locoroo)](https://locoroo.net/reports/2026-september/bytedance)
- [Trae (aicentralresources)](https://www.aicentralresources.com/tool/trae)
- [Mistral Vibe configuration docs](https://docs.mistral.ai/vibe/code/cli/configuration)
- [OpenRouter — free models collection](https://openrouter.ai/collections/free-models)

---

<div align="center">

[← Back to the main README](README.md) · [← Medium combos](combos-medium.md)

*Independent research by AutomateIQ Labs · CC BY 4.0 · Not affiliated with OmniRoute or any listed provider.*

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=100&section=footer" width="100%"/>

</div>
