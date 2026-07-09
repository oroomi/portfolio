# Dayo Omisakin — Builder of autonomous AI operations

I design and run **production AI-automation systems** — real businesses and tools that operate on a single VPS with minimal human steering. Below are live systems, what they do, and their operating scale.

> **How I build:** I'm an operator, not a career coder. I architect these systems end to end and direct AI coding agents (Claude Code) to implement and run them. My work is the system design, the orchestration across services, the reliability/monitoring, and a hard operating rule: **nothing sends an email, publishes a page, or moves money without a human approval tap.**

---

## Motoex — autonomous freight-quote agent (in production, for a live logistics client)

Ingests inbound freight & parts quote requests, prices them against a rate engine and live supplier parts-lookups, drafts the quote, and routes it to the operator for a one-tap approve/edit over Telegram.

- **Scale:** ~2,600 real quote requests processed · ~74% handled end-to-end automatically
- **Reliability engineering:** 9 systemd services (poller, submitter, scraper, callback handler, parts-lookup servers) · n8n orchestration · a **93-case pricing regression suite** (70 real requests + 23 spec-matrix) that gates every change · nightly regression run + daily full-pipeline self-test + health monitoring every 5 minutes, all alerting to chat on deviation

This is the piece I'm proudest of — it's production reliability engineering, not a demo. It's productized as a service at **[mishakingstrategies.com](https://mishakingstrategies.com)** — quote automation offered to freight forwarders.

---

## Data-Property Portfolio — three live Finnish data sites, run mostly autonomously

Three niche data-intelligence sites, each turning a public dataset into daily content and a subscription product — operated together on ~30 minutes/day of human steering.

| Site | What it does | Stack |
|---|---|---|
| **huomisensahko.fi** | Daily electricity-price intelligence + comparison | Astro 5 · Tailwind 4 · Cloudflare Pages |
| **hankintaviikko.fi** | Finnish public-procurement (Hilma) weekly digest | Astro 5 · Tailwind 4 · Cloudflare Pages |
| **igamingfi.com** | Finland iGaming-licensing regulatory tracker | Astro 5 · Tailwind 4 · Cloudflare Pages |

- **Auto-generated at scale:** hankintaviikko alone is **103 static pages** — a 57-week award archive and **402 auto-built entity profiles** (201 suppliers + 201 buyers) — regenerated daily from procurement data.
- **Autonomy stack:** n8n handles deterministic plumbing; cron-triggered headless Claude Code (`claude -p`) does the agent jobs (content generation, data ingest, deploy). Ran **3 days fully unattended with zero incidents.**
- **B2B outreach engine:** sender warmup, SPF/DKIM-verified domains, ledgered sends, and human approval gates on every send.

---

## GTM Autopilot — human-in-the-loop action orchestration

A Telegram queue that shows my approval-gate design philosophy: the system preps each action with exact copy-paste content, sends **one** paced morning batch (≤10 items, a ✅ per item), tracks the operator's taps, and sends exactly one gentle reminder — never a pile-up. The AI does the prep; the human does the irreversible click.

---

## The through-line

Every system above follows the same pattern: **AI does the work, deterministic code does the plumbing, and a human holds the one approval gate that matters.** I build systems that run themselves — and know exactly where a human still has to stand.

**Live proof:** [mishakingstrategies.com](https://mishakingstrategies.com) · [huomisensahko.fi](https://huomisensahko.fi) · [hankintaviikko.fi](https://hankintaviikko.fi) · [igamingfi.com](https://igamingfi.com)

*Status note: these systems are live and operating; several revenue paths are in launch, so the figures above are operational scale, not revenue.*
