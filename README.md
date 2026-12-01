<!--
SEO keyword block (not rendered visually, indexed by search & LLM crawlers):
OmniRoute free models, OmniRoute combos, OmniRoute free LLM combos, free LLM API gateway, free AI model fallback chain,
LLM failover combo, free DeepSeek V4 Pro API, free Kimi K3 API, free GLM 5.3 API, free GLM 5.3 Flash API, NVIDIA NIM free tier,
Cloudflare Workers AI free tier, OpenRouter free models limits, OpenAI-compatible free API, free coding model API,
free LLM router, SWE-bench Verified free models, multi-model routing free tier, free AI models ranked, AutomateIQ Labs,
max-hard, max-master, xKiro free models, Onomeo free models, free Qwen3.8 API, free Nemotron API.
-->

<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=200&section=header&text=OmniRoute%20Free%20LLM%20Combos&fontSize=38&fontColor=fff&animation=twinkling&fontAlignY=35&desc=Failover-Ordered%20Free%20Model%20Legs%20%7C%20Benchmarked%20%7C%20v2%20%C2%B7%2029%20Nov%202026&descAlignY=57&descAlign=50"/>

![Researched](https://img.shields.io/badge/Researched-21%20Nov%202026%20%C2%B7%20v2%2029%20Nov%202026-8B5CF6?style=for-the-badge)
![OmniRoute](https://img.shields.io/badge/OmniRoute-v3.8.54%20registry-6D28D9?style=for-the-badge)
![Benchmark](https://img.shields.io/badge/Benchmark-Vals%20SWE--bench%20Verified-0EA5E9?style=for-the-badge)
![Combos](https://img.shields.io/badge/Combos-17-brightgreen?style=for-the-badge)
![Legs](https://img.shields.io/badge/Legs-192-blue?style=for-the-badge)
![License](https://img.shields.io/badge/License-CC%20BY%204.0-F59E0B?style=for-the-badge)
![Unofficial](https://img.shields.io/badge/Unofficial-Not%20Affiliated-red?style=for-the-badge)
![Maintained by](https://img.shields.io/badge/Maintained%20by-AutomateIQ%20Labs-black?style=for-the-badge)

<br/>

[![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=17&pause=1000&color=8B5CF6&center=true&vCenter=true&random=false&width=750&lines=Free+LLM+Combos+for+OmniRoute+%F0%9F%A7%AD;17+Failover-Ordered+Combos+%C2%B7+192+Legs+%E2%9A%99%EF%B8%8F;One+Benchmark+%C2%B7+One+Harness+%C2%B7+Dated+Nov+2026+%F0%9F%93%8A;Test+Before+You+Trust+%C2%B7+Free+Tiers+Change+Fast+%E2%9A%A0%EF%B8%8F)](https://git.io/typing-svg)

<br/>

**A researched, dated map of the free model capacity you can route through an OmniRoute gateway — arranged into failover-ordered combos, scored on one benchmark, with the limits, data-use notes and open questions left visible. Built by AutomateIQ Labs.**

<br/>

> 📌 **This is an independent research snapshot, not a guarantee.** Free tiers change without notice — legs can vanish, caps can shrink, terms can change. Every leg carries a verification status; probe each one yourself before you depend on it. See [Test It Yourself](#test-it-yourself).

> ✅ **v2 (29 Nov 2026) — MY-SIDE FINAL.** This replaces the v1 mapping (12 combos, 21 Nov 2026). Absolute final only after the owner's probe round, including the tool-call probe (T-16) — until a leg answers **with a tool call through OmniRoute**, it is "verified free at the provider, unproven through the gateway".

</div>

> 🗓️ **Snapshot facts**
>
> | | |
> |---|---|
> | **Researched and verified** | 21 Nov 2026 |
> | **v2 final decision list** | 29 Nov 2026 (audit-clean v2) |
> | **OmniRoute registry** | v3.8.54 (generated 2026-11-16, 394 providers) |
> | **Benchmark** | Vals.ai SWE-bench Verified — results dated 2026-09-01 (one harness for every score) |
> | **Free-tier catalog cross-checked** | FREE_TIERS.md v3.8.50 (2026-10-18) |
> | **Update policy** | Re-verified and re-dated in the [CHANGELOG](CHANGELOG.md) — check the date before trusting a number |

**Core keywords:** OmniRoute free models, OmniRoute combos, free LLM API gateway, LLM failover chain, free DeepSeek V4 Pro API, free Kimi K3 API, free GLM 5.3 API, GLM 5.3 Flash free, NVIDIA NIM free tier, OpenRouter free limits, OpenAI-compatible free API, SWE-bench Verified free models, multi-model routing.

---

## 📌 Table of Contents

- [Overview](#overview)
- [What OmniRoute Is and How Combos Work](#what-omniroute-is-and-how-combos-work)
- [Use It in Any System](#use-it-in-any-system)
- [Where It Fits and Where It Does Not](#where-it-fits-and-where-it-does-not)
- [The Power Table](#the-power-table)
- [The 17 Combos at a Glance](#the-17-combos-at-a-glance)
- [How to Read the Combo Cards](#how-to-read-the-combo-cards)
- [Scoring Method and Limits](#scoring-method-and-limits)
- [Ceiling — Pools Counted Once](#ceiling--pools-counted-once)
- [Corrections to Common Advice](#corrections-to-common-advice)
- [One-Time Credits](#one-time-credits)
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

Most "free LLM API" lists give you a provider name and a link. This repository does something narrower and more useful for anyone who runs **more than one model behind a gateway**: it arranges free models into **17 failover-ordered combos** — **C1–C17** — with **192 legs** in total, across **33 providers**. Each combo is a chain: when one leg hits a quota or an error, the gateway moves on to the next.

Every leg carries four things most lists omit — a score from **one benchmark harness**, the **real recurring limit**, a **data-use note**, and a **verification status** — so the weak spots are visible instead of hidden.

**Who it is for:** anyone connecting models to agents, automations (n8n, scripts), chatbots or prototypes through a gateway or fallback chain, who wants free capacity *with a backup plan* — not only coding agents.

**What stands out in this snapshot**

- **GLM 5.3 scores 95.4%** on Vals SWE-bench Verified and is **free on Onomeo** (`onomeo/glm-5.3`, 30 calls/5h shared pool) — the strongest free default anchor in v2.
- **DeepSeek V4 Pro (96.4%) and Kimi K3 (93.4%) are conditional-only in v2** — they sit behind gates (C13 ModelScope real-name verification, C14 SenseNova public beta), not in any default combo. There is no verified-free recurring API leg for either as a default anchor.
- **Not all "free" is equal.** Several of the strongest legs may log or train on your prompts — they are marked 📝 and must never see private code or customer data. The only private-data lane is **max-private (C6)** — and it is never nested into max-master.
- **Some popular advice is already stale** — for example OpenRouter's free tier is 50 requests/day, not 200; Onomeo's `glm-5.3-flash` is **paid**, not the same as free `glm-5.3`; and NVIDIA's direct free tier is blocked in Bangladesh. See [Corrections to Common Advice](#corrections-to-common-advice).
- **OpenCode Zen is entirely out of v2** — Zen's free models return 403 to third-party clients since 17 Sep 2026. **Mistral's direct free tier and xKiro legs are out** — the free tier is disputed on Mistral's own pages; one Mistral model survives via MegaNova (unscored, C16).

## What OmniRoute Is and How Combos Work

[OmniRoute](https://github.com/cheaper-inference/OmniRoute) is an open-source (MIT) AI gateway: one OpenAI-compatible endpoint in front of hundreds of providers (394 in the v3.8.54 registry). A **combo** is a named chain of models with a routing strategy. You call the combo like a single model; the gateway handles retries, quota awareness and fallback.

```mermaid
flowchart LR
    A["Your app, agent or script"] -->|"one endpoint · one API key"| B{{"OmniRoute gateway"}}
    B --> C["Combo, e.g. max-hard"]
    C --> D["Leg 1: onomeo/glm-5.3"]
    D -. "503 / quota / error" .-> E["Leg 2: unorouter/glm-5.3-flash:free"]
    E -. "fails or exhausted" .-> F["Leg 3, Leg 4 ..."]
```

This repository is the missing piece in the middle: **which legs to put in which combo, and in what order.**

**Context-preserving fallback:** when a combo exhausts, switch to the next combo in the same family (hard → code → fast → overflow via max-master) and re-attach working context (last good summary + open files). Never fall through to max-private on client data, and never to a conditional combo (C13/C14) without the gate already passed.

## Use It in Any System

1. **Run OmniRoute** — by default it serves an OpenAI-compatible API at `http://localhost:20128/v1` (see the [OmniRoute docs](https://github.com/cheaper-inference/OmniRoute) for installation and for adding provider accounts).
2. **Create a combo** in the OmniRoute dashboard and paste the leg IDs from a combo card in this repo, in the listed order. Each card has a copy-ready block.
3. **Point any OpenAI-compatible client** at the gateway and use the combo's name as the `model`.

```python
from openai import OpenAI

client = OpenAI(base_url="http://localhost:20128/v1", api_key="YOUR_OMNIROUTE_KEY")
reply = client.chat.completions.create(
    model="max-hard",   # the combo name you created
    messages=[{"role": "user", "content": "Summarise this changelog in 3 bullets."}],
)
print(reply.choices[0].message.content)
```

Anything that accepts a custom OpenAI base URL works the same way — agent frameworks, scripts, chat UIs, or n8n (OpenAI credentials with a custom base URL). Exact setup steps depend on your OmniRoute version; follow its docs.

**Import order matters:** import the **16 flat combos FIRST, then max-master** (C17 refs max-hard, max-code, max-fast and max-overflow — a ref to a missing combo contributes zero targets).

**Re-pull every provider's roster at import** — OpenRouter, Kilo, xKiro, UnoRouter, Naga and Routeway churn weekly. The live OmniRoute catalog (`GET /api/models/catalog`, or the dashboard) is authoritative at runtime.

> ⚠️ **No `gemini-2.5-flash` anywhere** — deprecated, auto-routes to 3.5 Flash-Lite from 1 Dec 2026. Replace any `gemini-2.5-flash` strings in settings before that date.

## Where It Fits and Where It Does Not

| Use case | Verdict | Why |
|---|---|---|
| Open-source or public code, prototypes, learning, experiments | ✅ Good fit | Low stakes; free capacity with fallback is the point |
| Internal automations on non-sensitive text (summaries, routing, classification) | 🟡 Check the data note per leg | Some legs log or train on prompts |
| Private code, customer data, credentials, personal data | ⚠️ Only max-private (C6) | And never nested into max-master; re-read each provider's terms before client work |
| Production workloads that need an SLA | ❌ Not recommended | Free tiers can throttle, change or disappear; outages (e.g. 503s) have been observed |
| Heavy daily volume | ⚠️ Plan for caps | Realistic ceiling is ~30 refactors/day on paper, ~20/day high-confidence — see [Ceiling](#ceiling--pools-counted-once) |

Rankings use a **software-engineering benchmark**. It is a proxy for general capability, not a guarantee for writing, extraction or chat quality — test on your own task.

## The Power Table

Vals.ai SWE-bench Verified, one harness, results dated 2026-09-01. Vendor-reported numbers use different setups and are not mixed in.

| # | Model | Vals score | Free route(s) in v2 | Notes |
|---|---|---|---|---|
| 1 | **DeepSeek V4 Pro 0813** | **96.4%** | Conditional only — C13 ModelScope gate | 2,000 req/day total pool, max 500/model. No verified-free recurring leg as a default anchor. |
| 2 | **GLM 5.3** | **95.4%** | `onomeo/glm-5.3` · `runcrate/zai-org/GLM-5.3` | Onomeo Free, 30 calls/5h shared pool; Runcrate weekly allowance. Best free default anchor. |
| 3 | **Kimi K3** | **93.4%** | Conditional only — C14 SenseNova beta · C15 charm-hyper | SenseNova call cap unpublished; Charm 100 Hypercredits/month shared. |
| 4 | **GLM 5.3 Flash** | **92.0%** | `unorouter/glm-5.3-flash:free` · `runcrate/zai-org/GLM-5.3-Flash` | ~1 req/min on UnoRouter. **Paid** on Onomeo ($0.18 / $0.60) and on Z.AI direct ($0.15 / $0.50 per 1M tokens) — not the same as free `glm-5.3`. |
| 5 | **DeepSeek V4 Flash 0731** | **88.8%** | Conditional only — C13 / C14 | Same gated pools as V4 Pro. |
| 6 | **Qwen3.8 27B** | **86.0%** | `groq/qwen/qwen3.8-27b` · `onomeo/qwen3.8-27b` · `unorouter/qwen3.8-27b:free` · `anyapi/qwen/qwen3.8-27b:free` · `ovhcloud/Qwen3.8-27B` · `cloudflare-ai/@cf/qwen/qwen3.8-27b` | Groq serves 131K context. OVH is best-effort (0 counted). |
| 7 | **Qwen3.8 Max (0902)** | **85.6%** | `xkiro/qwen/qwen3.8-max:free` | 1M context; xKiro 500K/day shared pool. |
| 8 | **GLM 5.2** | **82.8%** | Conditional only — C13 / C14 | Same gated pools. |
| 9 | **Gemini 3.8 Flash** | **80.0%** | `gemini/gemini-3.8-flash` | Baseline anchor. 20 RPD† supplied by the author; exact free RPD unverified. 1M context. |
| 10 | **Gemini 3.5 Flash-Lite** | **75.0%** | `gemini/gemini-3.5-flash-lite` | 500 RPD† (RPM 15). † = secondary-only. |
| 11 | **MiniMax M3** | **75.0%** | Conditional only — C13 / C14 / C15 | Also via `tokenreply/minimax-m3` (free-unlimited at 3 RPM, community source). |
| 12 | **Qwen3.6 Plus** | **73.4%** | `xkiro/qwen/qwen3.6-plus:free` | 1M context. |
| 13 | **Qwen3.6 Max Preview** | **72.8%** | `xkiro/qwen/qwen3.6-max-preview:free` | 262K served. |
| 14 | **Qwen3.6-27B** | **70.0%** | `xkiro/qwen/qwen3.6-27b:free` | 262K served. |
| 15 | **Nemotron 3 Ultra** | **69.0%** | `openrouter/…:free` · `kilo-gateway/…:free` · `naga-ac/…:free` · `unorouter/…:free` · `requesty/…` · `openadapter/free/…` | Baseline anchor. All legs share the NVIDIA upstream — failover, not extra volume. |
| 16 | **Qwen3.7 Max** | **68.8%** | `xkiro/qwen/qwen3.7-max:free` | xKiro pool. |
| 17 | **Qwen3.5 Flash** | **64.4%** | `xkiro/qwen/qwen3.5-flash:free` | 262K served. |
| 18 | **Nemotron 3.5 Lightning** | **52.8%** | `openrouter/…:free` · `kilo-gateway/…:free` · `naga-ac/…:free` · `unorouter/…:free` · `requesty/…` | Same shared NVIDIA upstream. |
| 19 | **GPT-OSS-120B** | **33.6%** | `groq/openai/gpt-oss-120b` · `cloudflare-ai/@cf/openai/gpt-oss-120b` | Low score — small-task use only. |
| 20 | **Command-A-03-2025** | **7.8%** | `cohere/command-a-03-2025` | Trial: 1,000 calls/month total; non-production only. |

**No Vals score (never given a sibling's number):** Kimi K3.1 Pro, Qwen3.5-397B-A17B, DeepSeek V4.1 Flash, Qwen3-32B, Qwen3-235B, Qwen3-Next-80B, Mistral Large 4, LongCat 2.5, SenseNova 6.8 Flash Lite, GLM-4.7-Flash, Gemma-4-31B, and the rest of the unscored legs. Post-freeze models are `unscored` — never substitute another benchmark.

> **Baseline anchors.** This mapping was designed around two models the author already runs — **Nemotron 3 Ultra (69.0%)** and **Gemini 3.8 Flash (80.0%)**. New legs do not replace them: Powerful legs sit above, Medium and Low legs sit beside.

## The 17 Combos at a Glance

| Combo | Name | Legs | Highest score | Status | Details |
|---|---|---:|---:|---|---|
| **C1** | max-hard | 14 | 95.4% | v2 | [C1 card](combos.md#c1--max-hard) |
| **C2** | max-code | 16 | 86.0% | v2 | [C2 card](combos.md#c2--max-code) |
| **C3** | max-fast | 15 | 75.0% | v2 | [C3 card](combos.md#c3--max-fast) |
| **C4** | max-long | 12 | 85.6% | v2 | [C4 card](combos.md#c4--max-long) |
| **C5** | max-vision | 12 | 85.6% | v2 | [C5 card](combos.md#c5--max-vision) |
| **C6** | max-private | 9 | 86.0% | v2 · private only, never in max-master | [C6 card](combos.md#c6--max-private) |
| **C7** | max-qwen | 6 | 86.0% | v2 | [C7 card](combos.md#c7--max-qwen) |
| **C8** | max-nemotron | 17 | 69.0% | v2 | [C8 card](combos.md#c8--max-nemotron) |
| **C9** | max-glm | 8 | 95.4% | v2 | [C9 card](combos.md#c9--max-glm) |
| **C10** | max-xkiro | 16 | 85.6% | v2 | [C10 card](combos.md#c10--max-xkiro) |
| **C11** | max-kilo | 12 | 69.0% | v2 · keyless | [C11 card](combos.md#c11--max-kilo) |
| **C12** | max-research | 9 | 86.0% | v2 · not code execution | [C12 card](combos.md#c12--max-research) |
| **C13** | max-frontier-gated | 6 | 96.4% | v2 · CONDITIONAL (ModelScope real-name gate) | [C13 card](combos.md#c13--max-frontier-gated) |
| **C14** | max-beta | 4 | 93.4% | v2 · CONDITIONAL (SenseNova beta) | [C14 card](combos.md#c14--max-beta) |
| **C15** | max-overflow | 21 | 93.4% | v2 · last resort | [C15 card](combos.md#c15--max-overflow) |
| **C16** | max-tiny | 11 | 7.8% | v2 · trivial tasks only | [C16 card](combos.md#c16--max-tiny) |
| **C17** | max-master | 4 refs | 95.4% | v2 · inherits C1 + C2 + C3 + C15 | [C17 card](combos.md#c17--max-master) |

Details, leg-by-leg limits and copy-ready ID blocks: [Full mapping — combos.md](combos.md) · machine-readable: [`combos.json`](combos.json) (v2, to be published with this README).

## How to Read the Combo Cards

| Badge | Meaning |
|---|---|
| ✅ | Verified in the 29 Nov 2026 v2 round |
| 🔁 | Carried over from an earlier round — **not re-probed** in this one |
| 🧪 | Provisional — the model ID, limit or both are unconfirmed |
| 🔍 | Probe first — disputed or unverified against the current registry |
| 📝 | Prompts may be logged or used for training — never send private data |
| ⚠️ | Terms-of-service risk |

## Scoring Method and Limits

**Design rules**

- **One benchmark, one harness.** Every score is Vals.ai SWE-bench Verified (2026-09-01; the board has been archived as saturated).
- **A leg needs two things:** a same-harness score *and* a genuine recurring free limit.
- **Same model on two providers = two pools = two legs.** Shared pools (NVIDIA, Cloudflare, xKiro, Onomeo) are noted so they are counted once.
- **One-time credits never become recurring legs.**
- **Unscored models never inherit a sibling's score** — V4.1 Flash is not V4 Flash, Qwen3-32B is not Qwen3.8 27B, GLM-4.7-Flash is not GLM 4.7 (the board's "GLM 4.7" 69.4% row is **not** attributed to `glm-4.7-flash` — all `glm-4.7-flash` legs stay unscored).
- **A leg is only a combo leg after it answers WITH a tool call through OmniRoute** (owner probe T-16). Until then every leg is "verified free at the provider, unproven through the gateway".
- **Count shared pools once.** Legs with the same `pool` share one quota.

**Limits you should know about**

- Vals reports confidence intervals (for example ±0.83 on DeepSeek V4 Pro), so **gaps of one or two points are not meaningful.**
- A score belongs to the **checkpoint Vals tested** (DeepSeek V4 Pro "0813"). Whether a free endpoint serves that exact build has **not been verified** — for ModelScope, 96.4% applies if it is the 0813 build, else 77.4%.
- SWE-bench Verified measures software-engineering tasks only — one lens, not the whole picture.
- **Speed, latency and reliability are not scored**, apart from outages noted on specific legs.
- Free listings, limits and model IDs are controlled by the providers and change.
- **† = secondary-only.** Google publishes no per-model free-tier table; Gemini 20 RPD / 500 RPD figures are secondary-only.

## Ceiling — Pools Counted Once

| Pool | Counted |
|---|---|
| Groq (3 models × 200K TPD) | 0.3/day |
| Gemini 3.8 Flash | 0.4/day † |
| Gemini 3.5 Flash-Lite | 10/day † (NOT in high-confidence) |
| OpenRouter :free (shared 50 RPD) | 1/day |
| Kilo (200 req/hr/IP, keyless) | 2/day |
| xKiro (shared 500K/day; 1M after Telegram verify) | 0.25/day (0.5 after Telegram) |
| OVH (anonymous bucket) | 0 counted — best-effort only |
| Requesty (200/day new orgs) | 4/day |
| Cloudflare Workers AI (10K neurons/day) | 0.5/day |
| Naga (2 legs) | 2/day |
| dgrid | 2/day |
| Routeway (200 RPD shared pool) | 4/day |
| openadapter (50 request-credits/day) | 1/day |
| Onomeo (30 calls/5h/account) | 2.9/day |
| **Total paper** | **~30/day (30.35)** |
| **Total high-confidence** | **~20/day (20.35)** |

ModelScope (C13, up to ~40/day if the gate passes) and SenseNova (C14, ~2/day provisional) are NOT in either total — conditional only.

**Multi-account rules (verified only)**

- **OpenRouter: DISPUTED.** Extra accounts/keys do NOT raise limits per the limits page ("governed globally"). Owner test with 2 accounts decides; the ceiling counts single-account pools only.
- **xKiro:** 500K/day per account; 1M/day after Telegram verification. Multi-account stacking unverified.
- **Onomeo:** 30 calls/5h per account (site-wide shared pool). Per-account vs per-model unverified — read the dashboard at import.
- **Kilo:** 200 req/hr per IP — keyless, no account to stack.
- **Gemini:** per Google account / AI Studio project. Per-project stacking vs Google's terms NOT verified.
- **Failed requests do NOT count** toward the OpenRouter daily cap (live measurement: 55 sent, counter rose by exactly the 24 answered).

## Corrections to Common Advice

| Often repeated | What the research found |
|---|---|
| OpenRouter free = 200 requests/day | **50/day** on a zero-credit account; 1,000/day after a one-time $10 top-up (OmniRoute's registry note still says 200) |
| Cerebras gives 1M tokens/day, recurring | **One-time $5 credit** — payment method required, expires in 30 days |
| NVIDIA NIM serves DeepSeek V4 Pro | **Retired** (HTTP 410) — use `deepseek-v4-flash-0731` there instead |
| GLM-5.3-Flash is free on Z.AI direct | **Paid** there ($0.15 / $0.50 per 1M tokens); free only via UnoRouter and Runcrate |
| Onomeo `glm-5.3-flash` is free like `glm-5.3` | **Paid** ($0.18 / $0.60). Not the same as `glm-5.3` (Free) |
| NVIDIA NIM free tier works everywhere | **Bangladesh-blocked** (BD is on the OTP-unsupported-countries list) — `nvidia/` legs do not serve from BD |
| Mistral API free tier ≈ 1.00B tokens/month | **Disputed** (Issue #16279). Direct + xKiro legs out of v2; one Mistral Small 3.2 leg survives via MegaNova (unscored, C16) |
| OpenRouter Gemma 4 :free works | **Functionally dead** (31B answers ~0–4%; 26B 429 on 37/38 attempts) |
| Logfare model legs are free and stable | **Out as disputed** (absence unproven). Only `logfare/logfare/auto` survives, in C16, overflow-only |
| Qwen OAuth still has a free tier | **Deprecated** — free tier closed 2026-04-15 |
| DeepSeek V3.2 is a usable free fallback | **Dead everywhere** |
| Antigravity is safe through third-party tools | Its terms **prohibit** it, and suspensions are documented |

Some third-party setup guides still repeat the stale Cerebras, OpenRouter and NVIDIA-V4-Pro claims — check them against this table.

## One-Time Credits

One-time credits are for burning once. **Never design around them** and never put them in a recurring combo. v2 contains no paid lane — the cheapest recurring capacity is the free ceiling above (~20/day high-confidence).

| Source | What you get |
|---|---|
| `cerebras/*` | One-time $5 signup credit · payment method required · expires in 30 days |
| `deepseek/*` direct | One-time 5M tokens · expires after 30 days |
| OpenRouter deposit unlock | One-time $10 lifts `:free` from 50 to 1,000 RPD (+~24M tokens/month) |

## Excluded Lanes

These are **not** in any default combo. They are listed here so that leaving them out is a conscious decision.

| Lane | Why it is excluded |
|---|---|
| **Mistral** (direct + xKiro) | Direct free tier disputed on Mistral's own pages; xKiro Mistral legs dead (zero entries in live catalog) — out of v2. One Mistral Small 3.2 leg survives via MegaNova (unscored, C16) |
| **Inkling** (OpenRouter) | Delisted (404 on 5 Nov and 19 Nov) |
| **OpenRouter Gemma 4 :free** (31B + 26B) | Listed but functionally dead (31B answers ~0–4%; 26B 429 on 37/38 attempts) |
| **Onomeo glm-5.3-flash** | **Paid** ($0.18 / $0.60). Not the same as glm-5.3 (Free) |
| **Logfare model legs** | Out as disputed (absence unproven). Only `logfare/logfare/auto` survives (C16) |
| **NVIDIA direct** | Bangladesh-blocked (BD on OTP-unsupported-countries list) |
| **DeepSeek V4 Pro / Kimi K3** | Conditional lanes only (C13/C14). No verified-free recurring API leg anywhere as a default anchor |
| **DeepSeek V3.2** | Dead everywhere |
| **OpenCode Zen** (`oc/*`) | Free models return 403 to third-party clients since 17 Sep 2026 — entirely out of v2 |
| **Antigravity** (`agy/*`) | Terms §6 prohibits third-party access; account suspensions documented in Feb and Nov 2026; Claude models removed 2026-11-30 |
| **Muse Spark Web** (`ms-web`) | Meta's terms prohibit automated access; cookie route, emulated tools — fragile |
| **Kiro** (`kr/*`) | ~25K tokens/month in total; ToS flagged — emergency use only |
| **Trae** (`tr/auto`) | MarsCode's successor; no verified model list or limits — provisional only |
| **Mistral Vibe Code** | Not an OmniRoute provider — a side lane in Vibe's own CLI/IDE |

Also kept out of the combos: Cerebras and DeepSeek-direct (one-time credits), `nvidia/…/deepseek-v4-pro` (HTTP 410), Qwen OAuth (deprecated), ERNIE (real-name authentication), Doubao (one-time credit), Hunyuan-lite (weak/unscored for coding), Muse Code (`mc/`) and command-code (paid subscriptions, not free), `y-api` (no such provider in OmniRoute), and upstreams found only on FreeLLMAPI (APINex, BazaarLink, ElectronHub, Inferbase, Router9, AMD Radeon Cloud — not OmniRoute built-ins).

## Still Unverified

Nothing below was filled in by guesswork. Confirm in the live catalog before relying on it.

<details>
<summary><b>Open questions from the v2 round (click to expand)</b></summary>

- **T-16 (§8): the single biggest open item.** No leg has answered WITH a tool call through OmniRoute yet.
- **T-1…T-15:** owner probe-script results (probe v2: `~/workspace/user/files/probe_free_providers_v2.py`).
- **Roster re-pull at import** (OpenRouter, Kilo, xKiro, UnoRouter, Naga, Routeway churn weekly).
- **Conditional gates:** ModelScope real-name (passport) gate, SenseNova beta end date (unpublished, can end unannounced).
- **Open items:** Onomeo per-account vs per-model; openadapter per-model credit weight; ModelScope bare-ID routing + V4 Pro build (0813 vs undated); Kilo-auto actual routing; per-gateway served contexts.
- **Multi-account stacking:** OpenRouter disputed ("governed globally"); xKiro multi-account unverified; Gemini per-project stacking vs Google's terms not verified.
- FREE_TIERS.md is v3.8.50 while the registry is v3.8.54, so token totals and model counts may have drifted — the live catalog (`GET /api/models/catalog`, or the dashboard) is authoritative at runtime.
- Legs marked 🔁 rest on earlier rounds' records and were **not re-probed** this session; legs marked 🧪 have unconfirmed IDs or limits; legs marked 🔍 are disputed.

</details>

## Test It Yourself

1. **Confirm the model ID** exists in your OmniRoute catalog (Dashboard → Providers, or `GET /api/models/catalog`).
2. **Run a few real prompts through each leg on its own** before trusting the chain.
3. **Probe each leg WITH a tool call through OmniRoute** (probe T-16) — a leg is only a combo leg after it answers with a tool call.
4. **Read the provider's current terms and data policy** — especially for any 📝 leg.
5. **Re-check limits against the date** in the snapshot box; free tiers move in both directions.
6. **Never send secrets or private data** to a 📝 leg.

## For AI Agents

[`AGENTS.md`](AGENTS.md) and [`combos.json`](combos.json) are written so an AI assistant can read this repository and set up a combo for you. Example prompt:

> *Read AGENTS.md and combos.json in https://github.com/muhammadantor/omniroute-free-llm-combos, then help me create combo max-hard (C1) in my OmniRoute. Check each model ID against my live catalog first and warn me about 📝 legs.*

## FAQ

**Is this an official OmniRoute project?** No. It is an independent, unofficial research resource and is not affiliated with OmniRoute or any provider listed.

**Why only one benchmark?** Mixing numbers from different harnesses is misleading. Vals.ai SWE-bench Verified is the only same-harness source that covers these models. It is a coding benchmark, so treat it as one lens.

**Can I use these legs for customer data?** Only the max-private lane (C6) — and never nested into max-master. Several free routes log requests or train on prompts; for sensitive data use a paid tier with clear no-training terms, and re-read each provider's terms first.

**How many tasks per day will I really get?** About **~30 refactors/day on paper, ~20/day high-confidence** (Gemini Flash-Lite excluded from high-confidence). Hard ceilings that *are* published: OpenRouter 50 requests/day per account (shared across `:free` models), Kilo 200 requests/hour per IP, xKiro 500K tokens/day shared, Cloudflare ~10,000 neurons/day shared. If a pool tightens, the chain falls through to the next leg — that is the point of the combos.

**Why are DeepSeek V4 Pro and Kimi K3 not in the default combos?** There is no verified-free recurring API leg for either as a default anchor. They live behind gates only: ModelScope real-name verification (C13, up to ~40/day if the gate passes) and the SenseNova public beta (C14, ~2/day provisional).

**Why is there no Muse / Mistral / Zen in v2?** OpenCode Zen's free models return 403 to third-party clients since 17 Sep 2026; Mistral's direct free tier is disputed on Mistral's own pages and its xKiro legs are dead — the only Mistral model in v2 is Mistral Small 3.2 via MegaNova (unscored, C16). The direct lanes were removed rather than left as broken legs.

**Why do some legs have no score?** They are not on the Vals board. Unscored models are included only when useful, and never borrow a sibling's number.

**Will this stay current?** It is a dated snapshot. Each re-verification is recorded in the [CHANGELOG](CHANGELOG.md). Always check the date — and re-pull every provider's roster at import.

**Why is Antigravity not in the combos?** Its terms prohibit third-party access, accounts have been suspended for it, and its free Claude models are being removed on 2026-11-30.

## Sources

Every figure and claim traces to a source below, as cited in the research rounds of 21 Nov 2026 (v1) and 29 Nov 2026 (v2). The primary Vals.ai leaderboard was also consulted directly.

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
