# Hi, I'm Kevin Mark D'Rozario

**AI Engineer building production agentic systems for D2C & performance marketing** — Meta Ads automation, AI creative/video pipelines, predictive creative modeling, zero-LLM MCP data engines, evals, and deterministic guardrails.

[![D2C Town](https://img.shields.io/badge/Live-AI%20Blocks%20D2C%20Town-15803D?style=flat-square)](https://useaiblocks.com/d2c/founders)
[![AI Blocks](https://img.shields.io/badge/Live-useaiblocks.com-111111?style=flat-square)](https://useaiblocks.com/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Kevin%20Mark%20D'Rozario-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/kevin-mark-d-rozario/)
[![Email](https://img.shields.io/badge/Email-kevinmark7498%40gmail.com-111111?style=flat-square&logo=gmail&logoColor=white)](mailto:kevinmark7498@gmail.com)

---

### Background

- **6+ years in performance marketing** across the **US, Europe, and Asia** — **$5M+ in revenue**, **1,000+ Meta campaigns**, and **600M+ users reached** across D2C/e-commerce, SaaS, EdTech, and lead-gen.
- **Left Accenture tech consulting** to build full-stack **Agentic AI systems** for e-commerce creative, media buying, and operations.
- **MBA (Finance), XLRI Jamshedpur** (#4 in India · **XAT Rank 3 / 99.997%ile** out of ~100K candidates) · **Stanford CS329Z** (*Engineering AI Agents*) · B.E. Mechanical Engineering.

---

### Flagship Systems

#### 1. [AI Blocks D2C Town](https://github.com/KevCode-Absurd/ai-blocks-ecom-os) · [Live Showcase (`useaiblocks.com/d2c/founders`)](https://useaiblocks.com/d2c/founders)
*Full-stack multi-agent operating system for D2C brands & agencies (1,100+ files · 85+ screens · 26 PRDs · 168 test suites)*
- **Creative Studio, Video Pipeline & Blind Gemini Ad Analysis:** Decomposes historical Meta video ads into unbiased visual tags and timestamped script beats (`hook` → `offer` → `cta`), runs statistical element-level ROAS lift regressions, generates 18 ready-to-test creative concepts + deep briefs (1-click Google Docs export), and runs a Static Ads Studio & 6-Stage Video Pipeline with Brand Brain fact-checking.
- **Predictive 3D Creative Vector Simulator & Oracle Early Signals:** Pure-NumPy 768-d semantic + behavioral creative vector space (`<5ms` pre-spend simulation + 30-day walk-forward backtest) alongside an Early Signals statistical engine (5-fold CV R², WLS, budget response curves) predicting 14–28 day ROAS/POAS from an ad's first 3–7 days.
- **Zero-LLM MCP Connectors & Profit CAPI Edge Worker:** Direct Python remote MCP & Graph API connectors for **Meta Ads, Shopify, Klaviyo, Google Ads, GA4, Firecrawl, and Apify** at `$0` LLM cost, plus a **Cloudflare Profit CAPI Worker** that sends real order gross profit (`AIB_GrossProfit`) to Meta without touching the store's native `Purchase` event.
- **Always-On Multi-Agent OS & Guardrails:** Headless daily sync, P0–P4 morning briefs, unified desks (Meta Ads, Google Ads, Creative, Landing/CRO, Open-SEO/AEO/GEO, Retention, Founder Profit/Stock), **1-tap Slack & WhatsApp approval webhooks**, deterministic code guardrails, and audit undo.
- **Deploy Anywhere:** 1-command synthetic demo (`python -m core.console clients/example-brand --port 8767`), native desktop app (`pywebview`), mobile PWA, or **Cloudflare BYOC Kit** (Workers + Containers + AES-256-GCM encrypted R2 OAuth vault at `~$5–$7/mo` for 1–40+ brands).

#### 2. [AI Blocks (`useaiblocks.com`)](https://github.com/KevCode-Absurd/ai-building-blocks) — *Open AI Library, Specialist Packs & Public MCP Server*
- Live catalog of **~5,500 AI blocks** (skills, workflows, agents, prompts, and mini tools) with automated safety scanning and real before/after samples.
- Public **MCP server (`/mcp`)** with specialist discovery (`find_specialist`, `prepare_specialist`), outcome-delivery planning, and golden-task role evals (`tools/eval-roles.mjs`).

#### 3. [Mercatura Client Starter](https://github.com/KevCode-Absurd/mercatura-client-starter) — *TypeScript D2C Creative, CRO & SEO Workspace*
- Isolated per-brand local workspace with explicit per-channel budget caps (text, image, video) and pilot review gates before live asset generation.

#### 4. [ecomOS](https://github.com/KevCode-Absurd/ecomOS) — *Grounded E-Commerce Intelligence Layer*
- Converts 290+ e-commerce playbooks into traceable, condition-scoped knowledge cards with semantic retrieval and source-change invalidation.

#### 5. Additional Private Systems Built in Production
- **Moonshot OS:** Vertical-first 4-lane AI operations compiler (deterministic code → cheap/local screening → smart reasoning with cross-provider failover → human exception gates) featuring multi-model `pass^k` consistency evals, shadow-model cost arbitrage, and `PROV-O` audit lineage.
- **Creative Engine:** End-to-end research-to-scripts-to-assets pipeline (customer research ingestion, verified quote extraction, audited Meta ad scripts, 12-frame PDP image templates, feedback-driven rule memory, and GEO citation outreach).

---

### Stack & Engineering Principles

**Core Stack:** Python 3.11 · TypeScript / Plain JS · DuckDB · `dlt` · NumPy / pandas · Cloudflare Workers & R2 · MCP · Claude Agent SDK / Deep Agents / LangGraph · Anthropic Claude, Gemini, OpenAI, DeepSeek · Meta Marketing API & CAPI · Shopify · Klaviyo

| Principle | In Practice |
|---|---|
| **Code does the math, models do the judgment** | Every KPI, POAS calculation, cohort, budget curve, and walk-forward backtest runs deterministically in Python/DuckDB — zero LLM-invented numbers. |
| **Zero-LLM where code wins** | Direct Python MCP and Graph API syncs move Meta, Shopify, GA4, and Klaviyo data at `$0` token cost; LLMs spend tokens strictly on creative synthesis, tagging, and diagnosis. |
| **Persistent agents with hard guardrails** | Brand Brain fact-checks, `PreToolUse` safety locks, draft-only messaging, 1-tap Slack/WhatsApp approval gates, and hash-chained audit/undo trails before any live write. |
| **Evals before hype** | Walk-forward creative backtests, 5-fold CV early-signal models, `pass^k` repeat-consistency benchmarks, bias auditors, and automated pytest + Cloudflare parity test suites. |
