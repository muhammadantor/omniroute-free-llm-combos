# The 17 Combos — Full Mapping (v2)

**Version 2 · Final decision list 29 Nov 2026 · Researched 21 Nov 2026 · OmniRoute registry v3.8.54 · Vals.ai SWE-bench Verified (2026-09-01)**

> ✅ **v2 — MY-SIDE FINAL.** This replaces the v1 combo files (`combos-powerful.md`, `combos-medium.md`, `combos-low.md`) — 12 combos, 50 legs — with **17 combos (C1–C17), 192 legs, 33 providers**.
>
> ⚠️ **Absolute final only after the owner's probe round, including the tool-call probe (T-16).** A leg is only a combo leg after it answers **with a tool call through OmniRoute**. Until then every leg is "verified free at the provider, unproven through the gateway".

Machine-readable version: [`combos.json`](combos.json) (schema v2). Overview, power table and ceiling: [`README.md`](README.md).

## How to Read the Cards

| Badge | Meaning |
|---|---|
| ✅ | Verified in the 29 Nov 2026 v2 round |
| 🔁 | Carried over from an earlier round — **not re-probed** in this one |
| 🧪 | Provisional — the model ID, limit or both are unconfirmed |
| 🔍 | Probe first — disputed or unverified against the current registry |
| 📝 | Prompts may be logged or used for training — never send private data |
| ⚠️ | Terms-of-service risk |

**Scoring.** Every score is Vals.ai SWE-bench Verified (2026-09-01), one harness. Unscored legs show `—` and never inherit a sibling's score. Vals reports confidence intervals, so gaps of one or two points are not meaningful.

## Import Rules

1. **Import the 16 flat combos FIRST, then max-master (C17).** C17 refs max-hard, max-code, max-fast and max-overflow — a ref to a missing combo contributes zero targets.
2. **Re-pull every provider's roster at import** — OpenRouter, Kilo, xKiro, UnoRouter, Naga, Routeway churn weekly. The live OmniRoute catalog (`GET /api/models/catalog`, or the dashboard) is authoritative at runtime.
3. **No `gemini-2.5-flash` anywhere** — deprecated, auto-routes to 3.5 Flash-Lite from 1 Dec 2026.
4. **Context-preserving fallback:** when a combo exhausts, switch to the next combo in the same family (hard → code → fast → overflow via max-master) and re-attach working context (last good summary + open files). Never fall through to max-private on client data, and never to a conditional combo (C13/C14) without the gate already passed.
5. **Count shared pools once.** Legs with the same pool share one quota.

---

## C1 · max-hard

**14 legs · Highest score 95.4% · Status: v2 · ~15/day (10 token-unverified)**

Hard reasoning + flagship coding.

| # | Leg | Score | Free limit | Notes |
|---|---|---:|---|---|
| 1 | `onomeo/glm-5.3` | 95.4 | Onomeo Free, 30 calls/5h shared pool | Strongest free default anchor |
| 2 | `unorouter/glm-5.3-flash:free` | 92.0 | ~1 req/min | |
| 3 | `runcrate/zai-org/GLM-5.3-Flash` | 92.0 | Weekly allowance | |
| 4 | `groq/qwen/qwen3.8-27b` | 86.0 | 131K served; 30 RPM / 1K RPD / 8K TPM / 200K TPD | Groq no-train; 30-day log retention unless ZDR |
| 5 | `xkiro/qwen/qwen3.8-max:free` | 85.6 | 1M ctx; xKiro 500K/day shared pool | |
| 6 | `gemini/gemini-3.8-flash` | 80.0 | 20 RPD † | Baseline anchor |
| 7 | `gemini/gemini-3.5-flash-lite` | 75.0 | 500 RPD †; RPM 15 | † = secondary-only, Google publishes no per-model table |
| 8 | `xkiro/qwen/qwen3.6-plus:free` | 73.4 | 1M ctx; xKiro shared pool | |
| 9 | `xkiro/qwen/qwen3.6-max-preview:free` | 72.8 | 262K served; xKiro shared pool | |
| 10 | `xkiro/qwen/qwen3.6-27b:free` | 70.0 | 262K served; xKiro shared pool | |
| 11 | `openrouter/nvidia/nemotron-3-ultra-550b-a55b:free` | 69.0 | OpenRouter 50 RPD shared | 📝 Free tier may log/train |
| 12 | `xkiro/qwen/qwen3.7-max:free` | 68.8 | xKiro shared pool | |
| 13 | `xkiro/qwen/qwen3.5-flash:free` | 64.4 | 262K served; xKiro shared pool | |
| 14 | `openrouter/nvidia/nemotron-3.5-lightning:free` | 52.8 | OpenRouter 50 RPD shared | 📝 Free tier may log/train |

**Copy-ready block:**

```text
onomeo/glm-5.3
unorouter/glm-5.3-flash:free
runcrate/zai-org/GLM-5.3-Flash
groq/qwen/qwen3.8-27b
xkiro/qwen/qwen3.8-max:free
gemini/gemini-3.8-flash
gemini/gemini-3.5-flash-lite
xkiro/qwen/qwen3.6-plus:free
xkiro/qwen/qwen3.6-max-preview:free
xkiro/qwen/qwen3.6-27b:free
openrouter/nvidia/nemotron-3-ultra-550b-a55b:free
xkiro/qwen/qwen3.7-max:free
xkiro/qwen/qwen3.5-flash:free
openrouter/nvidia/nemotron-3.5-lightning:free
```

---

## C2 · max-code

**16 legs · Highest score 86.0% · Status: v2 · ~19/day (10 token-unverified)**

Coding + agentic tool use.

| # | Leg | Score | Free limit | Notes |
|---|---|---:|---|---|
| 1 | `groq/qwen/qwen3.8-27b` | 86.0 | 131K served; Groq limits | Groq no-train; 30-day log retention unless ZDR |
| 2 | `xkiro/qwen/qwen3.8-max:free` | 85.6 | 1M ctx; xKiro shared pool | |
| 3 | `gemini/gemini-3.8-flash` | 80.0 | 20 RPD † | Baseline anchor |
| 4 | `gemini/gemini-3.5-flash-lite` | 75.0 | 500 RPD † | |
| 5 | `xkiro/qwen/qwen3.6-plus:free` | 73.4 | 1M ctx; xKiro shared pool | |
| 6 | `xkiro/qwen/qwen3.6-max-preview:free` | 72.8 | 262K served; xKiro shared pool | |
| 7 | `xkiro/qwen/qwen3.6-27b:free` | 70.0 | 262K served; xKiro shared pool | |
| 8 | `openrouter/nvidia/nemotron-3-ultra-550b-a55b:free` | 69.0 | OpenRouter 50 RPD shared | 📝 Free tier may log/train |
| 9 | `xkiro/qwen/qwen3.7-max:free` | 68.8 | xKiro shared pool | |
| 10 | `xkiro/qwen/qwen3.5-flash:free` | 64.4 | 262K served; xKiro shared pool | |
| 11 | `openrouter/nvidia/nemotron-3.5-lightning:free` | 52.8 | OpenRouter 50 RPD shared | 📝 Free tier may log/train |
| 12 | `xkiro/qwen/qwen3-coder-plus:free` | — | Coder; 1M ctx; xKiro shared pool | Unscored |
| 13 | `requesty/google/gemma-4-31b-it` | — | Requesty 200/day | Native function calling; unscored |
| 14 | `onomeo/gemma-4-31b` | — | Onomeo Free pool | 🧪 Tool-calling via Onomeo unproven; unscored |
| 15 | `cloudflare-ai/@cf/zai-org/glm-4.7-flash` | — | 131K served; Cloudflare 10K neurons/day | Unscored — board's GLM 4.7 69.4% is NOT this model |
| 16 | `xkiro/cohere/north-mini-code` | — | xKiro shared pool | Coding model; unscored |

**Copy-ready block:**

```text
groq/qwen/qwen3.8-27b
xkiro/qwen/qwen3.8-max:free
gemini/gemini-3.8-flash
gemini/gemini-3.5-flash-lite
xkiro/qwen/qwen3.6-plus:free
xkiro/qwen/qwen3.6-max-preview:free
xkiro/qwen/qwen3.6-27b:free
openrouter/nvidia/nemotron-3-ultra-550b-a55b:free
xkiro/qwen/qwen3.7-max:free
xkiro/qwen/qwen3.5-flash:free
openrouter/nvidia/nemotron-3.5-lightning:free
xkiro/qwen/qwen3-coder-plus:free
requesty/google/gemma-4-31b-it
onomeo/gemma-4-31b
cloudflare-ai/@cf/zai-org/glm-4.7-flash
xkiro/cohere/north-mini-code
```

---

## C3 · max-fast

**15 legs · Highest score 75.0% · Status: v2 · ~14/day (10 token-unverified), ~60 small tasks/day**

Fast, high-volume small tasks.

| # | Leg | Score | Free limit | Notes |
|---|---|---:|---|---|
| 1 | `kilo-gateway/kilo-auto/free` | — | Router over 4 Kilo free models; 200 req/hr/IP; keyless | 📝 Logs prompts/outputs; actual routing unverified |
| 2 | `groq/openai/gpt-oss-20b` | — | Groq limits | Groq no-train; 30-day log retention unless ZDR; unscored |
| 3 | `groq/openai/gpt-oss-120b` | 33.6 | Groq limits | Same Groq terms |
| 4 | `gemini/gemini-3.5-flash-lite` | 75.0 | 500 RPD † | |
| 5 | `cloudflare-ai/@cf/google/gemma-4-26b-a4b-it` | — | Cloudflare 10K neurons/day shared | Unscored |
| 6 | `cloudflare-ai/@cf/zai-org/glm-4.7-flash` | — | 131K served; Cloudflare pool | Unscored |
| 7 | `kilo-gateway/nvidia/nemotron-3.5-lightning:free` | 52.8 | Kilo pool | 📝 Logs prompts/outputs |
| 8 | `openrouter/nvidia/nemotron-3.5-lightning:free` | 52.8 | OpenRouter 50 RPD shared | 📝 Free tier may log/train |
| 9 | `kilo-gateway/liquid/lfm-3-1.7b:free` | — | Kilo pool | 📝 Logs prompts/outputs; unscored |
| 10 | `kilo-gateway/recursive/flint-v1.0:free` | — | Kilo pool | 📝 Logs prompts/outputs; unscored |
| 11 | `openrouter/baidu/ernie-5.5-flash-preview:free` | — | OpenRouter 50 RPD shared | 📝 Free tier may log/train; unscored |
| 12 | `openrouter/liquid/lfm-3-1.7b:free` | — | OpenRouter 50 RPD shared | 📝 Free tier may log/train; unscored |
| 13 | `openrouter/particle-ai/particle-1:free` | — | OpenRouter 50 RPD shared | 📝 Free tier may log/train; unscored |
| 14 | `openrouter/recursive/flint-v1.0:free` | — | OpenRouter 50 RPD shared | 📝 Free tier may log/train; unscored |
| 15 | `mixlayer/qwen/qwen3.5-4b-free` | — | Unpublished | 🧪 4B micro; unscored |

**Copy-ready block:**

```text
kilo-gateway/kilo-auto/free
groq/openai/gpt-oss-20b
groq/openai/gpt-oss-120b
gemini/gemini-3.5-flash-lite
cloudflare-ai/@cf/google/gemma-4-26b-a4b-it
cloudflare-ai/@cf/zai-org/glm-4.7-flash
kilo-gateway/nvidia/nemotron-3.5-lightning:free
openrouter/nvidia/nemotron-3.5-lightning:free
kilo-gateway/liquid/lfm-3-1.7b:free
kilo-gateway/recursive/flint-v1.0:free
openrouter/baidu/ernie-5.5-flash-preview:free
openrouter/liquid/lfm-3-1.7b:free
openrouter/particle-ai/particle-1:free
openrouter/recursive/flint-v1.0:free
mixlayer/qwen/qwen3.5-4b-free
```

---

## C4 · max-long

**12 legs · Highest score 85.6% · Status: v2 · ~15/day (10 token-unverified)**

Long context (1M). 1M is model-level, not a served guarantee — probe per leg with a long document.

| # | Leg | Score | Free limit | Notes |
|---|---|---:|---|---|
| 1 | `gemini/gemini-3.8-flash` | 80.0 | 20 RPD †; 1M ctx | Baseline anchor |
| 2 | `openrouter/nvidia/nemotron-3-ultra-550b-a55b:free` | 69.0 | OpenRouter 50 RPD shared | 📝 Free tier may log/train |
| 3 | `openrouter/nvidia/nemotron-3.5-super-vl:free` | — | 1M ctx; OpenRouter 50 RPD shared | 📝 Free tier may log/train; unscored |
| 4 | `kilo-gateway/nvidia/nemotron-3-ultra-550b-a55b:free` | 69.0 | 1M ctx; Kilo pool | 📝 Logs prompts/outputs |
| 5 | `kilo-gateway/nvidia/nemotron-3.5-super-vl:free` | — | 1M ctx; Kilo pool | 📝 Logs prompts/outputs; unscored |
| 6 | `xkiro/qwen/qwen3.8-max:free` | 85.6 | 1M ctx; xKiro shared pool | |
| 7 | `xkiro/qwen/qwen3.6-plus:free` | 73.4 | 1M ctx; xKiro shared pool | |
| 8 | `xkiro/qwen/qwen3.7-max:free` | 68.8 | xKiro shared pool | |
| 9 | `gemini/gemini-3.5-flash-lite` | 75.0 | 500 RPD † | |
| 10 | `xkiro/qwen/qwen3.5-flash:free` | 64.4 | 262K served; xKiro shared pool | Served context is 262K, not 1M |
| 11 | `unorouter/nemotron-3-ultra-550b-a55b:free` | 69.0 | 1M ctx; ~1 req/min | |
| 12 | `naga-ac/nvidia/nemotron-3-ultra-550b-a55b:free` | 69.0 | 1M ctx; Naga 100 RPD shared | |

**Copy-ready block:**

```text
gemini/gemini-3.8-flash
openrouter/nvidia/nemotron-3-ultra-550b-a55b:free
openrouter/nvidia/nemotron-3.5-super-vl:free
kilo-gateway/nvidia/nemotron-3-ultra-550b-a55b:free
kilo-gateway/nvidia/nemotron-3.5-super-vl:free
xkiro/qwen/qwen3.8-max:free
xkiro/qwen/qwen3.6-plus:free
xkiro/qwen/qwen3.7-max:free
gemini/gemini-3.5-flash-lite
xkiro/qwen/qwen3.5-flash:free
unorouter/nemotron-3-ultra-550b-a55b:free
naga-ac/nvidia/nemotron-3-ultra-550b-a55b:free
```

---

## C5 · max-vision

**12 legs · Highest score 85.6% · Status: v2 · ~13/day (10 token-unverified)**

Vision + multimodal.

| # | Leg | Score | Free limit | Notes |
|---|---|---:|---|---|
| 1 | `gemini/gemini-3.8-flash` | 80.0 | 20 RPD † | Baseline anchor |
| 2 | `openrouter/nvidia/nemotron-3.5-super-vl:free` | — | 1M ctx; OpenRouter 50 RPD shared | 📝 Free tier may log/train; unscored |
| 3 | `kilo-gateway/nvidia/nemotron-3.5-super-vl:free` | — | 1M ctx; Kilo pool | 📝 Logs prompts/outputs; unscored |
| 4 | `kilo-gateway/nvidia/nemotron-3-nano-omni-30b-a3b-reasoning:free` | — | Multimodal; Kilo pool | 📝 Logs prompts/outputs; unscored |
| 5 | `openrouter/nvidia/nemotron-3-nano-omni-30b-a3b-reasoning:free` | — | Multimodal; OpenRouter 50 RPD shared | 📝 Free tier may log/train; unscored |
| 6 | `xkiro/qwen/qwen3-vl-plus:free` | — | Vision; xKiro shared pool | Unscored |
| 7 | `xkiro/qwen/qwen3.8-max:free` | 85.6 | 1M ctx; xKiro shared pool | |
| 8 | `xkiro/qwen/qwen3.6-plus:free` | 73.4 | 1M ctx; xKiro shared pool | |
| 9 | `xkiro/qwen/qwen3.6-27b:free` | 70.0 | 262K served; xKiro shared pool | |
| 10 | `xkiro/qwen/qwen3.5-flash:free` | 64.4 | 262K served; xKiro shared pool | |
| 11 | `gemini/gemini-3.5-flash-lite` | 75.0 | 500 RPD † | |
| 12 | `glm-cn/glm-4.6v-flash` | — | 128K ctx; vision; Z.AI $0 | Unscored |

**Copy-ready block:**

```text
gemini/gemini-3.8-flash
openrouter/nvidia/nemotron-3.5-super-vl:free
kilo-gateway/nvidia/nemotron-3.5-super-vl:free
kilo-gateway/nvidia/nemotron-3-nano-omni-30b-a3b-reasoning:free
openrouter/nvidia/nemotron-3-nano-omni-30b-a3b-reasoning:free
xkiro/qwen/qwen3-vl-plus:free
xkiro/qwen/qwen3.8-max:free
xkiro/qwen/qwen3.6-plus:free
xkiro/qwen/qwen3.6-27b:free
xkiro/qwen/qwen3.5-flash:free
gemini/gemini-3.5-flash-lite
glm-cn/glm-4.6v-flash
```

---

## C6 · max-private

**9 legs · Highest score 86.0% · Status: v2 · ~0.8/day counted + OVH best-effort**

Private, no-train client data ONLY. **Never nested into max-master.** Re-read each provider's terms before client work.

| # | Leg | Score | Free limit | Notes |
|---|---|---:|---|---|
| 1 | `cloudflare-ai/@cf/zai-org/glm-4.7-flash` | — | 131K served; Cloudflare 10K neurons/day shared | Unscored |
| 2 | `cloudflare-ai/@cf/google/gemma-4-26b-a4b-it` | — | Cloudflare 10K neurons/day shared | Unscored |
| 3 | `cloudflare-ai/@cf/qwen/qwen3.8-27b` | 86.0 | Cloudflare 10K neurons/day shared | |
| 4 | `cloudflare-ai/@cf/openai/gpt-oss-120b` | 33.6 | Cloudflare 10K neurons/day shared | |
| 5 | `cloudflare-ai/@cf/openai/gpt-oss-20b` | — | Cloudflare 10K neurons/day shared | Unscored |
| 6 | `ovhcloud/Qwen3.8-27B` | 86.0 | OVH no-train; best-effort (0 counted — shared anonymous bucket) | Best-effort only |
| 7 | `groq/qwen/qwen3.8-27b` | 86.0 | 131K served; Groq limits | Groq no-train (§4.2) but 30-day log retention unless ZDR |
| 8 | `groq/openai/gpt-oss-20b` | — | Groq limits | Same Groq terms; unscored |
| 9 | `groq/openai/gpt-oss-120b` | 33.6 | Groq limits | Same Groq terms |

**Copy-ready block:**

```text
cloudflare-ai/@cf/zai-org/glm-4.7-flash
cloudflare-ai/@cf/google/gemma-4-26b-a4b-it
cloudflare-ai/@cf/qwen/qwen3.8-27b
cloudflare-ai/@cf/openai/gpt-oss-120b
cloudflare-ai/@cf/openai/gpt-oss-20b
ovhcloud/Qwen3.8-27B
groq/qwen/qwen3.8-27b
groq/openai/gpt-oss-20b
groq/openai/gpt-oss-120b
```

---

## C7 · max-qwen

**6 legs · Highest score 86.0% · Status: v2 · ~3.5/day + unquantified lanes**

Qwen3.8-27B (86.0%) on every free route.

| # | Leg | Score | Free limit | Notes |
|---|---|---:|---|---|
| 1 | `groq/qwen/qwen3.8-27b` | 86.0 | 131K served; Groq limits | Groq no-train; 30-day log retention unless ZDR |
| 2 | `onomeo/qwen3.8-27b` | 86.0 | Onomeo Free pool | |
| 3 | `unorouter/qwen3.8-27b:free` | 86.0 | 65.5K served; ~1 req/min | |
| 4 | `anyapi/qwen/qwen3.8-27b:free` | 86.0 | 100K anyTokens/day | |
| 5 | `ovhcloud/Qwen3.8-27B` | 86.0 | OVH no-train; best-effort | 0 counted |
| 6 | `cloudflare-ai/@cf/qwen/qwen3.8-27b` | 86.0 | Cloudflare 10K neurons/day shared | |

**Copy-ready block:**

```text
groq/qwen/qwen3.8-27b
onomeo/qwen3.8-27b
unorouter/qwen3.8-27b:free
anyapi/qwen/qwen3.8-27b:free
ovhcloud/Qwen3.8-27B
cloudflare-ai/@cf/qwen/qwen3.8-27b
```

---

## C8 · max-nemotron

**17 legs · Highest score 69.0% · Status: v2 · ~10/day**

Nemotron family on every free route. All legs share the NVIDIA upstream — failover, not 17× volume.

| # | Leg | Score | Free limit | Notes |
|---|---|---:|---|---|
| 1 | `openrouter/nvidia/nemotron-3-ultra-550b-a55b:free` | 69.0 | OpenRouter 50 RPD shared | 📝 Free tier may log/train |
| 2 | `kilo-gateway/nvidia/nemotron-3-ultra-550b-a55b:free` | 69.0 | 1M ctx; Kilo pool | 📝 Logs prompts/outputs |
| 3 | `requesty/nvidia/nemotron-3-ultra-550b-a55b` | 69.0 | 200/day new org | |
| 4 | `naga-ac/nvidia/nemotron-3-ultra-550b-a55b:free` | 69.0 | 1M ctx; Naga pool | |
| 5 | `unorouter/nemotron-3-ultra-550b-a55b:free` | 69.0 | 1M ctx; ~1 req/min | |
| 6 | `openadapter/free/nemotron-3-ultra-550b-a55b` | 69.0 | 50 request-credits/day | Per-model credit weight unverified |
| 7 | `openrouter/nvidia/nemotron-3.5-lightning:free` | 52.8 | OpenRouter 50 RPD shared | 📝 Free tier may log/train |
| 8 | `kilo-gateway/nvidia/nemotron-3.5-lightning:free` | 52.8 | Kilo pool | 📝 Logs prompts/outputs |
| 9 | `requesty/nvidia/nemotron-3.5-lightning-30b-a3b` | 52.8 | Requesty pool | |
| 10 | `naga-ac/nvidia/nemotron-3.5-lightning:free` | 52.8 | Naga pool | |
| 11 | `unorouter/nemotron-3.5-lightning-30b-a3b:free` | 52.8 | ~1 req/min | |
| 12 | `openrouter/nvidia/nemotron-3.5-super-vl:free` | — | 1M ctx; OpenRouter 50 RPD shared | 📝 Free tier may log/train; unscored |
| 13 | `kilo-gateway/nvidia/nemotron-3.5-super-vl:free` | — | 1M ctx; Kilo pool | 📝 Logs prompts/outputs; unscored |
| 14 | `openrouter/nvidia/nemotron-3-nano-omni-30b-a3b-reasoning:free` | — | Multimodal; OpenRouter 50 RPD shared | 📝 Free tier may log/train; unscored |
| 15 | `kilo-gateway/nvidia/nemotron-3-nano-omni-30b-a3b-reasoning:free` | — | Multimodal; Kilo pool | 📝 Logs prompts/outputs; unscored |
| 16 | `requesty/nvidia/nemotron-3-nano-omni-30b-a3b-reasoning` | — | Requesty pool | Unscored |
| 17 | `requesty/nvidia/nemotron-3-nano-30b-a3b` | — | Requesty pool | Unscored |

**Copy-ready block:**

```text
openrouter/nvidia/nemotron-3-ultra-550b-a55b:free
kilo-gateway/nvidia/nemotron-3-ultra-550b-a55b:free
requesty/nvidia/nemotron-3-ultra-550b-a55b
naga-ac/nvidia/nemotron-3-ultra-550b-a55b:free
unorouter/nemotron-3-ultra-550b-a55b:free
openadapter/free/nemotron-3-ultra-550b-a55b
openrouter/nvidia/nemotron-3.5-lightning:free
kilo-gateway/nvidia/nemotron-3.5-lightning:free
requesty/nvidia/nemotron-3.5-lightning-30b-a3b
naga-ac/nvidia/nemotron-3.5-lightning:free
unorouter/nemotron-3.5-lightning-30b-a3b:free
openrouter/nvidia/nemotron-3.5-super-vl:free
kilo-gateway/nvidia/nemotron-3.5-super-vl:free
openrouter/nvidia/nemotron-3-nano-omni-30b-a3b-reasoning:free
kilo-gateway/nvidia/nemotron-3-nano-omni-30b-a3b-reasoning:free
requesty/nvidia/nemotron-3-nano-omni-30b-a3b-reasoning
requesty/nvidia/nemotron-3-nano-30b-a3b
```

---

## C9 · max-glm

**8 legs · Highest score 95.4% · Status: v2 · ~3.4/day + unquantified Runcrate weekly**

GLM family on every free route.

| # | Leg | Score | Free limit | Notes |
|---|---|---:|---|---|
| 1 | `onomeo/glm-5.3` | 95.4 | Onomeo Free pool | |
| 2 | `runcrate/zai-org/GLM-5.3` | 95.4 | Weekly allowance | |
| 3 | `unorouter/glm-5.3-flash:free` | 92.0 | ~1 req/min | |
| 4 | `runcrate/zai-org/GLM-5.3-Flash` | 92.0 | Weekly allowance | |
| 5 | `glm-cn/glm-4.7-flash` | — | Z.AI $0 | Unscored — board's GLM 4.7 69.4% is NOT this model |
| 6 | `glm-cn/glm-4.5-flash` | — | Z.AI $0 | Unscored |
| 7 | `onomeo/glm-4.7-flash` | — | Onomeo Free pool | Unscored |
| 8 | `cloudflare-ai/@cf/zai-org/glm-4.7-flash` | — | 131K served; Cloudflare 10K neurons/day | Unscored |

**Copy-ready block:**

```text
onomeo/glm-5.3
runcrate/zai-org/GLM-5.3
unorouter/glm-5.3-flash:free
runcrate/zai-org/GLM-5.3-Flash
glm-cn/glm-4.7-flash
glm-cn/glm-4.5-flash
onomeo/glm-4.7-flash
cloudflare-ai/@cf/zai-org/glm-4.7-flash
```

---

## C10 · max-xkiro

**16 legs · Highest score 85.6% · Status: v2 · 0.25/day (0.5/day after Telegram verification)**

xKiro pool, model choice not volume. One shared 500K/day pool (1M/day after Telegram verification).

| # | Leg | Score | Free limit | Notes |
|---|---|---:|---|---|
| 1 | `xkiro/qwen/qwen3.8-max:free` | 85.6 | 1M ctx | |
| 2 | `xkiro/qwen/qwen3.6-plus:free` | 73.4 | 1M ctx | |
| 3 | `xkiro/qwen/qwen3.6-max-preview:free` | 72.8 | 262K served | |
| 4 | `xkiro/qwen/qwen3.6-27b:free` | 70.0 | 262K served | |
| 5 | `xkiro/qwen/qwen3.7-max:free` | 68.8 | | |
| 6 | `xkiro/qwen/qwen3.5-flash:free` | 64.4 | 262K served | |
| 7 | `xkiro/qwen/qwen3-coder-plus:free` | — | Coder; 1M ctx | Unscored |
| 8 | `xkiro/qwen/qwen3.5-397b-a17b:free` | — | | Unscored |
| 9 | `xkiro/cohere/command-a-plus` | — | 436K ctx | Unscored |
| 10 | `xkiro/cohere/north-mini-code` | — | Coding model | Unscored |
| 11 | `xkiro/sensenova/sensenova-6.8-flash-lite` | — | | Unscored |
| 12 | `xkiro/qwen/qwen3.7-plus:free` | — | | Unscored |
| 13 | `xkiro/qwen/qwen3.7-flash:free` | — | | Unscored |
| 14 | `xkiro/qwen/qwen3-vl-plus:free` | — | Vision | Unscored |
| 15 | `xkiro/stealth/big-pickle` | — | Reasoning always on | Unscored |
| 16 | `xkiro/cohere/command-a-reasoning` | — | | Unscored |

**Copy-ready block:**

```text
xkiro/qwen/qwen3.8-max:free
xkiro/qwen/qwen3.6-plus:free
xkiro/qwen/qwen3.6-max-preview:free
xkiro/qwen/qwen3.6-27b:free
xkiro/qwen/qwen3.7-max:free
xkiro/qwen/qwen3.5-flash:free
xkiro/qwen/qwen3-coder-plus:free
xkiro/qwen/qwen3.5-397b-a17b:free
xkiro/cohere/command-a-plus
xkiro/cohere/north-mini-code
xkiro/sensenova/sensenova-6.8-flash-lite
xkiro/qwen/qwen3.7-plus:free
xkiro/qwen/qwen3.7-flash:free
xkiro/qwen/qwen3-vl-plus:free
xkiro/stealth/big-pickle
xkiro/cohere/command-a-reasoning
```

---

## C11 · max-kilo

**12 legs · Highest score 69.0% · Status: v2 · ~2/day (200 req/hr/IP)**

Kilo keyless lane. No account, no key, no card. Kilo Auto Free + NVIDIA free endpoints log prompts/outputs — no confidential data.

| # | Leg | Score | Free limit | Notes |
|---|---|---:|---|---|
| 1 | `kilo-gateway/kilo-auto/free` | — | Router over 4 Kilo free models; 200 req/hr/IP | 📝 Logs prompts/outputs; actual routing unverified |
| 2 | `kilo-gateway/nvidia/nemotron-3-ultra-550b-a55b:free` | 69.0 | 1M ctx; Kilo pool | 📝 Logs prompts/outputs |
| 3 | `kilo-gateway/nvidia/nemotron-3.5-lightning:free` | 52.8 | Kilo pool | 📝 Logs prompts/outputs |
| 4 | `kilo-gateway/nvidia/nemotron-3.5-super-vl:free` | — | 1M ctx; Kilo pool | 📝 Logs prompts/outputs; unscored |
| 5 | `kilo-gateway/nvidia/nemotron-3-nano-omni-30b-a3b-reasoning:free` | — | Multimodal; Kilo pool | 📝 Logs prompts/outputs; unscored |
| 6 | `kilo-gateway/baidu/ernie-5.5-flash-preview:free` | — | Kilo pool | 📝 Logs prompts/outputs; unscored |
| 7 | `kilo-gateway/reflection/beam-free` | — | Kilo pool | 📝 Logs prompts/outputs; unscored |
| 8 | `kilo-gateway/particle-ai/particle-1:free` | — | Kilo pool | 📝 Logs prompts/outputs; unscored |
| 9 | `kilo-gateway/recursive/flint-v1.0:free` | — | Kilo pool | 📝 Logs prompts/outputs; unscored |
| 10 | `kilo-gateway/liquid/lfm-3-1.7b:free` | — | Kilo pool | 📝 Logs prompts/outputs; unscored |
| 11 | `kilo-gateway/openrouter/free` | — | Router over OpenRouter free models; Kilo pool | 📝 Logs prompts/outputs; unscored |
| 12 | `kilo-gateway/stealth/glyph-cluster` | — | Kilo pool | 📝 Provider retains prompts/outputs; unscored |

**Copy-ready block:**

```text
kilo-gateway/kilo-auto/free
kilo-gateway/nvidia/nemotron-3-ultra-550b-a55b:free
kilo-gateway/nvidia/nemotron-3.5-lightning:free
kilo-gateway/nvidia/nemotron-3.5-super-vl:free
kilo-gateway/nvidia/nemotron-3-nano-omni-30b-a3b-reasoning:free
kilo-gateway/baidu/ernie-5.5-flash-preview:free
kilo-gateway/reflection/beam-free
kilo-gateway/particle-ai/particle-1:free
kilo-gateway/recursive/flint-v1.0:free
kilo-gateway/liquid/lfm-3-1.7b:free
kilo-gateway/openrouter/free
kilo-gateway/stealth/glyph-cluster
```

---

## C12 · max-research

**9 legs · Highest score 86.0% · Status: v2 · ~12/day (10 token-unverified)**

Research, reading + synthesizing long documents. Not code execution.

| # | Leg | Score | Free limit | Notes |
|---|---|---:|---|---|
| 1 | `groq/qwen/qwen3.8-27b` | 86.0 | 131K served; Groq limits | Groq no-train; 30-day log retention unless ZDR |
| 2 | `gemini/gemini-3.8-flash` | 80.0 | 20 RPD † | Baseline anchor |
| 3 | `gemini/gemini-3.5-flash-lite` | 75.0 | 500 RPD † | |
| 4 | `xkiro/qwen/qwen3.8-max:free` | 85.6 | 1M ctx; xKiro shared pool | |
| 5 | `xkiro/qwen/qwen3.6-plus:free` | 73.4 | 1M ctx; xKiro shared pool | |
| 6 | `xkiro/qwen/qwen3.7-max:free` | 68.8 | xKiro shared pool | |
| 7 | `xkiro/qwen/qwen3.5-flash:free` | 64.4 | 262K served; xKiro shared pool | |
| 8 | `openrouter/nvidia/nemotron-3-ultra-550b-a55b:free` | 69.0 | OpenRouter 50 RPD shared | 📝 Free tier may log/train |
| 9 | `unorouter/qwen3.8-27b:free` | 86.0 | 65.5K served; ~1 req/min | |

**Copy-ready block:**

```text
groq/qwen/qwen3.8-27b
gemini/gemini-3.8-flash
gemini/gemini-3.5-flash-lite
xkiro/qwen/qwen3.8-max:free
xkiro/qwen/qwen3.6-plus:free
xkiro/qwen/qwen3.7-max:free
xkiro/qwen/qwen3.5-flash:free
openrouter/nvidia/nemotron-3-ultra-550b-a55b:free
unorouter/qwen3.8-27b:free
```

---

## C13 · max-frontier-gated

**6 legs · Highest score 96.4% · Status: v2 · CONDITIONAL — ModelScope real-name (passport) gate · ~40/day IF the gate passes · Never a default**

| # | Leg | Score | Free limit | Notes |
|---|---|---:|---|---|
| 1 | `modelscope/deepseek-ai/DeepSeek-V4-Pro` | 96.4 | 2,000 req/day total, max 500/model | 🧪 96.4 if 0813 build, else 77.4; bare-ID routing unverified |
| 2 | `modelscope/deepseek-ai/DeepSeek-V4-Flash-0731` | 88.8 | Same ModelScope pool | 🧪 |
| 3 | `modelscope/ZhipuAI/GLM-5.2` | 82.8 | Same ModelScope pool | 🧪 |
| 4 | `modelscope/MiniMax/MiniMax-M3` | 75.0 | Same ModelScope pool | 🧪 |
| 5 | `modelscope/Qwen/Qwen3.5-397B-A17B` | — | Same ModelScope pool | 🧪 Unscored |
| 6 | `modelscope/Qwen/Qwen3-Coder-30B-A3B-Instruct` | — | Same ModelScope pool | 🧪 Unscored |

**Copy-ready block:**

```text
modelscope/deepseek-ai/DeepSeek-V4-Pro
modelscope/deepseek-ai/DeepSeek-V4-Flash-0731
modelscope/ZhipuAI/GLM-5.2
modelscope/MiniMax/MiniMax-M3
modelscope/Qwen/Qwen3.5-397B-A17B
modelscope/Qwen/Qwen3-Coder-30B-A3B-Instruct
```

---

## C14 · max-beta

**4 legs · Highest score 93.4% · Status: v2 · CONDITIONAL — SenseNova public beta · ~2/day (provisional) · Never a P-anchor**

Beta end date unpublished, can end unannounced.

| # | Leg | Score | Free limit | Notes |
|---|---|---:|---|---|
| 1 | `sensenova/kimi-k3` | 93.4 | Call cap unpublished | 🧪 Confirm the exact ID live |
| 2 | `sensenova/deepseek-v4-flash` | 88.8 | ~500 calls/5h (reported) | 🧪 Reported figure — confirm live |
| 3 | `sensenova/glm-5.2` | 82.8 | ~500 calls/5h (reported) | 🧪 Reported figure — confirm live |
| 4 | `sensenova/sensenova-6.8-flash-lite` | — | 1,500 calls/5h | 🧪 Unscored |

**Copy-ready block:**

```text
sensenova/kimi-k3
sensenova/deepseek-v4-flash
sensenova/glm-5.2
sensenova/sensenova-6.8-flash-lite
```

---

## C15 · max-overflow

**21 legs · Highest score 93.4% · Status: v2 · ~11/day**

Last resort when every flat combo is exhausted.

| # | Leg | Score | Free limit | Notes |
|---|---|---:|---|---|
| 1 | `naga-ac/nvidia/nemotron-3-ultra-550b-a55b:free` | 69.0 | Naga pool | |
| 2 | `openadapter/free/nemotron-3-ultra-550b-a55b` | 69.0 | 50 request-credits/day | Per-model credit weight unverified |
| 3 | `dgrid/dgridai/free` | — | 100 RPD | Unscored |
| 4 | `routeway/minimax-m3.1-flash:free` | — | Routeway 200 RPD shared | Unscored |
| 5 | `routeway/muse-glimmer-30b:free` | — | Routeway pool | 🧪 Limit not stated; unscored |
| 6 | `tokenharbor/deepseek-v4.1-flash:free` | — | Rolling 7-day allowance | 🧪 Allowance size unquantified; unscored |
| 7 | `tokenharbor/mimo-v2.6-flash:free` | — | Same rolling allowance | 🧪 Unscored |
| 8 | `charm-hyper/kimi-k3` | 93.4 | 100 Hypercredits/month shared | |
| 9 | `charm-hyper/glm-5.3-flash` | 92.0 | Same monthly pool | |
| 10 | `charm-hyper/qwen3.8-27b` | 86.0 | Same monthly pool | |
| 11 | `charm-hyper/minimax-m3` | 75.0 | Same monthly pool | |
| 12 | `charm-hyper/deepseek-v4.1-flash-1017` | — | Same monthly pool | Unscored |
| 13 | `charm-hyper/kimi-k3.1-pro` | — | Same monthly pool | Unscored |
| 14 | `charm-hyper/gpt-oss-120b` | 33.6 | Same monthly pool | |
| 15 | `tokenreply/minimax-m3` | 75.0 | Free-unlimited at 3 RPM (community source) | 🔍 Community source only — verify live |
| 16 | `tokenreply/google/gemma-4-26b-a4b-it` | — | Model-specific limits | 🔍 Community source; unscored |
| 17 | `y-api/deepseek/deepseek-v4-flash` | — | 0-credit pricing | 🔍 0-credit pricing unverified; unscored |
| 18 | `y-api/minimax/minimax-m2.7` | 73.8 | 0-credit pricing | 🔍 Score 73.8 as stated in the v2 decision list; 0-credit pricing unverified |
| 19 | `nous-research/stepfun/step-3.7-flash:free` | — | 50 RPM / 500K TPM | Unscored |
| 20 | `nous-research/tencent/hy4-flash:free` | — | Same Nous pool | Unscored |
| 21 | `nous-research/upstage/solar-mini4:free` | — | Same Nous pool | Unscored |

**Copy-ready block:**

```text
naga-ac/nvidia/nemotron-3-ultra-550b-a55b:free
openadapter/free/nemotron-3-ultra-550b-a55b
dgrid/dgridai/free
routeway/minimax-m3.1-flash:free
routeway/muse-glimmer-30b:free
tokenharbor/deepseek-v4.1-flash:free
tokenharbor/mimo-v2.6-flash:free
charm-hyper/kimi-k3
charm-hyper/glm-5.3-flash
charm-hyper/qwen3.8-27b
charm-hyper/minimax-m3
charm-hyper/deepseek-v4.1-flash-1017
charm-hyper/kimi-k3.1-pro
charm-hyper/gpt-oss-120b
tokenreply/minimax-m3
tokenreply/google/gemma-4-26b-a4b-it
y-api/deepseek/deepseek-v4-flash
y-api/minimax/minimax-m2.7
nous-research/stepfun/step-3.7-flash:free
nous-research/tencent/hy4-flash:free
nous-research/upstage/solar-mini4:free
```

---

## C16 · max-tiny

**11 legs · Highest score 7.8% (only scored leg) · Status: v2**

Trivial tasks only — micro models, router + trial pool. Not a refactor lane.

| # | Leg | Score | Free limit | Notes |
|---|---|---:|---|---|
| 1 | `meganova-ai/mistralai/Mistral-Small-3.2-24B-Instruct-2506` | — | 50 RPD/model | Unscored |
| 2 | `meganova-ai/meganova-ai/manta-flash-1.0` | — | 550 msgs/day total pool | Unscored |
| 3 | `meganova-ai/meganova-ai/manta-mini-1.0` | — | Same total pool | Unscored |
| 4 | `agnes/agnes-3.0-flash` | — | RPM dynamic ~10–20 | 🧪 Dynamic RPM — probe live; unscored |
| 5 | `agnes-cn/agnes-3.0-flash` | — | CN region, separate pool | 🧪 Unscored |
| 6 | `free-ai/qwen3-coder` | — | 30K tokens/day (now serves Qwen 3.6 35B) | 🔍 Exact callable string needs probe; unscored |
| 7 | `typhoon/typhoon-v2.5-30b-a3b-instruct` | — | 5 req/s, 200 req/min | Unscored |
| 8 | `sealion/aisingapore/Qwen-SEA-LION-v4.5-27B-IT` | — | 10 RPM/user; trial key | Unscored |
| 9 | `logfare/logfare/auto` | — | Router; overflow-only | 📝 All requests logged for research; only Logfare leg in v2 |
| 10 | `mixlayer/qwen/qwen3.5-4b-free` | — | Unpublished | 🧪 4B micro; unscored |
| 11 | `cohere/command-a-03-2025` | 7.8 | Trial: 1,000 calls/month total; non-production only | Only scored leg — and the score is 7.8 |

**Copy-ready block:**

```text
meganova-ai/mistralai/Mistral-Small-3.2-24B-Instruct-2506
meganova-ai/meganova-ai/manta-flash-1.0
meganova-ai/meganova-ai/manta-mini-1.0
agnes/agnes-3.0-flash
agnes-cn/agnes-3.0-flash
free-ai/qwen3-coder
typhoon/typhoon-v2.5-30b-a3b-instruct
sealion/aisingapore/Qwen-SEA-LION-v4.5-27B-IT
logfare/logfare/auto
mixlayer/qwen/qwen3.5-4b-free
cohere/command-a-03-2025
```

---

## C17 · max-master

**4 combo refs · Highest inherited score 95.4% · Status: v2**

Master meta-combo. Inherits max-hard + max-code + max-fast + max-overflow. **Import AFTER the 16 flat combos.** Excludes max-private, C13, C14, C16 and all specialists.

| # | Combo ref | Inherits | Highest score |
|---|---|---|---|
| 1 | `max-hard` (C1) | 14 legs | 95.4% |
| 2 | `max-code` (C2) | 16 legs | 86.0% |
| 3 | `max-fast` (C3) | 15 legs | 75.0% |
| 4 | `max-overflow` (C15) | 21 legs | 93.4% |

**Copy-ready block (combo names, not model IDs):**

```text
max-hard
max-code
max-fast
max-overflow
```

In `combos.json` these are stored as `combo-ref:max-hard`, `combo-ref:max-code`, `combo-ref:max-fast`, `combo-ref:max-overflow` with a `ref_combo` field (`C1`, `C2`, `C3`, `C15`).

---

## Ceiling — Pools Counted Once

Full table in [README.md](README.md#ceiling--pools-counted-once). Summary: **~30/day on paper, ~20/day high-confidence** (Gemini Flash-Lite excluded from high-confidence; C13/C14 excluded from both totals).

## Excluded Lanes

Not in any default combo — listed so leaving them out is a conscious decision. Full reasons in [README.md](README.md#excluded-lanes).

Mistral direct + xKiro (out; one Mistral Small 3.2 leg via MegaNova, C16) · Inkling (delisted) · OpenRouter Gemma 4 `:free` (functionally dead) · Onomeo `glm-5.3-flash` (paid) · Logfare model legs (disputed; only `logfare/logfare/auto` survives) · NVIDIA direct (Bangladesh-blocked) · DeepSeek V4 Pro / Kimi K3 as defaults (conditional lanes only) · DeepSeek V3.2 (dead everywhere) · OpenCode Zen (403 since 17 Sep 2026) · Antigravity (ToS, suspensions) · Muse Spark Web (ToS, fragile) · Kiro (tiny pool, ToS) · Trae (unverified) · Mistral Vibe Code (not an OmniRoute provider).

## Still Unverified

- **T-16 (§8): the single biggest open item.** No leg has answered WITH a tool call through OmniRoute yet.
- **T-1…T-15:** owner probe-script results.
- **Roster re-pull at import** (OpenRouter, Kilo, xKiro, UnoRouter, Naga, Routeway churn weekly).
- **Conditional gates:** ModelScope real-name (passport) gate, SenseNova beta end date (unpublished).
- **Open items:** Onomeo per-account vs per-model; openadapter per-model credit weight; ModelScope bare-ID routing + V4 Pro build (0813 vs undated); Kilo-auto actual routing; per-gateway served contexts.
- FREE_TIERS.md is v3.8.50 while the registry is v3.8.54 — the live catalog is authoritative at runtime.

---

*Independent research by AutomateIQ Labs — a dated snapshot shared for the community. Verify before you depend on it. License: CC BY 4.0.*
