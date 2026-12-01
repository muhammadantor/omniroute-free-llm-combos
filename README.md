<!--
SEO keyword block (not rendered visually, indexed by search & LLM crawlers):
OmniRoute free models, OmniRoute combos, OmniRoute free LLM combos, free LLM API gateway, free AI model fallback chain,
LLM failover combo, free DeepSeek V4 Pro API, free Kimi K3 API, free GLM 5.3 Flash API, NVIDIA NIM free tier,
Cloudflare Workers AI free tier, OpenRouter free models limits, OpenAI-compatible free API, free coding model API,
free LLM router, SWE-bench Verified free models, multi-model routing free tier, free AI models ranked, AutomateIQ Labs.
-->

<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=200&section=header&text=OmniRoute%20Free%20LLM%20Combos&fontSize=38&fontColor=fff&animation=twinkling&fontAlignY=35&desc=Failover-Ordered%20Free%20Model%20Legs%20%7C%20Benchmarked%20%7C%20Updated%20Nov%202026&descAlignY=57&descAlign=50"/>

![Researched](https://img.shields.io/badge/Researched-21%20Nov%202026-8B5CF6?style=for-the-badge)
![OmniRoute](https://img.shields.io/badge/OmniRoute-v3.8.54%20registry-6D28D9?style=for-the-badge)
![Benchmark](https://img.shields.io/badge/Benchmark-Vals%20SWE--bench%20Verified-0EA5E9?style=for-the-badge)
![Combos](https://img.shields.io/badge/Combos-12-brightgreen?style=for-the-badge)
![License](https://img.shields.io/badge/License-CC%20BY%204.0-F59E0B?style=for-the-badge)
![Unofficial](https://img.shields.io/badge/Unofficial-Not%20Affiliated-red?style=for-the-badge)
![Maintained by](https://img.shields.io/badge/Maintained%20by-AutomateIQ%20Labs-black?style=for-the-badge)

<br/>

[![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=17&pause=1000&color=8B5CF6&center=true&vCenter=true&random=false&width=750&lines=Free+LLM+Combos+for+OmniRoute+%F0%9F%A7%AD;12+Failover-Ordered+Combos+%C2%B7+50+Legs+%E2%9A%99%EF%B8%8F;One+Benchmark+%C2%B7+One+Harness+%C2%B7+Dated+Nov+2026+%F0%9F%93%8A;Test+Before+You+Trust+%C2%B7+Free+Tiers+Change+Fast+%E2%9A%A0%EF%B8%8F)](https://git.io/typing-svg)

<br/>

**A researched, dated map of the free model capacity you can route through an OmniRoute gateway — arranged into failover-ordered combos, scored on one benchmark, with the limits, data-use notes and open questions left visible. Built by AutomateIQ Labs.**

<br/>

> 📌 **This is an independent research snapshot, not a guarantee.** Free tiers change without notice — legs can vanish, caps can shrink, terms can change. Every leg carries a verification status; probe each one yourself before you depend on it. See [Test It Yourself](#test-it-yourself).

</div>

> 🗓️ **Snapshot facts**
>
> | | |
> |---|---|
> | **Researched and verified** | 21 Nov 2026 |
> | **OmniRoute registry** | v3.8.54 (generated 2026-11-16, 394 providers) |
> | **Benchmark** | Vals.ai SWE-bench Verified — results dated 2026-09-01 (one harness for every score) |
> | **Free-tier catalog cross-checked** | FREE_TIERS.md v3.8.50 (2026-10-18) |
> | **Update policy** | Re-verified and re-dated in the [CHANGELOG](CHANGELOG.md) — check the date before trusting a number |

**Core keywords:** OmniRoute free models, OmniRoute combos, free LLM API gateway, LLM failover chain, free DeepSeek V4 Pro API, free Kimi K3 API, GLM 5.3 Flash free, NVIDIA NIM free tier, OpenRouter free limits, OpenAI-compatible free API, SWE-bench Verified free models, multi-model routing.

---

## 📌 Table of Contents

- [Overview](#overview)
- [What OmniRoute Is and How Combos Work](#what-omniroute-is-and-how-combos-work)
- [Use It in Any System](#use-it-in-any-system)
- [Where It Fits and Where It Does Not](#where-it-fits-and-where-it-does-not)
- [The Power Table](#the-power-table)
- [The 12 Combos at a Glance](#the-12-combos-at-a-glance)
- [How to Read the Combo Cards](#how-to-read-the-combo-cards)
- [Scoring Method and Limits](#scoring-method-and-limits)
- [Corrections to Common Advice](#corrections-to-common-advice)
- [One-Time Credits and the Cheapest Paid Lane](#one-time-credits-and-the-cheapest-paid-lane)
- [Excluded Lanes](#excluded-lanes)
- [Still Unverified](#still-unverified)
- [Test It Yourself](#test-it-yourself)
- [For AI Agents](#for-ai-agents)
- [FAQ](#faq)
- [Sources](#sources)
- [License and Usage](#license-and-usage)
- [Connect](#connect)

---

## Overview

Most "free LLM API" lists give you a provider name and a link. This repository does something narrower and more useful for anyone who runs **more than one model behind a gateway**: it arranges free models into **12 failover-ordered combos** — **P1–P4 Powerful, M1–M4 Medium, L1–L4 Low** — with 50 legs in total. Each combo is a chain: when one leg hits a quota or an error, the gateway moves on to the next.

Every leg carries four things most lists omit — a score from **one benchmark harness**, the **real recurring limit**, a **data-use note**, and a **verification status** — so the weak spots are visible instead of hidden.

**Who it is for:** anyone connecting models to agents, automations (n8n, scripts), chatbots or prototypes through a gateway or fallback chain, who wants free capacity *with a backup plan* — not only coding agents.

**What stands out in this snapshot**

- **DeepSeek V4 Pro scores 96.4%** on Vals SWE-bench Verified — the best of any free model mapped here — and it is free on **two separate pools** (Logfare and Qoder).
- **Kimi K3 (93.4%)** is free on the same two pools; **GLM-5.3-Flash (92.0%)** is free through NVIDIA and Cloudflare, but **paid** on Z.AI's own API.
- **Not all "free" is equal.** Several of the strongest legs may log or train on your prompts — they are marked 📝 and must never see private code or customer data.
- **Some popular advice is already stale** — for example OpenRouter's free tier is 50 requests/day, not 200, and Cerebras is a one-time credit, not a recurring one. See [Corrections to Common Advice](#corrections-to-common-advice).
- **Antigravity's free Claude is deliberately excluded:** its terms prohibit third-party access, and suspensions are documented.

## What OmniRoute Is and How Combos Work

[OmniRoute](https://github.com/cheaper-inference/OmniRoute) is an open-source (MIT) AI gateway: one OpenAI-compatible endpoint in front of hundreds of providers (394 in the v3.8.54 registry). A **combo** is a named chain of models with a routing strategy. You call the combo like a single model; the gateway handles retries, quota awareness and fallback.

```mermaid
flowchart LR
    A["Your app, agent or script"] -->|"one endpoint · one API key"| B{{"OmniRoute gateway"}}
    B --> C["Combo, e.g. p1-frontier-reasoning"]
    C --> D["Leg 1: logfare/deepseek-v4-pro"]
    D -. "503 / quota / error" .-> E["Leg 2: if/deepseek-v4-pro"]
    E -. "fails or exhausted" .-> F["Leg 3, Leg 4 ..."]
```

This repository is the missing piece in the middle: **which legs to put in which combo, and in what order.**

## Use It in Any System

1. **Run OmniRoute** — by default it serves an OpenAI-compatible API at `http://localhost:20128/v1` (see the [OmniRoute docs](https://github.com/cheaper-inference/OmniRoute) for installation and for adding provider accounts).
2. **Create a combo** in the OmniRoute dashboard and paste the leg IDs from a combo card in this repo, in the listed order. Each card has a copy-ready block.
3. **Point any OpenAI-compatible client** at the gateway and use the combo's name as the `model`.

```python
from openai import OpenAI

client = OpenAI(base_url="http://localhost:20128/v1", api_key="YOUR_OMNIROUTE_KEY")
reply = client.chat.completions.create(
    model="p1-frontier-reasoning",   # the combo name you created
    messages=[{"role": "user", "content": "Summarise this changelog in 3 bullets."}],
)
print(reply.choices[0].message.content)
```

Anything that accepts a custom OpenAI base URL works the same way — agent frameworks, scripts, chat UIs, or n8n (OpenAI credentials with a custom base URL). Exact setup steps depend on your OmniRoute version; follow its docs.

> ⚠️ Muse legs (`oc/muse-spark-*`) are served through the **Responses API only** — `chat/completions` returns empty content for them.

## Where It Fits and Where It Does Not

| Use case | Verdict | Why |
|---|---|---|
| Open-source or public code, prototypes, learning, experiments | ✅ Good fit | Low stakes; free capacity with fallback is the point |
| Internal automations on non-sensitive text (summaries, routing, classification) | 🟡 Check the data note per leg | Some legs log or train on prompts |
| Private code, customer data, credentials, personal data | ❌ Avoid every 📝 leg | Free routes may log requests or use them for training |
| Production workloads that need an SLA | ❌ Not recommended | Free tiers can throttle, change or disappear; outages (e.g. 503s) have been observed |
| Heavy daily volume | ⚠️ Plan for caps | Several pools publish no cap — see [FAQ](#faq) |

Rankings use a **software-engineering benchmark**. It is a proxy for general capability, not a guarantee for writing, extraction or chat quality — test on your own task.

## The Power Table

Vals.ai SWE-bench Verified, one harness, results dated 2026-09-01. Vendor-reported numbers use different setups and are not mixed in.

| # | Model | Vals score | Free route(s) | Notes |
|---|---|---|---|---|
| 1 | **DeepSeek V4 Pro 0813** | **96.4%** | `logfare/deepseek-v4-pro`<br>`if/deepseek-v4-pro` | 1M context. Best score of any free model mapped. Free routes may log prompts (see combo cards). |
| 2 | **GLM 5.3** | **95.4%** | — no free route | Paid only — no free route. Do not count it as free; only its Flash variant is free. |
| 3 | **Kimi K3** | **93.4%** | `logfare/kimi-k3`<br>`if/kimi-k3` | Native 1M context; typically 256K on hosted endpoints. |
| 4 | **GLM 5.3 Flash** | **92.0%** | `nvidia/z-ai/glm-5.3-flash`<br>`cloudflare-ai/@cf/zai-org/glm-5.3-flash` | Paid on Z.AI direct ($0.15 / $0.50 per 1M tokens); free only through NVIDIA and Cloudflare. |
| 5 | **DeepSeek V4 Flash 0731** | **88.8%** | `nvidia/deepseek-ai/deepseek-v4-flash-0731` | SenseNova pool is provisional. |
| 6 | **Muse Spark 1.2 (xhigh)** | **86.6%** | `oc/muse-spark-1.2-contributor-free` | Trains on prompts. Served via OpenCode Zen (ToS-flagged, fragile). No Vals score exists for 1.3 — do not transfer this number. |
| 7 | **Qwen3.8 27B** | **86.0%** | `openference (limits unverified)` | Not in any combo — verification pending. |
| 8 | **Qwen3.8 Max (0902)** | **85.6%** | `if/qwen3.8-max-preview` | Qoder pool. |
| 9 | **GLM 5.2** | **82.8%** | `logfare/glm-5.2`<br>`if/glm-5.2`<br>`nvidia/z-ai/glm-5.2` |  |
| 10 | **Gemini 3.8 Flash** | **80.0%** | `gemini/gemini-3.8-flash` | Baseline anchor. 20 RPD supplied by the author; exact free RPD unverified. 1M context. |
| 11 | **Kimi K2.7 Code** | **78.2%** | `if/kimi-k2.7-code` | Qoder pool. |
| 12 | **Claude Opus 4.6** | **78.2%** | — no free route | Only via Antigravity — ToS risk, being removed 2026-11-30. Excluded (L4). |
| 13 | **Claude Sonnet 4.6** | **77.4%** | — no free route | Only via Antigravity — ToS risk, being removed 2026-11-30. Excluded (L4). |
| 14 | **GLM 5.1** | **76.4%** | `nvidia/z-ai/glm-5.1` | NVIDIA trial pool. |
| 15 | **GLM 4.7** | **69.4%** | `glm-cn/glm-4.7-flash` | Permanently free, no published cap. |
| 16 | **Nemotron 3 Ultra** | **69.0%** | `oc/nemotron-3-ultra-free`<br>`Kilo Gateway` | Baseline anchor. Duplicate routes — adds no new capacity, fallback only. |
| 17 | **DeepSeek V3.2** | **67.6%** | `kr/deepseek-3.2` | Kiro's tiny pool (~25K tokens/month) — emergency only (L4). |
| 18 | **Mistral Medium 3.5** | **66.4%** | `mistral/mistral-medium-3-5` | Probe first (Issue #16279). Deprecated 2026-10-31, retires 2027-04-30. Vendor-reported 77.6% is a different setup. |

**No Vals score (never given a sibling's number):** Muse Spark 1.3, DeepSeek V4.1 Flash, Qwen3-32B, Qwen3-235B, Qwen3-Next-80B, Kimi K3.1 Pro, Mistral Large 4, MiniMax M3, LongCat 2.5, SenseNova 6.8 Flash Lite, and the rest of Zen's rotating models (except Nemotron).

> **Baseline anchors.** This mapping was designed around two models the author already runs — **Nemotron 3 Ultra (69.0%)** and **Gemini 3.8 Flash (80.0%)**. New legs do not replace them: Powerful legs sit above, Medium and Low legs sit beside.

## The 12 Combos at a Glance

| Combo | Name | Legs | Highest score | Status | Details |
|---|---|---:|---:|---|---|
| **P1** | Frontier Reasoning | 4 | 96.4% | new | [P1 card](combos-powerful.md#p1-frontier-reasoning) |
| **P2** | Flash Frontier | 6 | 92.0% | new | [P2 card](combos-powerful.md#p2-flash-frontier) |
| **P3** | Muse + Qwen Frontier | 4 | 86.6% | new | [P3 card](combos-powerful.md#p3-muse--qwen-frontier) |
| **P4** | Resilient (no Logfare/Qoder) | 5 | 92.0% | new | [P4 card](combos-powerful.md#p4-resilient-no-logfareqoder) |
| **M1** | Qwen / Kimi Code | 4 | 85.6% | new | [M1 card](combos-medium.md#m1-qwen--kimi-code) |
| **M2** | Steady GLM / Gemini | 4 | 80.0% | carried + corrected | [M2 card](combos-medium.md#m2-steady-glm--gemini) |
| **M3** | Zen Rotating Pool | 6 | unscored | new | [M3 card](combos-medium.md#m3-zen-rotating-pool) |
| **M4** | SenseNova Beta + ModelScope Spillover | 4 | 96.4% | new · all provisional | [M4 card](combos-medium.md#m4-sensenova-beta--modelscope-spillover) |
| **L1** | Kilo + OC Rotating + LongCat | 3 | unscored | carried | [L1 card](combos-low.md#l1-kilo--oc-rotating--longcat) |
| **L2** | OpenRouter :free + Pollinations | 4 | unscored | carried + corrected | [L2 card](combos-low.md#l2-openrouter-free--pollinations) |
| **L3** | Mistral Disputed + Vibe Side Lane | 2 | unscored | new | [L3 card](combos-low.md#l3-mistral-disputed--vibe-side-lane) |
| **L4** | Opt-in Risky / Excluded | 4 | unscored | new · not in default combos | [L4 card](combos-low.md#l4-opt-in-risky--excluded) |

Details, leg-by-leg limits and copy-ready ID blocks: [Powerful (P1–P4)](combos-powerful.md) · [Medium (M1–M4)](combos-medium.md) · [Low (L1–L4)](combos-low.md) · machine-readable: [`combos.json`](combos.json).

## How to Read the Combo Cards

| Badge | Meaning |
|---|---|
| ✅ | Verified in the 21 Nov 2026 round |
| 🔁 | Carried over from an earlier round — **not re-probed** in this one |
| 🧪 | Provisional — the model ID, limit or both are unconfirmed |
| 🔍 | Probe first — disputed or unverified against the current registry |
| 📝 | Prompts may be logged or used for training — never send private data |
| ⚠️ | Terms-of-service risk |

## Scoring Method and Limits

**Design rules**

- **One benchmark, one harness.** Every score is Vals.ai SWE-bench Verified (2026-09-01; the board has been archived as saturated).
- **A leg needs two things:** a same-harness score *and* a genuine recurring free limit.
- **Same model on two providers = two pools = two legs.** Shared pools (NVIDIA, Cloudflare, Qoder) are noted so they are counted once.
- **`tos: avoid` providers** (OmniRoute's own flag) are kept out of the default combos. **One deliberate exception:** OpenCode Zen (`oc/`) is ToS-flagged and fragile, but it is the only source of the Muse legs and the key-less pool, so its legs appear in P3, P4, M3 and L1 with a ⚠️ note — leave them out if you want a strictly clean setup.
- **One-time credits never become recurring legs.**
- **Unscored models never inherit a sibling's score** — Muse Spark 1.3 is not 1.2, V4.1 Flash is not V4 Flash, Qwen3-32B is not Qwen3.8 27B.

**Limits you should know about**

- Vals reports confidence intervals (for example ±0.83 on DeepSeek V4 Pro), so **gaps of one or two points are not meaningful.**
- A score belongs to the **checkpoint Vals tested** (DeepSeek V4 Pro "0813"). Whether a free endpoint's `deepseek-v4-pro` alias serves that exact build has **not been verified**.
- SWE-bench Verified measures software-engineering tasks only — one lens, not the whole picture.
- **Speed, latency and reliability are not scored**, apart from outages noted on specific legs.
- Free listings, limits and model IDs are controlled by the providers and change.

## Corrections to Common Advice

| Often repeated | What the research found |
|---|---|
| OpenRouter free = 200 requests/day | **50/day** on a zero-credit account; 1,000/day after a one-time $10 top-up (OmniRoute's registry note still says 200) |
| Cerebras gives 1M tokens/day, recurring | **One-time $5 credit** — payment method required, expires in 30 days |
| NVIDIA NIM serves DeepSeek V4 Pro | **Retired** (HTTP 410) — use `deepseek-v4-flash-0731` there instead |
| GLM-5.3-Flash is free on Z.AI direct | **Paid** there ($0.15 / $0.50 per 1M tokens); free only via NVIDIA and Cloudflare |
| Mistral API free tier ≈ 1.00B tokens/month | **Disputed** (Issue #16279) — probe before budgeting |
| Qwen OAuth still has a free tier | **Deprecated** — free tier closed 2026-04-15 |
| OpenCode Zen has 10 free models | Vendor page lists **12** (2026-11-21); the list rotates and removed IDs return 401 |
| Antigravity is safe through third-party tools | Its terms **prohibit** it, and suspensions are documented |

Some third-party setup guides still repeat the stale Cerebras, OpenRouter and NVIDIA-V4-Pro claims — check them against this table.

## One-Time Credits and the Cheapest Paid Lane

One-time credits are for burning once. **Never design around them** and never put them in a recurring combo.

| Source | What you get |
|---|---|
| `cerebras/*` | One-time $5 signup credit · payment method required · expires in 30 days |
| `deepseek/*` direct | One-time 5M tokens · expires after 30 days |
| `scaleway` (`scw/`) | One-time 1M free tokens on new accounts (Qwen3 235B — unscored; Llama 70B) |
| `qoder` signup | ~1M tokens, on top of the recurring Community Edition pool |
| `glm-cn` signup | +20M tokens |
| `doubao` | One-time ~15M credits (`tos: ambiguous`) |
| OpenRouter deposit unlock | One-time $10 lifts `:free` from 50 to 1,000 RPD (+~24M tokens/month) — **the cheapest recurring unlock in this report** |

**Cheapest paid lane:** `meta-api/muse-spark-1.3-contributor` — $0.10 in / $0.20 out per 1M tokens, 100 RPM / 3M TPM, roughly **$0.007** for a 60k-in / 4k-out task. It is a custom OpenAI-compatible registration (base `https://api.meta.ai/v1`). It trains on prompts, so it is never a clean leg and never for private code. The contributor tier is offered only in selected countries — availability from Bangladesh is unverified.

## Excluded Lanes

These are **not** in any default combo. They are listed in [L4](combos-low.md) so that leaving them out is a conscious decision.

| Lane | Why it is excluded |
|---|---|
| **Antigravity** (`agy/*`) | Terms §6 prohibits third-party access; account suspensions documented in Feb and Nov 2026; Claude models removed 2026-11-30 |
| **Muse Spark Web** (`ms-web`) | Meta's terms prohibit automated access; cookie route, emulated tools — fragile |
| **Kiro** (`kr/*`) | ~25K tokens/month in total; ToS flagged — emergency use only |
| **Trae** (`tr/auto`) | MarsCode's successor; no verified model list or limits — provisional only |
| **Mistral Vibe Code** | Not an OmniRoute provider — a side lane in Vibe's own CLI/IDE |

Also kept out of the combos: Cerebras and DeepSeek-direct (one-time credits), `nvidia/…/deepseek-v4-pro` (HTTP 410), Qwen OAuth (deprecated), ERNIE (real-name authentication), Doubao (one-time credit), Hunyuan-lite (weak/unscored for coding) MiniMax M3 (free on Logfare and Qoder, but no Vals score), Muse Code (`mc/`) and command-code (paid subscriptions, not free), `y-api` (no such provider in OmniRoute), and upstreams found only on FreeLLMAPI (APINex, BazaarLink, ElectronHub, Inferbase, Router9, AMD Radeon Cloud — not OmniRoute built-ins). `nvidia/moonshotai/kimi-k3` is held back until probed, because the Kimi NIM retirement is unverified.

## Still Unverified

Nothing below was filled in by guesswork. Confirm in the live catalog before relying on it.

<details>
<summary><b>Open questions from the 21 Nov 2026 round (click to expand)</b></summary>

- Per-provider tool-calling flags for agy, kiro, logfare, qoder, nvidia, glm-cn, groq, openrouter and gemini (the registry documents tool-calling only for its no-auth and web-cookie providers).
- Exact `openrouter/*:free` IDs for DeepSeek V4 Flash, Qwen, GLM and Muse Spark on v3.8.54 — confirm in the live `/v1/models`.
- Whether `nvidia/moonshotai/kimi-k3` still answers for free after the Kimi NIM retirement.
- Qoder's exact daily cap; Logfare's exact rate limit (if any); Groq `qwen3-32b` context window.
- Gemini 3.8 Flash's exact free RPD from primary Google docs (20 RPD is supplied by the author).
- Trae (`tr/`) model list, free limits and proxy terms; Mistral Vibe Code's current phone-verification rules; Bangladesh availability of Kiro Free, Trae Free, Mistral Vibe Free and the Muse contributor tier.
- FREE_TIERS.md is v3.8.50 while the registry is v3.8.54, so token totals and model counts may have drifted — the live catalog (`GET /api/models/catalog`, or the dashboard) is authoritative at runtime.
- The state of the Mistral API free tier after Issue #16279 — can new free accounts still call large/medium models, and does Vibe keep working if the API is throttled?
- Whether `meta/muse-spark-1.3-contributor:free` is in OpenRouter's own free collection or Kilo Gateway's free rotation; whether the "$20 free credit on new Meta accounts" claim is true.
- SenseNova: the exact `sensenova/<model>` IDs, which cap figure is current (60,000 credits/5h vs 1,500 calls/5h), and whether sign-up works from outside China. An independent latency tracker lists SenseNova's Token Plan as a free tier with no announced end date.
- ModelScope's DeepSeek V4 model ID and free limit; Cohere's and Novita's free tiers in the v3.8.54 registry; Reka's $10/month recurring credit on v3.8.54.
- Legs marked 🔁 rest on earlier rounds' records and were **not re-probed** this session.

</details>

## Test It Yourself

1. **Confirm the model ID** exists in your OmniRoute catalog (Dashboard → Providers, or `GET /api/models/catalog`).
2. **Run a few real prompts through each leg on its own** before trusting the chain.
3. **Read the provider's current terms and data policy** — especially for any 📝 leg.
4. **Re-check limits against the date** in the snapshot box; free tiers move in both directions.
5. **Never send secrets or private data** to a 📝 leg.

## For AI Agents

[`AGENTS.md`](AGENTS.md) and [`combos.json`](combos.json) are written so an AI assistant can read this repository and set up a combo for you. Example prompt:

> *Read AGENTS.md and combos.json in https://github.com/muhammadantor/omniroute-free-llm-combos, then help me create combo P4 in my OmniRoute. Check each model ID against my live catalog first and warn me about 📝 legs.*

## FAQ

**Is this an official OmniRoute project?** No. It is an independent, unofficial research resource and is not affiliated with OmniRoute or any provider listed.

**Why only one benchmark?** Mixing numbers from different harnesses is misleading. Vals.ai SWE-bench Verified is the only same-harness source that covers these models. It is a coding benchmark, so treat it as one lens.

**Can I use these legs for customer data?** Not the 📝 ones. Several free routes log requests or train on prompts; for sensitive data use a paid tier with clear no-training terms.

**How many tokens per day will I really get?** Nobody can say honestly for Logfare or Qoder — neither publishes a cap. Hard ceilings that *are* published: NVIDIA 10,000 requests/day (shared), Cloudflare ~10,000 neurons/day (shared), OpenRouter 50 requests/day per account (one widely used list says it is shared across `:free` models). If Logfare or Qoder tighten, the Powerful tier falls back to P4 — the NVIDIA and Cloudflare ceilings plus Zen and Gemini.

**Why do some legs have no score?** They are not on the Vals board. Unscored models are included only when useful, and never borrow a sibling's number.

**Will this stay current?** It is a dated snapshot. Each re-verification is recorded in the [CHANGELOG](CHANGELOG.md). Always check the date.

**Why is Antigravity not in the combos?** Its terms prohibit third-party access, accounts have been suspended for it, and its free Claude models are being removed on 2026-11-30.

## Sources

Every figure and claim traces to a source below, as cited in the research round of 21 Nov 2026. The primary Vals.ai leaderboard was also consulted directly.

<details>
<summary><b>Full source list (click to expand)</b></summary>

**OmniRoute**

- [Provider registry (PROVIDER_REFERENCE.md)](https://github.com/cheaper-inference/OmniRoute/blob/main/docs/reference/PROVIDER_REFERENCE.md)
- [Free tiers catalog (FREE_TIERS.md)](https://github.com/cheaper-inference/OmniRoute/blob/main/docs/reference/FREE_TIERS.md)
- [Free tiers guide](https://omniroute.hagicode.com/en-US/getting-started/free-tiers-guide/)
- [OmniRoute repository](https://github.com/cheaper-inference/OmniRoute)
- [PR #9347](https://github.com/cheaper-inference/OmniRoute/pull/9347)
- [PR #7188](https://github.com/cheaper-inference/OmniRoute/pull/7188)
- [PR #2508](https://github.com/cheaper-inference/OmniRoute/pull/2508)
- [PR #10874](https://github.com/cheaper-inference/OmniRoute/pull/10874)
- [Issue #10867](https://github.com/cheaper-inference/OmniRoute/issues/10867)
- [PR #10987 (Logfare probe)](https://github.com/cheaper-inference/OmniRoute/pull/10987)
- [Issue #16279 (Mistral free tier)](https://github.com/cheaper-inference/OmniRoute/issues/16279)
- [Issue #2485 (SenseNova)](https://github.com/cheaper-inference/OmniRoute/issues/2485)
- [PR #516 (Scaleway / LongCat / Pollinations)](https://github.com/cheaper-inference/OmniRoute/pull/516)
- [Qoder model list (USER_GUIDE)](https://github.com/natizh/omniroute/blob/HEAD/docs/guides/USER_GUIDE.md)

**Benchmarks**

- [Vals.ai — SWE-bench Verified leaderboard (primary)](https://www.vals.ai/benchmarks/swebench)
- [llmbenchmark.ai — Vals SWE-bench](https://llmbenchmark.ai/benchmarks/vals-swe-bench)
- [benchleader.com — Vals SWE-bench](https://www.benchleader.com/benchmarks/vals_swebench)
- [Mistral Medium 3.5 — Vals](https://www.benchleader.com/models/mistral-medium-3-5)
- [Muse Spark 1.2 — Vals](https://www.benchleader.com/models/muse-spark-1-2)

**Antigravity**

- [Pricing](https://antigravity.google/pricing)
- [Models](https://antigravity.google/docs/models/)
- [Plans](https://antigravity.google/docs/plans/)
- [Terms (§6)](https://antigravity.google/terms)
- [Removal-date history (enjoy.dev)](https://enjoy.dev/blog/antigravity-claude-november-2/)
- [cortexkit/antigravity-auth — Issue #74](https://github.com/cortexkit/antigravity-auth/issues/74)
- [Google AI Forum — 403 TOS_VIOLATION thread](https://discuss.ai.google.dev/t/request-for-manual-review-antigravity-account-disabled-403-tos-violation/198675)
- [Indian Express report](https://indianexpress.com/article/technology/artificial-intelligence/google-bans-antigravity-users-openclaw-10547187/)

**Providers and models**

- [OpenCode Zen docs](https://opencode.ai/docs/zen/)
- [Kiro pricing](https://kiro.dev/pricing/)
- [NVIDIA NIM — V4 Pro retirement / Kimi (GENesis commit)](https://github.com/wingedguardian/genesis-agi/commit/8b15ca63f97ce3dbc1b012e0fe3a914e307f1aea)
- [DeepSeek V4 specification (arXiv)](https://arxiv.org/html/2606.19348v1)
- [Kimi K3 (cogfoundry)](https://www.cogfoundry.ai/en/models/moonshot/kimi-k3/)
- [GLM pricing tracker](https://freellmapi.link/models/glm)
- [Gemini 3.8 Flash model card (DeepMind)](https://deepmind.google/models/model-cards/gemini-3-8-flash/)
- [MarsCode → Trae (baipiaoji)](https://baipiaoji.com/en/c/coding)
- [ByteDance report, Sept 2026 (Locoroo)](https://locoroo.net/reports/2026-september/bytedance)
- [Trae (aicentralresources)](https://www.aicentralresources.com/tool/trae)
- [Mistral Vibe configuration docs](https://docs.mistral.ai/vibe/code/cli/configuration)
- [Muse Spark on models.opencode.ai](https://models.opencode.ai/models/meta/muse-spark-1.2/)
- [Free Muse Spark API (freeinference.dev)](https://freeinference.dev/free-muse-spark-api/)
- [AutoOS models doc](https://github.com/ch3fulrich/autoos/blob/HEAD/docs/models.md)
- [SenseNova (recatools)](https://recatools.com/ai-directory/sensenova-sensetime/)
- [Free LLM API latency tracker (llmlatency.dev)](https://llmlatency.dev/free-llm-api)
- [OpenRouter — free models collection](https://openrouter.ai/collections/free-models)

</details>

## License and Usage

The text and data in this repository are published under **[Creative Commons Attribution 4.0 (CC BY 4.0)](LICENSE)** — you may share and adapt them, including commercially, as long as you credit **Muhammad Antor / AutomateIQ Labs** and link back.

**Disclaimer.** This is an independent research snapshot. It is not affiliated with, endorsed by or sponsored by OmniRoute, Diego Souza, Cheaper Inference or any provider named here; all names and trademarks belong to their owners. Information is provided "as is" without warranty — free tiers, limits and terms change, and you are responsible for complying with each provider's terms. Nothing here is legal advice.

## Connect

<div align="center">

**Muhammad Antor** — AI Automation Engineer & Founder, AutomateIQ Labs 🇧🇩

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/muhammad-antor)
[![Facebook](https://img.shields.io/badge/AutomateIQ_Labs-Follow-1877F2?style=for-the-badge&logo=facebook)](https://www.facebook.com/automateiq.labs/)
[![WhatsApp](https://img.shields.io/badge/WhatsApp-Message-25D366?style=for-the-badge&logo=whatsapp&logoColor=white)](https://wa.me/8801959884930)
[![GitHub](https://img.shields.io/badge/GitHub-Follow-181717?style=for-the-badge&logo=github)](https://github.com/muhammadantor)
[![Email](https://img.shields.io/badge/Email-Hire_Me-EA4335?style=for-the-badge&logo=gmail)](mailto:muhammadantor71@gmail.com)
[![Instagram](https://img.shields.io/badge/Instagram-Follow-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://www.instagram.com/automateiq.labs/)

</div>

---

<div align="center">

*Independent research by AutomateIQ Labs — a dated snapshot shared for the community. Verify before you depend on it.*

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=100&section=footer" width="100%"/>

</div>
