# 🤖 AI Outreach Machine

100% local, zero-cost AI-powered lead generation and email outreach system.

## The Kronos Philosophy

> No paid APIs. No cloud services. No recurring SaaS costs. Everything runs locally on a single VPS.

This project proves that powerful AI-driven outreach doesn't require expensive subscriptions. The entire pipeline — from lead scraping to AI-personalized emails to campaign management — runs self-hosted on a Hetzner VPS.

## Architecture

```
┌──────────────────────────────────────────────┐
│               Hetzner VPS                    │
│                                              │
│  ┌──────────┐  ┌──────────┐  ┌───────────┐  │
│  │  Lead     │  │  Local   │  │  Email    │  │
│  │  Scraper  │→ │  LLM     │→ │  Sender   │  │
│  └──────────┘  └──────────┘  └───────────┘  │
│       │                            │         │
│       ▼                            ▼         │
│  ┌──────────┐              ┌───────────┐     │
│  │  Lead    │              │  Response  │     │
│  │  Database│              │  Tracker   │     │
│  └──────────┘              └───────────┘     │
│                                              │
│         Zero external API costs              │
└──────────────────────────────────────────────┘
```

## Pipeline

1. **Lead Discovery** — Scrapes and enriches prospects from public sources
2. **AI Personalization** — Local LLM generates personalized email copy per lead
3. **Campaign Management** — Sequences, follow-ups, and drip schedules
4. **Deliverability** — Warm-up, rotation, and reputation management
5. **Tracking** — Opens, replies, and conversion monitoring

## Key Principles

- **Self-hosted everything** — LLMs, databases, email infrastructure
- **Zero marginal cost** — Fixed VPS cost only, no per-email or per-API charges
- **Full data ownership** — No third-party data processing
- **Scalable** — Add capacity by adding VPS resources, not SaaS seats

## Tech Stack

- Local LLMs (self-hosted)
- n8n (workflow orchestration)
- Custom scraping pipelines
- SMTP infrastructure
- Linux / Hetzner VPS
- SQLite / PostgreSQL

---

*Built by [Josiah Garcia](https://www.linkedin.com/in/josiah-garcia-470890390/)*
