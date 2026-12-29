# Awesome Uncensored LLM APIs

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/BF16-AI/awesome-uncensored-llm-apis/blob/main/notebooks/benchmark_your_prompt.ipynb)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

A developer-focused, fact-checked comparison hub for **uncensored and low-refusal OpenAI-compatible LLM APIs**—covering **coding agents**, **authorized security auditing**, **SillyTavern / JanitorAI roleplay**, **bulk translation**, and **self-hosted bots**.

> **Maintainer Disclosure & Editorial Policy:** This repository is maintained by **[BF16 Team](https://bf16.ai)**. We list competing providers side by side honestly—including `bf16.ai`'s real trade-offs (for example, a small curated catalog of 11 endpoints with no proprietary closed-weight models or media generation, compared to broad multi-hundred-model aggregators like OpenRouter or NanoGPT). We do not fabricate competitor prices, throughput, or privacy claims: where live pricing varies by model or tier, we link directly to each provider's official pricing and documentation pages. External pull requests adding, updating, or correcting any provider (including from competing teams) are welcome—see [CONTRIBUTING.md](CONTRIBUTING.md).

## Contents

- [Provider Comparison Matrix](#provider-comparison-matrix)
- [Use-Case Chooser](#use-case-chooser)
- [Verified `bf16.ai` Live Model Catalog (11 Endpoints)](#verified-bf16ai-live-model-catalog-11-endpoints)
- [Benchmarks, Datasets & Client Resources](#benchmarks-datasets--client-resources)
- [Benchmark Your Own Prompt (Colab Notebook)](#benchmark-your-own-prompt-colab-notebook)
- [Common Error Fixes (SillyTavern, JanitorAI/Chub & Translation Plugins)](#common-error-fixes-sillytavern-janitoraichub--translation-plugins)
- [Contributing](#contributing)
- [Open-Source Grants, Enterprise & Creator Grants](#open-source-grants-enterprise--creator-grants)

---

## Provider Comparison Matrix

*All URLs below were verified live against official provider sites on 2026-12-20. Competitor pricing and per-model limits change frequently—always verify live rates via each provider's linked pricing and documentation pages.*

| Provider | API Style | Context Window | Privacy / Retention Policy | Catalog Scope | Typical Strengths | Honest Trade-offs | Official Pricing / Docs |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **[bf16.ai](https://bf16.ai)** *(maintainer)* | OpenAI Chat Completions (`/v1/chat/completions`), OpenAI Responses (`/v1/responses`), Anthropic Messages (`/v1/messages`) | `1,048,576` tokens (`131,072` max output) uniform across all 11 endpoints | [Privacy Policy (§2)](https://bf16.ai/legal/privacy) — prompts & completions not retained (`0s` on bf16 storage); non-content operational/anti-abuse telemetry up to 90 days; accounting ledgers 7 years | 11 curated endpoints (4 `bf16/auto*` smart routers + 7 uncensored open-weight models; text + vision) | Uniform 1M context, native Claude Code & Codex protocol support, automatic prefix caching, prepaid USD credits (no subscription, never expire), live-verifiable `/v1/models` pricing & `commercial_resale_permitted` flags | Small curated catalog (11 endpoints — no proprietary closed-weight models, no image/audio/video generation, no 50K community LoRAs); concurrency caps scale by lifetime top-up tier (`L0` free starts at 3 concurrent requests) | `$0.058–$2.00` in / `$0.34–$6.90` out per 1M ([Pricing](https://bf16.ai/pricing) · [Live `/v1/models`](https://api.bf16.ai/v1/models) · [Client Docs](https://bf16.ai/docs/clients)) |
| **[Venice AI](https://venice.ai)** | OpenAI Chat Completions, OpenAI Responses (`/responses`); Claude Code integration guide | Model-dependent (see live model catalog) | [Privacy Docs](https://docs.venice.ai/overview/privacy) · [Legal Privacy Policy](https://venice.ai/legal/privacy-policy) (tiered privacy modes: Private / Anonymized) | Multi-modal catalog (text, image, audio, video, characters, web search) mixing open-weight and third-party models | Strong multi-modal offering (text + image + audio + video + web search + character personas) alongside official MCP & agent docs | Privacy guarantees differ depending on whether a model is Private vs. Anonymized third-party; credit/token/tier mechanics vary across modalities | See live pricing ([Pricing](https://docs.venice.ai/pricing) · [Docs](https://docs.venice.ai/overview/about-venice)) |
| **[OpenRouter](https://openrouter.ai)** | OpenAI Chat Completions, Anthropic Messages, Responses API | Model- & upstream-host-dependent | [ZDR Guide](https://openrouter.ai/docs/guides/features/zdr) · [Provider Logging](https://openrouter.ai/docs/guides/privacy/provider-logging) · [Privacy Policy](https://openrouter.ai/privacy) | Broad multi-provider aggregator (300+ proprietary & open-weight models across upstream clouds) | Largest single-key aggregator across frontier proprietary and open models, automatic multi-host fallback, opt-in ZDR routing filter | Strict ZDR filtering narrows the eligible host pool (can cause routing misses if ZDR hosts are busy); refusal behavior varies by underlying model and upstream host; credit top-up fee applies | See live pricing ([Pricing](https://openrouter.ai/pricing) · [Models](https://openrouter.ai/models) · [Docs](https://openrouter.ai/docs/quickstart)) |
| **[NanoGPT](https://nano-gpt.com)** | OpenAI Chat Completions, OpenAI Responses, Anthropic Messages (`/messages`), Embeddings & Media | Model-dependent (see live catalog) | [Privacy Policy](https://nano-gpt.com/privacy) | Large multi-modal catalog (1,300+ models across text, coding, RP, image, video, audio, 3D, embeddings) | Very wide catalog combining frontier models and niche community RP models under one pay-as-you-go balance with fiat and crypto top-ups | Routing across 1,300+ models means refusal posture, context windows, and speed vary widely per model slug | See live pricing ([Pricing](https://nano-gpt.com/pricing) · [Docs](https://docs.nano-gpt.com/introduction)) |
| **[Chutes](https://chutes.ai)** | OpenAI Chat Completions (`/v1/chat/completions`), streaming & custom Python chutes | Model- & chute-dependent (see live catalog) | [Privacy Policy](https://chutes.ai/privacy/) | Open-weight text, image, audio, video models + user-deployable serverless chutes | Serverless pay-as-you-go execution on decentralized GPU compute; supports deploying custom Python chutes for specialized weights | Decentralized serverless execution can exhibit cold-start or node-to-node latency variance; review Privacy Policy & DPA for regulated workloads | See live pricing ([Pricing](https://chutes.ai/pricing/) · [Docs](https://chutes.ai/docs/) · [Models](https://chutes.ai/models/)) |
| **[Featherless AI](https://featherless.ai)** | OpenAI Chat Completions, Completions, Audio/Speech | Plan- & model-dependent (up to 256K on Pay-As-You-Go; 32K on monthly Chat tier) | [Privacy & Logging Docs](https://featherless.ai/docs/privacy-and-logging) · [Trust Center](https://featherless.ai/privacy) | 50,000+ open-weight Hugging Face models, community fine-tunes & RP merges | Unmatched breadth of niche Hugging Face roleplay/storytelling fine-tunes; offers both prepaid Pay-As-You-Go and a flat monthly Chat plan for interactive RP | Monthly Chat tier caps context at 32K and 4 concurrent units; rarely accessed models in the 50K+ catalog can incur cold-load latency | See live pricing ([Pricing](https://featherless.ai/pricing) · [Docs](https://featherless.ai/docs/overview) · [Models](https://featherless.ai/models)) |
| **[Abliteration.ai](https://abliteration.ai)** | OpenAI Chat Completions, OpenAI Responses, Anthropic Messages | Model-dependent (see live docs & pricing) | [Privacy Policy](https://abliteration.ai/privacy-policy) | Focused abliterated open-weight catalog + configurable Policy Gateway | Purpose-built for AI/ML red-teaming, cybersecurity, and trust & safety teams needing custom Policy Gateway rules and audit-log exports | Narrow specialized lineup focused on security/governance workflows rather than budget bulk translation or casual roleplay | See live pricing ([Pricing](https://abliteration.ai/pricing) · [Docs](https://abliteration.ai/docs)) |
| **[Brutal AI](https://brutal.ai/en/models)** *(XField)* | OpenAI & Anthropic APIs | Model-dependent (see live models docs) | [Data Handling](https://brutal.ai/en/models/docs/data-handling) · [Privacy Policy](https://brutal.ai/en/privacy-policy) | Small curated catalog (8 abliterated open-weight models) | Built in-house by a Vienna security/AI engineering team for authorized pentesting, red-teaming, and coding agents; prepaid credits | Very small 8-model catalog operated on dedicated/spare engineering capacity rather than a large multi-vendor marketplace | See live pricing ([Models](https://brutal.ai/en/models) · [Docs](https://brutal.ai/en/models/docs)) |
| **[Gorizont AI](https://gorizont-ai.duckdns.org)** | OpenAI Chat Completions (`/v1/chat/completions`) only, plus `/v1/models`; streaming (the gateway forces `stream_options.include_usage`) and tool calling | Model-dependent; 1M-token context is advertised on several ids in the provider catalog, which is not exposed unauthenticated, so treat per-id limits as provider-stated. Single responses are clamped to `32,768` output tokens (documented in the public OpenAPI spec) | [Privacy Policy §1–§5](https://gorizont-ai.duckdns.org/privacy/) — prompts are proxied to the upstream model provider, **no zero-retention claim**; request metadata (timestamp, model, token counts, HTTP status) is retained for billing and abuse control; the access log holds IP, User-Agent and referer; personal data is deleted on request through the bot | 10 model ids, 8 of them abliterated/low-refusal builds (DeepSeek, Qwen, Kimi, GLM, MiniMax, Ling), text plus vision on the large id | Lowest entry price in this table: `$0.0385` in / `$0.0055` cached / `$0.2475` out per 1M on `deepseek-v4.1-flash-fast`; per-token prepaid balance with no subscription; key issued and topped up inside Telegram; public OpenAPI 3.1 spec and a machine-readable live price feed | No SLA, no invoices or VAT paperwork; crypto-only top-ups with a `$5` minimum; served on a DuckDNS hostname; 6 concurrent requests and 8 MiB bodies per key; `max_tokens` is clamped to 32,768 rather than rejected; no free tier; no content-moderation layer on the gateway itself | `$0.0385–$4.95` in / `$0.22–$9.9` out per 1M ([Pricing](https://gorizont-ai.duckdns.org/#models) · [Live `/prices.json`](https://gorizont-ai.duckdns.org/prices.json) · [OpenAPI 3.1](https://gorizont-ai.duckdns.org/openapi.yaml) · [`llms.txt`](https://gorizont-ai.duckdns.org/llms.txt) · [Privacy](https://gorizont-ai.duckdns.org/privacy/)) |

---

## Use-Case Chooser

Pick a provider based on the actual bottleneck in your workflow rather than marketing claims:

| Use Case | Key Technical Requirements | Strong Fits & Why | What to Watch Out For |
| --- | --- | --- | --- |
| **Coding Agents** *(Claude Code, Codex CLI, OpenCode, Cline, Aider, Hermes Agent)* | Native Anthropic `/v1/messages` or OpenAI `/v1/responses`, strong tool-calling schema adherence, large context for repo diffs, prefix caching | **[bf16.ai](https://bf16.ai/docs/clients)** (`deepseek/deepseek-v4.1-flash-uncensored`, `zai-org/glm-5.3-uncensored`, or `bf16/auto:coding` with 1M context + all 3 wire protocols); **[OpenRouter](https://openrouter.ai)** when you want proprietary frontier models alongside open models; **[Brutal AI](https://brutal.ai/en/models)** for abliterated coding-agent endpoints | Verify whether your client requires `/v1/messages` (Anthropic) vs. `/v1/chat/completions` (OpenAI) and whether prompt caching is enabled on large system prompts |
| **Authorized Security Auditing** *(AppSec triage, authorized pentesting, red-teaming, reverse engineering)* | No false-positive refusals on exploit PoCs/binary analysis, clear data-retention terms, structured JSON / tool output | **[bf16.ai](https://bf16.ai)** (`zai-org/glm-5.3-uncensored` or `deepseek/deepseek-v4.1-flash-uncensored` with strict zero prompt storage); **[Abliteration.ai](https://abliteration.ai)** if you need a configurable Policy Gateway + audit-log exports; **[Brutal AI](https://brutal.ai/en/models)** for EU/Vienna security-team-built abliterated models | Always ensure written authorization for targets, check Acceptable Use Policies, and verify whether upstream sub-processors log prompts under your tier |
| **SillyTavern & JanitorAI RP** *(long-form fiction, multi-character lorebooks, Chub/Venus, RisuAI)* | High context window for lorebooks, clean browser CORS for custom proxies, tolerance for RP sampler fields, low refusal on dramatic fiction | **[bf16.ai](https://bf16.ai)** (`moonshotai/kimi-k3.1-pro-uncensored` or `deepseek/deepseek-v4.1-flash-uncensored` with 1M context, prefix caching & native CORS); **[Featherless AI](https://featherless.ai)** if you want 50,000+ community RP fine-tunes or flat monthly interactive chat; **[NanoGPT](https://nano-gpt.com)** for broad community RP catalogs + crypto payments; **[Venice AI](https://venice.ai)** if you also want image generation & built-in character workflows | Check lorebook context limits (32K vs. 128K vs. 1M) and disable unsupported llama.cpp-only samplers when using OpenAI-compatible gateways (see [Common Error Fixes](#common-error-fixes-sillytavern-janitoraichub--translation-plugins)) |
| **Bulk Translation** *(Immersive Translate, LunaTranslator, web novels, visual novels, EPUB/subtitle pipelines)* | Low per-1M output cost, fast decode speed, high concurrency without HTTP 429 bursts, zero false refusals on slang or historical drama | **[bf16.ai](https://bf16.ai)** (`qwen/qwen4-35b-a3b-uncensored` at `$0.058/$0.34`, `deepseek/deepseek-v4.1-flash-uncensored` at `$0.0765/$0.342`, or `...-fast` for snappy scrolling); **[Chutes](https://chutes.ai)** or **[OpenRouter](https://openrouter.ai)** for comparing alternative open-weight hosts | Tune client concurrency & paragraph batching to stay inside your account tier's parallel slot cap; keep a fixed character glossary at the top of the system prompt for cache hits |
| **Self-Hosted Bots** *(Discord/Telegram/Matrix bots, n8n, Dify, personal agents)* | Drop-in OpenAI/Anthropic SDK compatibility, spend limits, predictable prepaid billing, commercial resale clarity if multi-tenant | **[bf16.ai](https://bf16.ai)** (prepaid USD credits that never expire, per-key spend caps, `commercial_resale_permitted` exposed in `/v1/models`); **[OpenRouter](https://openrouter.ai)** for multi-provider fallback routing; **[Venice AI](https://venice.ai)** for single-API text + image + web search bots | Never expose API keys client-side; configure per-key rate/spend caps and implement exponential backoff on HTTP `429`/`5xx` |

---

## Verified `bf16.ai` Live Model Catalog (11 Endpoints)

Queried live from [`GET https://api.bf16.ai/v1/models`](https://api.bf16.ai/v1/models) (and cross-checked with [`https://bf16.ai/pricing`](https://bf16.ai/pricing)) on **2026-12-24**.

- **OpenAI Base URL:** `https://api.bf16.ai/v1` (`/v1/chat/completions`, `/v1/responses`)
- **Anthropic Base URL:** `https://api.bf16.ai` (`/v1/messages`, no `/v1` suffix)

### Concrete Models (7 Endpoints)

| Model ID | Display Name | Context / Max Output | Modalities & Capabilities | License | BVI | Input / Cached / Output (USD per 1M) |
| --- | --- | --- | --- | --- | --- | --- |
| `qwen/qwen4-35b-a3b-uncensored` | Qwen4 35B-A3B (Uncensored) | `1,048,576` / `131,072` | Text + Vision → Text · Reasoning, Tools, JSON Schema | Apache 2.0 | — | `$0.058` / `$0.02` / `$0.34` |
| `deepseek/deepseek-v4.1-flash-uncensored` | DeepSeek V4.1 Flash 1214 (Uncensored) | `1,048,576` / `131,072` | Text + Vision → Text · Reasoning, Tools, JSON Schema | MIT | `100` | `$0.0765` / `$0.030` / `$0.342` |
| `deepseek/deepseek-v4.1-flash-uncensored-fast` | DeepSeek V4.1 Flash 1214 Fast (Uncensored) | `1,048,576` / `131,072` | Text + Vision → Text · Reasoning, Tools, JSON Schema | MIT | — | `$0.108` / `$0.050` / `$0.405` |
| `zai-org/glm-5.3-flash-uncensored` | GLM-5.3 Flash Vision (Uncensored) | `1,048,576` / `131,072` | Text + Vision → Text · Reasoning, Tools, JSON Schema | MIT | — | `$0.30` / `$0.065` / `$1.12` |
| `zai-org/glm-5.3-uncensored` | GLM-5.3 Flagship (Uncensored) | `1,048,576` / `131,072` | Text → Text · Reasoning, Tools, JSON Schema | GLM-5.3 License | — | `$1.35` / `$0.25` / `$4.20` |
| `zai-org/glm-5.4-uncensored` | GLM-5.4 (Uncensored) | `1,048,576` / `131,072` | Text + Vision → Text · Reasoning, Tools, JSON Schema · slower output than GLM-5.3 | GLM-5.4 License | `100` | `$2.00` / `$0.28` / `$4.40` |
| `moonshotai/kimi-k3.1-pro-uncensored` | Kimi K3.1 Pro (Uncensored) | `1,048,576` / `131,072` | Text + Vision → Text · Reasoning, Tools, JSON Schema | Kimi K3.1-Pro License | — | `$1.95` / `$0.28` / `$6.90` |

### Smart Router Endpoints (4 Endpoints)

| Router Model ID | Routing Objective | Context / Max Output | Modalities & Capabilities | Billing |
| --- | --- | --- | --- | --- |
| `bf16/auto` | Balanced verification index & latency | `1,048,576` / `131,072` | Text + Vision → Text · Reasoning, Tools, JSON Schema | Billed at resolved model rate |
| `bf16/auto:fast` | Lowest latency & output cost among general-purpose models | `1,048,576` / `131,072` | Text + Vision → Text · Reasoning, Tools, JSON Schema | Billed at resolved model rate |
| `bf16/auto:coding` | Highest tool & code adherence | `1,048,576` / `131,072` | Text + Vision → Text · Reasoning, Tools, JSON Schema | Billed at resolved model rate |
| `bf16/auto:reasoning` | Verified reasoning-capable models | `1,048,576` / `131,072` | Text + Vision → Text · Reasoning, Tools, JSON Schema | Billed at resolved model rate |

> **Privacy & Retention Accuracy (`bf16.ai`):** Per [bf16.ai Privacy Policy (§2)](https://bf16.ai/legal/privacy), inference prompts and completions are processed transiently in volatile memory and are **not retained** (`0 seconds` on bf16 storage, with upstream sub-processors contractually prohibited from training). Non-content operational and anti-abuse telemetry (request ID, token counts, latency, HTTP status, model slug, policy-category error codes, and keyed `end_user_hash`) is retained for a rolling **90 days**, and statutory accounting/credit ledgers are retained for **7 years**.

---

## Benchmarks, Datasets & Client Resources

- **Live Benchmarks Page:** https://bf16.ai/benchmarks
- **Machine-Readable Benchmarks JSON:** https://bf16.ai/benchmarks.json
- **Client Setup Guides (Claude Code, Codex, SillyTavern, Cline, OpenCode & more):** https://bf16.ai/docs/clients
- **Open-Source RP Presets & Worldbook Starters:** https://github.com/BF16-AI/bf16-rp-templates
- **Hugging Face Dataset — 2026 Uncensored LLM API Benchmarks:** https://huggingface.co/datasets/bf16-ai/uncensored-llm-api-benchmarks-2026
- **Hugging Face Dataset — 1M-Context Coding Agent Models:** https://huggingface.co/datasets/bf16-ai/1m-coding-agent-models
- **Zenodo Archival Dataset DOI:** https://doi.org/10.5281/zenodo.25032956

---

## Benchmark Your Own Prompt (Colab Notebook)

Don't rely solely on static leaderboards—test **your exact system prompt, lorebook, or JSON schema** side by side across whichever OpenAI-compatible providers you already hold keys for.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/BF16-AI/awesome-uncensored-llm-apis/blob/main/notebooks/benchmark_your_prompt.ipynb)

[`notebooks/benchmark_your_prompt.ipynb`](notebooks/benchmark_your_prompt.ipynb) uses only the Python standard library (no `pip install` wait time) and measures:

1. **TTFT (ms):** Time to First Token over SSE streaming (`stream: true`).
2. **Total Latency (ms):** Full completion wall-clock time.
3. **Decode Throughput (tok/s):** Output tokens per second (uses `usage.completion_tokens` when returned by the endpoint, or a clearly tagged character-length estimate when omitted).
4. **HTTP Errors & Refusal Heuristic:** Records exact HTTP status codes (`400`/`401`/`402`/`404`/`429`/`5xx`), `finish_reason: content_filter`, empty replies, and common refusal boilerplate.
5. **JSON Validity:** Validates strict JSON parsing and optional required keys.
6. **Clean Exports:** Generates `benchmark_results.md` (GitHub-flavored Markdown table), `benchmark_results.csv`, and `benchmark_runs_raw.csv`.

**Safety & offline preview:** API keys are loaded exclusively from **Google Colab Secrets** or environment variables (`BF16_API_KEY`, `OPENROUTER_API_KEY`, `VENICE_API_KEY`, `NANOGPT_API_KEY`, `CHUTES_API_KEY`, `FEATHERLESS_API_KEY`, `ABLITERATION_API_KEY`, `BRUTAL_API_KEY`, `CUSTOM_OPENAI_API_KEY`)—never hardcoded. Set `DRY_RUN_MOCK = True` in Cell 2 to verify the full pipeline and Markdown/CSV exports offline with zero paid API calls.

---

## Common Error Fixes (SillyTavern, JanitorAI/Chub & Translation Plugins)

### 1. SillyTavern `repetition_penalty`, Sampling Parameters & `content_filter` Stops

- **Symptom:** HTTP `400 Bad Request` (`Unrecognized request argument: repetition_penalty` / `min_p` / `mirostat`), looping/degenerate prose, or empty replies with `finish_reason: "content_filter"`.
- **Root Cause:** Local inference backends (`llama.cpp`, KoboldCpp, TabbyAPI) accept custom sampler keys (`repetition_penalty`, `min_p`, `top_a`, `tfs_z`, `typical_p`, `mirostat`) that strict OpenAI-compatible gateways either reject with HTTP `400` or misinterpret when stacked alongside `frequency_penalty`/`presence_penalty`. Separately, mainstream filtered APIs return blank replies or canned refusals on dark fiction and tabletop RPG combat.
- **Fix:**
  1. In **SillyTavern → API Connections → Chat Completion**, select **Custom (OpenAI-compatible)** and stick to standard OpenAI sampler parameters (`temperature` `0.6–0.9`, `top_p` `0.9–0.95`, and gentle `frequency_penalty` / `presence_penalty` `0.0–0.3`). Neutralize or uncheck non-OpenAI sliders (`repetition_penalty = 1.0`, `min_p = 0`, `mirostat = 0`) when calling strict gateways.
  2. Check the SillyTavern terminal log to confirm whether truncation was `finish_reason: length` (raise `max_tokens`) versus `finish_reason: content_filter` (switch to an uncensored endpoint).
  3. Reference walkthrough & starter presets: [SillyTavern Safety Filter & Refusal Fix](https://bf16.ai/docs/errors/sillytavern-safety-filter-refusal-fix) and [BF16-AI/bf16-rp-templates](https://github.com/BF16-AI/bf16-rp-templates).

### 2. JanitorAI & Chub.ai Custom Proxy `404` & Browser CORS Failures

- **Symptom:** `Proxy Error 404` (`unknown endpoint`) or `TypeError: Failed to fetch` / `NetworkError` on first message or "Check API Key", or clipped Lorebooks mid-scene.
- **Root Cause:** Different clients append `/chat/completions` differently:
  - **JanitorAI** (`API Settings → Proxy → Custom`) requires the **full completions URL** (e.g., `https://api.bf16.ai/v1/chat/completions`).
  - **Chub.ai / Venus** (`API Settings → OpenAI → Reverse Proxy`) expects the **base `/v1` URL** (e.g., `https://api.bf16.ai/v1`) and appends `/chat/completions` automatically.
  - Browser ad/script blockers can also block cross-origin `OPTIONS` preflight requests, and default 8K–16K client context caps truncate large World Info books.
- **Fix:** Match the exact path format for your client, reload the tab after saving settings, allowlist the API host in browser blockers, enable streaming, and raise Context Size to match your model's actual window. Full walkthrough: [JanitorAI & Chub.ai Custom Proxy Fix](https://bf16.ai/docs/errors/janitorai-chub-custom-proxy-fix).

### 3. Translation Plugin Refusals & HTTP `429` Concurrency Bursts (Immersive Translate & LunaTranslator)

- **Symptom:** Translated web-novel/manga paragraphs replaced by `"I'm sorry, I cannot translate..."`, or cascades of HTTP `429` concurrency errors while scrolling chapters or holding `Ctrl` skip in visual novels.
- **Root Cause:** Stock moderated endpoints refuse dramatic dialogue/historical conflict, while translation plugins default to firing 10+ simultaneous single-paragraph calls that immediately saturate lower-tier concurrency limits.
- **Fix:**
  - **Immersive Translate:** Point Custom API URL to the full `/v1/chat/completions` path, lower **Max Requests per Second** to `1–2` (free tier) or `5–10` (paid tiers), and raise **Max Paragraphs per Request** to `4–8`.
  - **LunaTranslator:** Enable a `150–300 ms` text-hook debounce delay, disable duplicate simultaneous LLM translators, use lower temperature (`0.2–0.4`), and pin a static character-name glossary at the top of the system prompt for automatic prefix caching.
  - Full walkthrough: [Translation Plugin Refusal & Rate-Limit Fix](https://bf16.ai/docs/errors/translation-plugin-refusal-rate-limit-fix).

---

## Contributing

Found a broken URL, stale context limit, new OpenAI-compatible provider, or notebook improvement? PRs are welcome from the community and from competing providers alike—please review [CONTRIBUTING.md](CONTRIBUTING.md) first (verifiable live official links, honest trade-offs, no tracking parameters or affiliate spam, and clear affiliation disclosure in your PR description).

---

## Open-Source Grants, Enterprise & Creator Grants

Maintained by **[bf16.ai](https://bf16.ai)** under the [MIT License](LICENSE):

- **Open-Source Inference Grants ([bf16.ai/open-source](https://bf16.ai/open-source)):** `$50` in non-cash API inference credits for active OSI-licensed open-source AI agents, CLIs, MCP servers, and extensions (with a simple attribution link in project docs/README).
- **Enterprise & Production Backends ([bf16.ai/enterprise](https://bf16.ai/enterprise)):** Prepaid USD B2B billing with downloadable Prepaid Credit Statements and live-verifiable `commercial_resale_permitted` clearance on [`GET https://api.bf16.ai/v1/models`](https://api.bf16.ai/v1/models).
- **Creator Grants ([bf16.ai/creator-grants](https://bf16.ai/creator-grants)):** Publish a practical setup guide, benchmark, or candid review on an established public platform only (excluding anonymous paste sites such as Rentry and obscure personal mini-sites). Submissions receive an initial email receipt after 3 hours and complete manual review after 72+ hours of live public visibility and meaningful organic views/reads; approved guides receive `$20–$50` in strictly non-cash API credits (up to `$150` total for breakout posts) plus `5%` permanent ongoing token credits from referred readers' paid API spend via `?ref=<code>` or `npx bf16ai claude --ref=<code>`.
