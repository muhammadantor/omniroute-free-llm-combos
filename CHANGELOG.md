<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=160&section=header&text=Changelog&fontSize=34&fontColor=fff&animation=twinkling&fontAlignY=35&desc=Dated%20snapshots%20%7C%20What%20changed%20and%20why&descAlignY=57&descAlign=50"/>

![Latest](https://img.shields.io/badge/Latest%20snapshot-29%20Nov%202026-8B5CF6?style=for-the-badge)
![Format](https://img.shields.io/badge/Format-Keep%20a%20Changelog-0EA5E9?style=for-the-badge)
![Unofficial](https://img.shields.io/badge/Unofficial-Not%20Affiliated-red?style=for-the-badge)

[← Back to the main README](README.md)

</div>

> 📌 This repository is a **dated snapshot**, not a live feed. Every re-verification is recorded here with its date. If the date on a number you rely on is old, re-check it — free tiers change in both directions without notice. Badge meanings are in the [README legend](README.md#how-to-read-the-combo-cards).

## 📌 Table of Contents

- [2026-11-29 — v2 final decision list (audit-clean)](#2026-11-29--v2-final-decision-list-audit-clean)
- [2026-11-21 — Initial public snapshot](#2026-11-21--initial-public-snapshot)
- [How entries are written](#how-entries-are-written)

---

## 2026-11-29 — v2 final decision list (audit-clean)

Final decision list dated 29 Nov 2026 ("MY-SIDE FINAL") · researched 21 Nov 2026 · OmniRoute registry v3.8.54 (generated 2026-11-16, 394 providers) · benchmark: Vals.ai SWE-bench Verified (results dated 2026-09-01) · free-tier catalog cross-checked against FREE_TIERS.md v3.8.50 (2026-10-18). This replaces the v1 mapping (12 combos, 50 legs, 21 Nov 2026) with **17 combos (C1–C17), 192 legs, 33 providers, 109 distinct pairs**. Absolute final only after the owner's probe round, including the tool-call probe (T-16).

### Carried over from the v1 mapping

- The two baseline anchors: **Nemotron 3 Ultra** (69.0%) and **Gemini 3.8 Flash** (80.0%, 20 RPD supplied by the author).
- **OpenRouter `:free`** at 50 RPD (now counted as shared across all `:free` models); **Kilo Gateway** (200 requests/hour/IP, keyless); **Groq** at 200K tokens/day per model; **Cloudflare Workers AI** (10,000 Neurons/day, shared); the steady filler **`glm-cn/glm-4.7-flash`** (unscored — the board's GLM 4.7 69.4% row is NOT attributed to it).
- The design rules: same-harness score *and* a real recurring free limit; one-time credits never become recurring legs; unscored models never inherit a sibling's score; shared pools counted once.

### Corrected

- **Logfare model legs:** free and stable → **out as disputed** (absence unproven). Only `logfare/logfare/auto` survives, in C16, overflow-only. Logfare logs all requests for research (Privacy Policy v4.1).
- **Qoder `if/` legs:** second pool → **gone**. Qoder is plain-chat-only (no tool calls), so its legs cannot serve as combo legs.
- **DeepSeek V4 Pro (96.4%) and Kimi K3 (93.4%):** free defaults → **conditional only** (C13 ModelScope real-name gate, C14 SenseNova public beta). There is no verified-free recurring API leg for either as a default anchor.
- **GLM 5.3 (95.4%):** "paid only — no free route" → **free on Onomeo** (`onomeo/glm-5.3`, 30 calls/5h shared pool) and Runcrate (weekly allowance). The strongest free default anchor in v2.
- **Onomeo `glm-5.3-flash`:** free → **paid** ($0.18 / $0.60). Not the same as `glm-5.3` (Free).
- **NVIDIA NIM:** `deepseek-v4-flash-0731` returns **HTTP 410** (dead), and **NVIDIA direct is Bangladesh-blocked** (BD is on the OTP-unsupported-countries list). All direct `nvidia/` legs are gone; NVIDIA models now arrive only through aggregators (OpenRouter, Kilo, Naga, UnoRouter, Requesty, openAdapter).
- **Mistral:** disputed free tier → **direct + xKiro out**. Direct free tier disputed on Mistral's own pages; xKiro Mistral legs dead (zero entries in the live catalog). One Mistral Small 3.2 leg survives via MegaNova (unscored, C16).
- **OpenRouter Gemma 4 `:free`:** listed → **functionally dead** (31B answers ~0–4%; 26B 429 on 37/38 attempts).
- **OpenCode Zen (`oc/`):** 12 free models on the vendor page → **entirely out**. Free models return 403 to third-party clients since 17 Sep 2026.
- **LongCat:** "150M tokens/month" → **one-time 10M tokens + KYC** (the v1 figure was wrong).
- **MiniMax M3:** unscored → **has a Vals score, 75.0%**.
- **OpenRouter 50 RPD sharing:** unresolved in v1 → now counted as **shared across all `:free` models**, one pool. Live measurement added: **failed requests do NOT count** toward the daily cap (55 sent, counter rose by exactly the 24 answered).
- **Ceiling:** the v1 "~11.4B free tokens/month" figure → **~30 refactors/day on paper, ~20/day high-confidence**, pools counted once (Gemini Flash-Lite excluded from high-confidence; C13/C14 excluded from both totals).

### Added

- **17 combos C1–C17:** max-hard, max-code, max-fast, max-long, max-vision, max-private, max-qwen, max-nemotron, max-glm, max-xkiro, max-kilo, max-research, max-frontier-gated, max-beta, max-overflow, max-tiny, max-master.
- **33 providers, 192 legs, 109 distinct pairs** — new providers in v2: xKiro, Onomeo, UnoRouter, Naga, openAdapter, dGrid, Routeway, TokenHarbor, Charm, TokenReply, Y-API, Nous Research, MegaNova, Agnes, ModelScope, SenseNova, OVH, AnyAPI, Runcrate.
- **max-private (C6)** — the only private-data lane (Cloudflare + OVH + Groq no-train legs), never nested into max-master.
- **max-master (C17)** — a meta-combo of 4 combo refs (C1 + C2 + C3 + C15) with a new `combo_ref` leg type in `combos.json`.
- **Ceiling table** (pools counted once) and **multi-account rules** (OpenRouter disputed, xKiro 500K/day → 1M/day after Telegram verify, Onomeo per-account vs per-model unverified, Kilo per-IP, Gemini per-project stacking unverified).
- **Import rules:** 16 flat combos first, then max-master; re-pull every provider's roster at import; no `gemini-2.5-flash` anywhere (deprecated, auto-routes to 3.5 Flash-Lite from 1 Dec 2026); context-preserving fallback.
- **T-16 tool-call probe gate:** a leg is only a combo leg after it answers WITH a tool call through OmniRoute.

### Removed or excluded

- The three combo files `combos-powerful.md`, `combos-medium.md`, `combos-low.md` → replaced by a single `combos.md` (17 cards, copy-ready blocks).
- The P1–P4 / M1–M4 / L1–L4 scheme → replaced by C1–C17.
- The L4 opt-in/excluded lane → folded into the `excluded_lanes` list in `combos.json` and the README's Excluded Lanes section.
- The v1 Muse contributor paid-lane subsection (one-time credits section now carries no paid lane).

### Editorial notes for this edition

- `combos.json` is now **schema v2**: new top-level keys `ceiling`, `import_rules`, `excluded_lanes`; C17 legs carry `type: "combo_ref"` and `ref_combo` (`C1`, `C2`, `C3`, `C15`).
- The v2 decision list's referenced source files (`combos.md`, `combos.json`, `report.md`, `audit.md`, `work-audit/`, `probe_free_providers_v2.py`) do not exist in the workspace — `combos.json` was rebuilt from the decision list itself, and every leg ID was machine-checked against that list.
- README rewritten for v2 (17 combos, 192 legs, new ceiling, new corrections table).

### Known gaps in this snapshot

- **T-16 (§8) is the single biggest open item.** No leg has answered WITH a tool call through OmniRoute yet.
- **T-1…T-15:** owner probe-script results pending.
- **Conditional gates:** ModelScope real-name (passport) gate, SenseNova beta end date (unpublished, can end unannounced).
- **Open items:** Onomeo per-account vs per-model; openadapter per-model credit weight; ModelScope bare-ID routing + V4 Pro build (0813 vs undated); Kilo-auto actual routing; per-gateway served contexts.
- FREE_TIERS.md is v3.8.50 while the registry is v3.8.54, so token totals and model counts may have drifted. The live OmniRoute catalog is authoritative at runtime.
- One benchmark is one lens: Vals publishes confidence intervals, so gaps of one or two points are not meaningful, and a score belongs to the checkpoint Vals tested.

---

## 2026-11-21 — Initial public snapshot

Researched and verified on 21 Nov 2026 · OmniRoute registry v3.8.54 (generated 2026-11-16, 394 providers) · benchmark: Vals.ai SWE-bench Verified (results dated 2026-09-01) · free-tier catalog cross-checked against FREE_TIERS.md v3.8.50 (2026-10-18). This is a redesign of an earlier five-round internal mapping.

### Carried over from the earlier mapping (not re-probed this round)

- The two baseline anchors: **Nemotron 3 Ultra** (69.0%) and **Gemini 3.8 Flash** (80.0%, 20 RPD supplied by the author).
- The dual-pool **Logfare + Qoder** structure for DeepSeek V4 Pro, Kimi K3 and GLM 5.2.
- **NVIDIA NIM** (40 RPM / 10,000 RPD, shared) and **Cloudflare** (10,000 Neurons/day, shared) as pools for GLM-5.3-Flash.
- Low-tier fillers: **Kilo Gateway** (200 requests/hour/IP) and **OpenRouter `:free`**; **Groq** at 200K tokens/day per model; the steady filler **`glm-cn/glm-4.7-flash`**.
- The design rules: same-harness score *and* a real recurring free limit; `tos: avoid` providers kept out of default combos; one-time credits never become recurring legs.

Legs that rest on these earlier records are marked 🔁 in the combo cards.

### Corrected

- **OpenRouter free:** 200 → **50 requests/day** on a zero-credit account (1,000/day after a one-time $10 top-up). OmniRoute's registry note still says 200 — stale.
- **Cerebras:** 1M tokens/day recurring → a **one-time $5 credit** (payment method required, expires in 30 days). Removed from every recurring combo.
- **NVIDIA NIM / DeepSeek V4 Pro:** live → **retired (HTTP 410)**; replaced by `nvidia/deepseek-ai/deepseek-v4-flash-0731`.
- **GLM-5.3-Flash on Z.AI direct (`glm-cn`):** free → **paid** ($0.15 in / $0.50 out per 1M tokens); free only via NVIDIA and Cloudflare.
- **Mistral API free tier:** ~1.00B tokens/month pool → **disputed** ([Issue #16279](https://github.com/cheaper-inference/OmniRoute/issues/16279)); probe first.
- **Qwen OAuth (`qw`):** deprecation confirmed — free tier closed 2026-04-15.
- **OpenCode Zen free list:** the catalog's 10 models are stale; the vendor page lists **12** (2026-11-21). The list rotates and removed IDs return 401.
- Some third-party OmniRoute setup guides still repeat the stale Cerebras, OpenRouter and NVIDIA-V4-Pro claims — compare them with this table.

### Added

- **P3** — Muse legs: `oc/muse-spark-1.2-contributor-free` (86.6%) plus a provisional 1.3 contributor-free leg; an OpenRouter Muse `:free` leg (also in L2).
- **P4 — Resilient** — a Powerful combo that does not depend on Logfare or Qoder.
- **M3 — Zen Rotating Pool** — the 12 free models on the vendor page.
- **M4** — a provisional SenseNova pool (V4 Flash, Kimi K3, GLM 5.2) and a ModelScope spill-over.
- **L3** — a Mistral disputed leg and the Mistral Vibe side lane.
- **L4** — the opt-in / excluded lane: Antigravity, Muse Spark Web, Kiro and Trae, with reasons.
- **L1 / L2** — LongCat (`lc/`, audited 150M tokens/month) and Pollinations (`pol/`, key-less); Reka as probe-first in L2.
- The full evidence write-ups for Antigravity, MarsCode → Trae and Mistral Vibe Code; the Muse-family map; the "Honest Daily Output" estimate.

### Editorial notes for this public edition

Decisions made while preparing the research for publication, so nothing is silently changed:

- **Speed claims removed.** The research notes described some Flash legs as fast; speed is not scored or verified anywhere in this repository, so the wording was dropped.
- **Data-use notes made explicit** on every leg. Where a note rests on a third-party source (for example OpenCode Zen's free models and Logfare's account terms), it says so and points to the provider's page.
- **OpenCode Zen (`oc/`) flagged as ToS-risky and fragile** wherever it appears, and called out as the one deliberate exception to the "`tos: avoid` stays out of default combos" rule.
- **OpenRouter's 50 RPD** is noted as possibly shared across all `:free` models (one widely used list says so); the research notes read it as per-model. Unresolved — verify.
- **Mistral Medium 3.5's deprecation** (2026-10-31; retires 2027-04-30) added to the Mistral legs.
- **Scope widened** from coding agents to any AI system that can call an OpenAI-compatible endpoint, with an explicit "where it fits / where it does not" section, because the ranking benchmark is a software-engineering proxy.

### Known gaps in this snapshot

- Legs marked 🔁 were **not re-probed**; legs marked 🧪 have unconfirmed IDs or limits; legs marked 🔍 are disputed. The full open-question list is in the [README](README.md#still-unverified).
- FREE_TIERS.md is v3.8.50 while the registry is v3.8.54, so token totals and model counts may have drifted. The live OmniRoute catalog is authoritative at runtime.
- One benchmark is one lens: Vals publishes confidence intervals, so gaps of one or two points are not meaningful, and a score belongs to the checkpoint Vals tested.

## How entries are written

Each future snapshot gets a dated heading in this format: `YYYY-MM-DD — short title`, followed by **Carried over**, **Corrected**, **Added**, **Removed or excluded**, **Editorial notes** and **Known gaps**. When a leg is re-probed, its badge and date change in the combo card and in [`combos.json`](combos.json) in the same commit as the changelog entry.

---

<div align="center">

[← Back to the main README](README.md)

*Independent research by AutomateIQ Labs · CC BY 4.0 · Not affiliated with OmniRoute or any listed provider.*

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=100&section=footer" width="100%"/>

</div>
