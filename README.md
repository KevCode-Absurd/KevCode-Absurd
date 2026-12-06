# Hi, I'm Kevin Mark D'Rozario

**Building agentic AI systems for performance marketing** — deterministic data engines, persistent agents, evals, and guardrails.

[![Live Site](https://img.shields.io/badge/Live-useaiblocks.com-111111?style=flat-square)](https://useaiblocks.com/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Kevin%20Mark%20D'Rozario-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/kevin-mark-d-rozario/)
[![Email](https://img.shields.io/badge/Email-kevinmark7498%40gmail.com-111111?style=flat-square&logo=gmail&logoColor=white)](mailto:kevinmark7498@gmail.com)

---

### Background

- **6+ years in performance marketing** across the **US, Europe, and Asia** — **$5M+ in revenue**, **1,000+ Meta campaigns**, and **600M+ users reached** across D2C/e-commerce, SaaS, EdTech, lead-gen, and local businesses.
- **Quit my tech consulting role at Accenture** to go all-in on **Agentic AI** in performance marketing.
- **MBA (Finance), XLRI Jamshedpur** (#4 in India · **XAT Rank 3 / 99.997%ile** out of ~1L candidates) · **Stanford CS329Z** (*Engineering AI Agents*) · B.E. Mechanical Engineering.

---

### Featured Projects

#### 1. [AI Blocks D2C OS](https://github.com/KevCode-Absurd/ai-blocks-ecom-os) — *Local-First Multi-Agent OS for D2C Brands*
- **Dual-Space Creative Vector Simulator:** Couples 768-d semantic creative vectors (visual tags, 3s hooks, scripts, copy, targeting) with behavioral performance trajectories (ROAS vs. baseline, decay rate, spend elasticity) projected into 3D space with **30-day walk-forward backtesting** to simulate new creatives pre-spend.
- **Always-On Operations & Control Plane:** Headless daily sync, priority-scored P0–P4 morning briefs, Brand Brain fact-checker, Zero-CLI `.env`/MCP manager, deterministic code guardrails + audit undo, and **1,558+ passing tests**.
- **Turnkey Demo:** Ships with a pre-populated synthetic brand (`python -m core.console clients/example-brand --port 8767`).

#### 2. [AI Blocks (`useaiblocks.com`)](https://github.com/KevCode-Absurd/ai-building-blocks) — *Open AI Library, Specialist Packs & Public MCP Server*
- Live catalog of **~5,500 AI blocks** (skills, workflows, agents, prompts, minds, and mini tools) with safety scanning and real before/after samples.
- Public **MCP server (`/mcp`)** with specialist discovery (`find_specialist`, `prepare_specialist`), outcome-delivery planning, and golden-task role evals (`tools/eval-roles.mjs`).

#### 3. [Mercatura Client Starter](https://github.com/KevCode-Absurd/mercatura-client-starter) — *TypeScript D2C Creative, CRO & SEO Workspace*
- Isolated per-brand local workspace with explicit per-channel budget caps (text, image, video) and pilot review gates before live generation.

#### 4. [ecomOS](https://github.com/KevCode-Absurd/ecomOS) — *Grounded E-Commerce Intelligence Layer*
- Converts 290+ e-commerce source playbooks into traceable, condition-scoped knowledge cards with semantic retrieval and source-change invalidation.

---

### Engineering Principles

| Principle | In Practice |
|---|---|
| **Code does the math, models do the judgment** | Every KPI, cohort, elasticity curve, and backtest runs deterministically in Python/DuckDB — no LLM-invented numbers. |
| **Persistent agents with hard guardrails** | Human-in-the-loop approval gates, draft-only writes, structured run logs, and full audit/undo trails before any live change. |
| **Evals before hype** | Walk-forward backtests for creative prediction and golden-task eval harnesses for specialist agents. |
