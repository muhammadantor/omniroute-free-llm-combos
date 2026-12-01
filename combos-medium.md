<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=160&section=header&text=Medium%20Combos%20M1%20to%20M4&fontSize=34&fontColor=fff&animation=twinkling&fontAlignY=35&desc=Everyday%20free%20capacity%20beside%20the%20baseline%20%7C%20Failover-ordered&descAlignY=57&descAlign=50"/>

![Researched](https://img.shields.io/badge/Researched-21%20Nov%202026-8B5CF6?style=for-the-badge)
![Tier](https://img.shields.io/badge/Tier-Medium-0EA5E9?style=for-the-badge)
![Benchmark](https://img.shields.io/badge/Benchmark-Vals%20SWE--bench%20Verified-0EA5E9?style=for-the-badge)
![Unofficial](https://img.shields.io/badge/Unofficial-Not%20Affiliated-red?style=for-the-badge)

[← Back to the main README](README.md) · [← Powerful combos](combos-powerful.md) · [Low combos →](combos-low.md)

</div>

> 📌 **A dated snapshot, not a guarantee.** Researched 21 Nov 2026 · OmniRoute registry v3.8.54 · scores from one benchmark harness. Free tiers change without notice — **probe every leg yourself** (see [Test It Yourself](README.md#test-it-yourself)). Badge meanings: ✅ verified this round · 🔁 carried, not re-probed · 🧪 provisional · 🔍 probe first · 📝 prompts may be logged or trained on · ⚠️ ToS risk. Full legend: [How to Read the Combo Cards](README.md#how-to-read-the-combo-cards).

## 📌 Table of Contents

- [M1: Qwen / Kimi Code](#m1-qwen--kimi-code)
- [M2: Steady GLM / Gemini](#m2-steady-glm--gemini)
- [M3: Zen Rotating Pool](#m3-zen-rotating-pool)
- [M4: SenseNova Beta + ModelScope Spillover](#m4-sensenova-beta--modelscope-spillover)
- [Pool Overlap Reminder](#pool-overlap-reminder)
- [The Mistral Free-Tier Dispute](#the-mistral-free-tier-dispute)
- [Sources](#sources)

---

The Medium combos sit **beside** the baseline models rather than above them — everyday capacity for tasks where the Powerful tier is overkill or already used up. **M1** leans on the Qoder pool, **M2** holds steady fillers, **M3** is OpenCode Zen's rotating free pool (only LongCat publishes a numeric cap), and **M4** is entirely provisional: nothing in it is budgetable until the model IDs are confirmed live. Speed is not scored anywhere in this repo.

## M1: Qwen / Kimi Code

**Status:** new · **Suggested combo name:** `m1-qwen-kimi-code`

Coding-focused medium legs — leans on the Qoder pool.

| # | Model ID | Vals score | Free limit | Data use | Status | Notes |
|---:|---|---|---|---|---|---|
| 1 | `if/qwen3.8-max-preview` | **85.6%** | Qoder pool | — not verified | ✅ verified | Best Medium leg (same pool as P3 leg 3 — count it once). |
| 2 | `if/kimi-k2.7-code` | **78.2%** | Qoder pool | — not verified | ✅ verified | Coding-specialised Kimi. |
| 3 | `groq/qwen3-32b` | unscored | 200K tokens/day per-model cap ≈ a few medium agent tasks a day | — not verified | 🧪 provisional | No Vals score for this ID — do not transfer Qwen3.8 27B's 86.0%. |
| 4 | `nvidia/qwen/qwen3-next-80b-a3b-instruct` | unscored | Shared NVIDIA pool (40 RPM / 10k RPD) | — not verified | 🧪 provisional | No Vals score. |

**Copy-ready leg IDs (failover order):**

```text
if/qwen3.8-max-preview
if/kimi-k2.7-code
groq/qwen3-32b
nvidia/qwen/qwen3-next-80b-a3b-instruct
```

## M2: Steady GLM / Gemini

**Status:** carried + corrected · **Suggested combo name:** `m2-steady-glm-gemini`

Steady, slower-paced reliable fillers that run alongside the baseline.

| # | Model ID | Vals score | Free limit | Data use | Status | Notes |
|---:|---|---|---|---|---|---|
| 1 | `glm-cn/glm-4.7-flash` | **69.4%** | Permanently free · no published cap · 200K context | — not verified | 🔁 carried | A steady low-rate filler. |
| 2 | `gemini/gemini-3.8-flash` | **80.0%** | 20 RPD (supplied by the author; exact free RPD unverified) | — not verified | 🔁 carried | Baseline anchor. Medium anchor — do not count it twice. |
| 3 | `mistral/mistral-medium-3-5` | **66.4%** | ~1.00B tokens/month audited pool · 2 RPM / 500K TPM | — not verified | 🔍 probe first | Disputed — OmniRoute Issue #16279: new free accounts may get 403/429 on large/medium models. The audited figure predates the dispute (console-verified 2026-09-02). The vendor-reported 77.6% is a different setup. Medium 3.5 is also deprecated (2026-10-31) and retires 2027-04-30. |
| 4 | `mistral/codestral-latest` | unscored | Same disputed pool | — not verified | 🔍 probe first | Codestral/Ministral may still answer when large/medium are blocked. |

**Copy-ready leg IDs (failover order):**

```text
glm-cn/glm-4.7-flash
gemini/gemini-3.8-flash
mistral/mistral-medium-3-5
mistral/codestral-latest
```

## M3: Zen Rotating Pool

**Status:** new · **Suggested combo name:** `m3-zen-rotating-pool`

OpenCode Zen's rotating free pool, per the vendor page on 2026-11-21. Except Nemotron, every model here is unscored on Vals, and only LongCat publishes a cap. For routine and front-end work — not a scored core.

| # | Model ID | Vals score | Free limit | Data use | Status | Notes |
|---:|---|---|---|---|---|---|
| 1 | `oc/deepseek-v4.1-flash-free` | unscored | Zen free · 1M context (secondary source) | 📝 Free Zen models may use data for improvement (third-party list — check OpenCode's page) | 🧪 provisional | No Vals score. ⚠️ OpenCode Zen is ToS-flagged and fragile: OpenCode's own docs say free chat models do not work from other clients, yet OmniRoute's passthrough worked in a 2026-07-14 probe. The list rotates and removed IDs return 401. |
| 2 | `oc/nemotron-3.5-lightning-free` | unscored | Zen free pool | 📝 Free Zen models may use data for improvement (third-party list — check OpenCode's page) | ✅ verified | No Vals score. ⚠️ OpenCode Zen is ToS-flagged and fragile: OpenCode's own docs say free chat models do not work from other clients, yet OmniRoute's passthrough worked in a 2026-07-14 probe. The list rotates and removed IDs return 401. |
| 3 | `oc/beam-free` | unscored | Zen free pool | 📝 Free Zen models may use data for improvement (third-party list — check OpenCode's page) | ✅ verified | No Vals score. ⚠️ OpenCode Zen is ToS-flagged and fragile: OpenCode's own docs say free chat models do not work from other clients, yet OmniRoute's passthrough worked in a 2026-07-14 probe. The list rotates and removed IDs return 401. |
| 4 | `oc/hy4-flash-free` | unscored | Zen free pool | 📝 Free Zen models may use data for improvement (third-party list — check OpenCode's page) | ✅ verified | No Vals score. ⚠️ OpenCode Zen is ToS-flagged and fragile: OpenCode's own docs say free chat models do not work from other clients, yet OmniRoute's passthrough worked in a 2026-07-14 probe. The list rotates and removed IDs return 401. |
| 5 | `oc/mimo-v2.6-flash-free` | unscored | Zen free pool | 📝 Free Zen models may use data for improvement (third-party list — check OpenCode's page) | ✅ verified | No Vals score. ⚠️ OpenCode Zen is ToS-flagged and fragile: OpenCode's own docs say free chat models do not work from other clients, yet OmniRoute's passthrough worked in a 2026-07-14 probe. The list rotates and removed IDs return 401. |
| 6 | `oc/longcat-2.5-free` | unscored | 100 requests/day — the only numeric limit on OpenCode's own Zen free page | 📝 Free Zen models may use data for improvement (third-party list — check OpenCode's page) | ✅ verified | No Vals score. ⚠️ OpenCode Zen is ToS-flagged and fragile: OpenCode's own docs say free chat models do not work from other clients, yet OmniRoute's passthrough worked in a 2026-07-14 probe. The list rotates and removed IDs return 401. |

**Copy-ready leg IDs (failover order):**

```text
oc/deepseek-v4.1-flash-free
oc/nemotron-3.5-lightning-free
oc/beam-free
oc/hy4-flash-free
oc/mimo-v2.6-flash-free
oc/longcat-2.5-free
```

## M4: SenseNova Beta + ModelScope Spillover

**Status:** new · all provisional · **Suggested combo name:** `m4-sensenova-modelscope`

Possible third pools. Nothing here is budgetable until the model IDs are confirmed live.

| # | Model ID | Vals score | Free limit | Data use | Status | Notes |
|---:|---|---|---|---|---|---|
| 1 | `sensenova/deepseek-v4-flash` | **88.8%** | Free beta · caps conflict: 60k credits/5h vs 1,500 calls/5h | — not verified | 🧪 provisional | Confirm the ID live. A third pool for V4 Flash. |
| 2 | `sensenova/kimi-k3` | **93.4%** | Same beta terms | — not verified | 🧪 provisional | Confirm the ID live. A third pool for Kimi K3. |
| 3 | `sensenova/glm-5.2` | **82.8%** | Same beta terms | — not verified | 🧪 provisional | Confirm the ID live. A third pool for GLM 5.2. |
| 4 | `modelscope/deepseek-v4-pro` | **96.4%** | ID and limit unverified | — not verified | 🧪 provisional | ModelScope has a free tier, but it is regional-identity gated. Confirm in the live catalog. |

**Copy-ready leg IDs (failover order):**

```text
sensenova/deepseek-v4-flash
sensenova/kimi-k3
sensenova/glm-5.2
modelscope/deepseek-v4-pro
```

## Pool Overlap Reminder

Several legs share one underlying pool. **Count each pool once** when you plan capacity:

| Pool | Where it appears |
|---|---|
| Qoder (`if/`) | P1 legs 2 and 4, P2 leg 5, P3 leg 3, **M1 legs 1–2** (`if/qwen3.8-max-preview` is the same leg as P3 leg 3) |
| NVIDIA NIM (40 RPM / 10,000 RPD shared) | P2 legs 1 and 3, P4 leg 1, **M1 leg 4** |
| Gemini free tier | P4 leg 5, **M2 leg 2** (the same baseline anchor — do not count it twice) |
| OpenCode Zen (`oc/`) | P3 legs 1–2, P4 legs 3–4, **M3 (all legs)**, L1 leg 2 |
| SenseNova beta | P2 leg 6, **M4 legs 1–3** |
| Mistral API | **M2 legs 3–4**, L3 leg 1 |

## The Mistral Free-Tier Dispute

The Mistral free tier is **disputed**, so M2's Mistral legs are marked 🔍 *probe first*.

- OmniRoute's audited catalog figure is ~1.00B tokens/month at 2 RPM / 500K TPM (console-verified 2026-09-02) — but that predates the dispute.
- [Issue #16279](https://github.com/cheaper-inference/OmniRoute/issues/16279) reports that new free accounts may get `403 tier_not_allowed` or `429` on large and medium models.
- Codestral and Ministral may still answer when large/medium are blocked.
- Mistral Medium 3.5 is **deprecated** (2026-10-31) and retires 2027-04-30; Devstral 2 left the API on 2026-07-31.
- The vendor-reported 77.6% for Medium 3.5 comes from a different setup and is not mixed into this repo's scores.

Until you have tested a fresh free account yourself, treat these legs as optional.

## Sources

Selected from the full list in the [main README](README.md#sources); the primary Vals.ai leaderboard was also consulted directly.

- [Provider registry (PROVIDER_REFERENCE.md)](https://github.com/cheaper-inference/OmniRoute/blob/main/docs/reference/PROVIDER_REFERENCE.md)
- [Free tiers catalog (FREE_TIERS.md)](https://github.com/cheaper-inference/OmniRoute/blob/main/docs/reference/FREE_TIERS.md)
- [Issue #16279 (Mistral free tier)](https://github.com/cheaper-inference/OmniRoute/issues/16279)
- [Issue #2485 (SenseNova)](https://github.com/cheaper-inference/OmniRoute/issues/2485)
- [PR #516 (Scaleway / LongCat / Pollinations)](https://github.com/cheaper-inference/OmniRoute/pull/516)
- [Qoder model list (USER_GUIDE)](https://github.com/natizh/omniroute/blob/HEAD/docs/guides/USER_GUIDE.md)
- [Vals.ai — SWE-bench Verified leaderboard (primary)](https://www.vals.ai/benchmarks/swebench)
- [Mistral Medium 3.5 — Vals](https://www.benchleader.com/models/mistral-medium-3-5)
- [OpenCode Zen docs](https://opencode.ai/docs/zen/)
- [GLM pricing tracker](https://freellmapi.link/models/glm)
- [Gemini 3.8 Flash model card (DeepMind)](https://deepmind.google/models/model-cards/gemini-3-8-flash/)
- [SenseNova (recatools)](https://recatools.com/ai-directory/sensenova-sensetime/)
- [Free LLM API latency tracker (llmlatency.dev)](https://llmlatency.dev/free-llm-api)

---

<div align="center">

[← Back to the main README](README.md) · [← Powerful combos](combos-powerful.md) · [Low combos →](combos-low.md)

*Independent research by AutomateIQ Labs · CC BY 4.0 · Not affiliated with OmniRoute or any listed provider.*

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=100&section=footer" width="100%"/>

</div>
