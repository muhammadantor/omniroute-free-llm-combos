<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=160&section=header&text=Powerful%20Combos%20P1%20to%20P4&fontSize=34&fontColor=fff&animation=twinkling&fontAlignY=35&desc=The%20strongest%20free%20capacity%20in%20the%20map%20%7C%20Failover-ordered&descAlignY=57&descAlign=50"/>

![Researched](https://img.shields.io/badge/Researched-21%20Nov%202026-8B5CF6?style=for-the-badge)
![Tier](https://img.shields.io/badge/Tier-Powerful-0EA5E9?style=for-the-badge)
![Benchmark](https://img.shields.io/badge/Benchmark-Vals%20SWE--bench%20Verified-0EA5E9?style=for-the-badge)
![Unofficial](https://img.shields.io/badge/Unofficial-Not%20Affiliated-red?style=for-the-badge)

[← Back to the main README](README.md) · [Medium combos →](combos-medium.md)

</div>

> 📌 **A dated snapshot, not a guarantee.** Researched 21 Nov 2026 · OmniRoute registry v3.8.54 · scores from one benchmark harness. Free tiers change without notice — **probe every leg yourself** (see [Test It Yourself](README.md#test-it-yourself)). Badge meanings: ✅ verified this round · 🔁 carried, not re-probed · 🧪 provisional · 🔍 probe first · 📝 prompts may be logged or trained on · ⚠️ ToS risk. Full legend: [How to Read the Combo Cards](README.md#how-to-read-the-combo-cards).

## 📌 Table of Contents

- [P1: Frontier Reasoning](#p1-frontier-reasoning)
- [P2: Flash Frontier](#p2-flash-frontier)
- [P3: Muse + Qwen Frontier](#p3-muse--qwen-frontier)
- [P4: Resilient (no Logfare/Qoder)](#p4-resilient-no-logfareqoder)
- [Honest Daily Output](#honest-daily-output)
- [The Muse Family in OmniRoute](#the-muse-family-in-omniroute)
- [Sources](#sources)

---

These four combos hold the strongest free models in the map. **P1** is the main chain, **P2** is the hard-capped Flash backbone, **P3** adds a third model family, and **P4** is the fallback that does not depend on Logfare or Qoder. The two baseline anchors the mapping was built around are Nemotron 3 Ultra and Gemini 3.8 Flash — these legs sit above them, they do not replace them. Speed is not scored anywhere in this repo.

## P1: Frontier Reasoning

**Status:** new · **Suggested combo name:** `p1-frontier-reasoning`

The most powerful free capacity in this map. Failover runs in the order listed.

| # | Model ID | Vals score | Free limit | Data use | Status | Notes |
|---:|---|---|---|---|---|---|
| 1 | `logfare/deepseek-v4-pro` | **96.4%** | No published cap · free, no card | 📝 All requests are logged for research (opt-out: logfare.ai/consent) | ✅ verified | Primary leg. OmniRoute's own probe has seen intermittent 503s — never run it alone. Third-party reports also mention account or community requirements and consent-based tiers; check logfare.ai before relying on it. |
| 2 | `if/deepseek-v4-pro` | **96.4%** | Qoder Community Edition: a daily cap exists, number unpublished · plus ~1M signup credits | — not verified | ✅ verified | Same model, second pool — takes over when Logfare returns 503. |
| 3 | `logfare/kimi-k3` | **93.4%** | Same Logfare terms | 📝 All requests are logged for research (opt-out: logfare.ai/consent) | ✅ verified | Primary alternative when DeepSeek is down. Context is 256K on the hosted endpoint (native 1M). |
| 4 | `if/kimi-k3` | **93.4%** | Same Qoder terms | — not verified | ✅ verified | Second pool for Kimi K3. |

**Copy-ready leg IDs (failover order):**

```text
logfare/deepseek-v4-pro
if/deepseek-v4-pro
logfare/kimi-k3
if/kimi-k3
```

## P2: Flash Frontier

**Status:** new · **Suggested combo name:** `p2-flash-frontier`

High-scoring Flash variants on hard-capped pools — the measurable backbone.

| # | Model ID | Vals score | Free limit | Data use | Status | Notes |
|---:|---|---|---|---|---|---|
| 1 | `nvidia/z-ai/glm-5.3-flash` | **92.0%** | NVIDIA: 40 RPM / 10,000 RPD, shared across all NIM models · no token cap | — not verified | ✅ verified | Same pool as leg 3 and P4 leg 1. Use for small and medium tasks. NVIDIA's free access is positioned for prototyping and evaluation (per OmniRoute's catalog notes) — check current terms before production use. |
| 2 | `cloudflare-ai/@cf/zai-org/glm-5.3-flash` | **92.0%** | 10,000 Neurons/day, shared across Cloudflare's 9 catalog models | — not verified | ✅ verified | A small daily pool: the second pool for GLM, not the primary. |
| 3 | `nvidia/deepseek-ai/deepseek-v4-flash-0731` | **88.8%** | Same NVIDIA pool (40 RPM / 10k RPD shared) | — not verified | ✅ verified | Flash fallback inside the same pool. |
| 4 | `logfare/glm-5.2` | **82.8%** | Same Logfare terms as P1 leg 1 | 📝 All requests are logged for research (opt-out: logfare.ai/consent) | ✅ verified |  |
| 5 | `if/glm-5.2` | **82.8%** | Same Qoder terms as P1 leg 2 | — not verified | ✅ verified |  |
| 6 | `sensenova/deepseek-v4-flash` | **88.8%** | Free Token Plan (public beta, ¥0) · caps conflict: 60,000 credits/5h vs 1,500 calls/5h | — not verified | 🧪 provisional | Confirm the exact ID live. If confirmed, it would be a third pool for V4 Flash. Do not budget on it yet. |

**Copy-ready leg IDs (failover order):**

```text
nvidia/z-ai/glm-5.3-flash
cloudflare-ai/@cf/zai-org/glm-5.3-flash
nvidia/deepseek-ai/deepseek-v4-flash-0731
logfare/glm-5.2
if/glm-5.2
sensenova/deepseek-v4-flash
```

## P3: Muse + Qwen Frontier

**Status:** new · **Suggested combo name:** `p3-muse-qwen-frontier`

A third frontier family (Muse) plus the strongest free Qwen.

| # | Model ID | Vals score | Free limit | Data use | Status | Notes |
|---:|---|---|---|---|---|---|
| 1 | `oc/muse-spark-1.2-contributor-free` | 86.6 (xhigh) | $0.00, recurring · 1M context · no published cap · Responses API only (chat/completions returns empty content) | 📝 Trains on prompts — never use for private or proprietary code | ✅ verified | Score is Muse Spark 1.2 at xhigh. Zen free models are "limited time" and the list rotates; routine coding tasks should keep working while the free listing lasts. ⚠️ OpenCode Zen is ToS-flagged and fragile: OpenCode's own docs say free chat models do not work from other clients, yet OmniRoute's passthrough worked in a 2026-07-14 probe. The list rotates and removed IDs return 401. |
| 2 | `oc/muse-spark-1.3-contributor-free` | unscored | Same Zen free terms as leg 1 | 📝 Trains on prompts — same as leg 1 | 🧪 provisional | Successor leg. No Vals score for 1.3 — do not transfer 86.6% to it. ⚠️ OpenCode Zen is ToS-flagged and fragile: OpenCode's own docs say free chat models do not work from other clients, yet OmniRoute's passthrough worked in a 2026-07-14 probe. The list rotates and removed IDs return 401. |
| 3 | `if/qwen3.8-max-preview` | **85.6%** | Qoder pool | — not verified | ✅ verified | Best free Qwen with a verified score. |
| 4 | `openrouter/meta/muse-spark-1.3-contributor:free` | unscored | 20 RPM / 50 RPD | 📝 Contributor tier — prompts used for training | 🧪 provisional | Secondary-sourced only; confirm in the live /v1/models. A measurable fallback for the Muse legs. |

**Copy-ready leg IDs (failover order):**

```text
oc/muse-spark-1.2-contributor-free
oc/muse-spark-1.3-contributor-free
if/qwen3.8-max-preview
openrouter/meta/muse-spark-1.3-contributor:free
```

## P4: Resilient (no Logfare/Qoder)

**Status:** new · **Suggested combo name:** `p4-resilient-no-logfare-qoder`

The fallback Powerful combo for when Logfare and Qoder both tighten at once. Same models, different pools — no single point of failure outside NVIDIA, Cloudflare and Zen.

| # | Model ID | Vals score | Free limit | Data use | Status | Notes |
|---:|---|---|---|---|---|---|
| 1 | `nvidia/z-ai/glm-5.3-flash` | **92.0%** | NVIDIA shared 40 RPM / 10k RPD | — not verified | ✅ verified | Same pool as P2 leg 1. |
| 2 | `cloudflare-ai/@cf/zai-org/glm-5.3-flash` | **92.0%** | Cloudflare 10,000 Neurons/day, shared | — not verified | ✅ verified | Same pool as P2 leg 2. |
| 3 | `oc/muse-spark-1.2-contributor-free` | **86.6%** | Zen free pool · no published cap | 📝 Trains on prompts | ✅ verified | Same as P3 leg 1. ⚠️ OpenCode Zen is ToS-flagged and fragile: OpenCode's own docs say free chat models do not work from other clients, yet OmniRoute's passthrough worked in a 2026-07-14 probe. The list rotates and removed IDs return 401. |
| 4 | `oc/deepseek-v4.1-flash-free` | unscored | Zen free · no published cap · 1M context (secondary source) | 📝 Free Zen models may use data for improvement (third-party list — check OpenCode's page) | 🧪 provisional | For front-end and routine work. V4.1 Flash has no Vals score — do not give it V4 Flash's 88.8%. ⚠️ OpenCode Zen is ToS-flagged and fragile: OpenCode's own docs say free chat models do not work from other clients, yet OmniRoute's passthrough worked in a 2026-07-14 probe. The list rotates and removed IDs return 401. |
| 5 | `gemini/gemini-3.8-flash` | **80.0%** | 20 RPD (supplied by the author; exact free RPD unverified in primary Google docs) · 1M context | — not verified | ✅ verified | Baseline anchor — the foundation of the Powerful tier. |

**Copy-ready leg IDs (failover order):**

```text
nvidia/z-ai/glm-5.3-flash
cloudflare-ai/@cf/zai-org/glm-5.3-flash
oc/muse-spark-1.2-contributor-free
oc/deepseek-v4.1-flash-free
gemini/gemini-3.8-flash
```

## Honest Daily Output

**An honest estimate, not a promise.** Logfare and Qoder publish no token or rate cap, so there is **no defensible tokens-per-day figure — do not budget on one.** What *is* published: NVIDIA's hard ceiling of 10,000 requests/day (shared across all NIM models), Cloudflare's ~10,000 neurons/day (shared), and OpenRouter's 50 requests/day per account (one widely used list says the quota is shared across `:free` models). Logfare and Qoder do most of the work, and their real limits are service reliability (503s) and Qoder's unpublished daily cap.

**Realistic expectation from the research:** if both hold, P1–P3 together should cover a few dozen full agentic coding tasks a day, with P2 and P4 absorbing overflow. If Logfare or Qoder tighten, capacity falls back to the NVIDIA/Cloudflare ceilings plus the Zen-hosted legs — which is exactly why P4 exists, and why two pools and the Muse legs sit in the combos.

## The Muse Family in OmniRoute

Meta's Muse family appears in OmniRoute as several different providers, and **most of them are not free.**

| Route | Free? | Notes |
|---|---|---|
| `oc/muse-spark-1.2-contributor-free` | ✅ The real free route | $0.00, recurring, 1M context, no published cap, Vals 86.6% (xhigh), max output 131,072. Responses API only (`/chat/completions` returns null content). **Trains on prompts.** Zen free models are "limited time" and the list rotates. |
| `openrouter/meta/muse-spark-1.3-contributor:free` | 🧪 Provisional | $0, 20 RPM / 50 RPD. Verified only from a secondary directory (2026-11-19), not against OpenRouter's own free collection — confirm in the live `/v1/models`. |
| `muse-code` / `mc/` (Muse Code) | ❌ Not free | No free plan, trial or credit. Everyday $5/month (10–50 prompts per 5h), High $15, Power $50, Maximum $200. Subscriptions default to Contributor mode (can be turned off). |
| `muse-spark-web` / `ms-web` | ⚠️ Excluded | Key-less, 3 models, no published limits — but ToS-flagged (Meta's terms prohibit automated access), cookie-scraping route, emulated tool calls. Listed in [L4](combos-low.md). |
| `command-code` / `cmd` | ❌ Not free | Not Meta's company (commandcode.ai, a separate business). Go $1/month (no API access); Provider API add-on from $15/month. Its Muse line is the paid contributor tier. |
| `meta-api` | 💲 Paid, custom | Not a built-in provider — a custom OpenAI-compatible registration (base `https://api.meta.ai/v1`). The [cheapest paid lane](README.md#one-time-credits-and-the-cheapest-paid-lane). Trains on prompts. |

**Contributor vs. Standard.** Standard Muse Spark 1.2/1.3 costs $1.25 in / $4.25 out per 1M tokens and is described as not used to improve products. Contributor costs $0.10 / $0.20 for the same checkpoint — **the price gap is the data terms: prompts and completions are used for future model training.** Contributor is also more tightly rate-limited (100 RPM vs 3,000) and offered only in selected countries; availability from Bangladesh is unverified.

**About OpenCode Zen.** Zen alone adds no new frontier model, but it provides a useful key-less rotating pool that includes the Muse contributor-free models. OpenCode's own docs say free chat models do not work from other clients, yet OmniRoute's passthrough worked in a 2026-07-14 probe — that contradiction is unresolved. `oc/` is usable, but ToS-flagged and fragile.

## Sources

Selected from the full list in the [main README](README.md#sources); the primary Vals.ai leaderboard was also consulted directly.

- [Provider registry (PROVIDER_REFERENCE.md)](https://github.com/cheaper-inference/OmniRoute/blob/main/docs/reference/PROVIDER_REFERENCE.md)
- [Free tiers catalog (FREE_TIERS.md)](https://github.com/cheaper-inference/OmniRoute/blob/main/docs/reference/FREE_TIERS.md)
- [PR #10987 (Logfare probe)](https://github.com/cheaper-inference/OmniRoute/pull/10987)
- [Issue #2485 (SenseNova)](https://github.com/cheaper-inference/OmniRoute/issues/2485)
- [Qoder model list (USER_GUIDE)](https://github.com/natizh/omniroute/blob/HEAD/docs/guides/USER_GUIDE.md)
- [Vals.ai — SWE-bench Verified leaderboard (primary)](https://www.vals.ai/benchmarks/swebench)
- [Muse Spark 1.2 — Vals](https://www.benchleader.com/models/muse-spark-1-2)
- [OpenCode Zen docs](https://opencode.ai/docs/zen/)
- [NVIDIA NIM — V4 Pro retirement / Kimi (GENesis commit)](https://github.com/wingedguardian/genesis-agi/commit/8b15ca63f97ce3dbc1b012e0fe3a914e307f1aea)
- [DeepSeek V4 specification (arXiv)](https://arxiv.org/html/2606.19348v1)
- [Kimi K3 (cogfoundry)](https://www.cogfoundry.ai/en/models/moonshot/kimi-k3/)
- [GLM pricing tracker](https://freellmapi.link/models/glm)
- [Gemini 3.8 Flash model card (DeepMind)](https://deepmind.google/models/model-cards/gemini-3-8-flash/)
- [Muse Spark on models.opencode.ai](https://models.opencode.ai/models/meta/muse-spark-1.2/)
- [Free Muse Spark API (freeinference.dev)](https://freeinference.dev/free-muse-spark-api/)
- [SenseNova (recatools)](https://recatools.com/ai-directory/sensenova-sensetime/)
- [Free LLM API latency tracker (llmlatency.dev)](https://llmlatency.dev/free-llm-api)
- [OpenRouter — free models collection](https://openrouter.ai/collections/free-models)

---

<div align="center">

[← Back to the main README](README.md) · [Medium combos →](combos-medium.md)

*Independent research by AutomateIQ Labs · CC BY 4.0 · Not affiliated with OmniRoute or any listed provider.*

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=100&section=footer" width="100%"/>

</div>
