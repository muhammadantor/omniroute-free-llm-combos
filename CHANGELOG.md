<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=160&section=header&text=Changelog&fontSize=34&fontColor=fff&animation=twinkling&fontAlignY=35&desc=Dated%20snapshots%20%7C%20What%20changed%20and%20why&descAlignY=57&descAlign=50"/>

![Latest](https://img.shields.io/badge/Latest%20snapshot-21%20Nov%202026-8B5CF6?style=for-the-badge)
![Format](https://img.shields.io/badge/Format-Keep%20a%20Changelog-0EA5E9?style=for-the-badge)
![Unofficial](https://img.shields.io/badge/Unofficial-Not%20Affiliated-red?style=for-the-badge)

[← Back to the main README](README.md)

</div>

> 📌 This repository is a **dated snapshot**, not a live feed. Every re-verification is recorded here with its date. If the date on a number you rely on is old, re-check it — free tiers change in both directions without notice. Badge meanings are in the [README legend](README.md#how-to-read-the-combo-cards).

## 📌 Table of Contents

- [2026-11-21 — Initial public snapshot](#2026-11-21--initial-public-snapshot)
- [How entries are written](#how-entries-are-written)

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
