# Khadim Hussain

### Full-Stack SaaS & AI Engineer · MCP Servers · AI Booking & Support Agents · Agent Evals

**I build SaaS products and safe AI integrations — agents that propose, humans or hard constraints that dispose.**

8+ years shipping production web applications for clients across Europe, the Middle East and North America. Core stack: Next.js · TypeScript · Python/FastAPI · Supabase/PostgreSQL · Stripe.

[![Portfolio](https://img.shields.io/badge/prfdesigner.com-000000?style=for-the-badge&logo=firefox&logoColor=white)](https://www.prfdesigner.com/portfolio)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/khadim-hussain-432b3383/)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:contact@prfdesigner.com)

---

## What I work on

- **MCP servers & AI agent tooling** — connecting products and APIs to AI agents through the Model Context Protocol, with OAuth 2.1, scoped tools, idempotency, rate limits and immutable audit logs
- **AI booking & support agents** — real availability, holds, reschedule/cancel proposals, citation-grounded answers, human-approved drafts; the model never confirms its own changes or executes financial actions
- **Agent evals & release gates** — deterministic checks before any model judge, CI gates that fail a release when quality, safety, cost or latency regresses
- **SaaS & multi-tenant platforms** — auth, roles, row-level security, subscription billing, admin dashboards
- **Booking & operations systems** — availability logic, scheduling, POS, payments, real-time order flows

## Featured open source

### 1. Salon MCP Booking Agent

[**salon-mcp-booking-agent**](https://github.com/khadim123/salon-mcp-booking-agent) — an AI agent can check availability and place a 10-minute hold, but can **never confirm its own change**: confirmation is out-of-band, and double-booking is prevented by PostgreSQL itself (a GiST exclusion constraint), not by hoping the model behaves.

- Exactly 5 scoped tools; no confirmation tool is exposed to the model
- Official Python MCP SDK v2, Streamable HTTP + stdio, OAuth 2.1
- Mandatory idempotency keys, rate limits, immutable audit log, 30-scenario release gate
- Honest label: demo with invented data, not a live salon deployment

**Stack:** Python · FastAPI · PostgreSQL · Supabase

### 2. LeadFlow — human-in-the-loop AI lead research

[![CI](https://github.com/khadim123/swiss-lead-research-workflow/actions/workflows/ci.yml/badge.svg)](https://github.com/khadim123/swiss-lead-research-workflow/actions)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://github.com/khadim123/swiss-lead-research-workflow/blob/main/LICENSE)

[**swiss-lead-research-workflow**](https://github.com/khadim123/swiss-lead-research-workflow) — give it a Swiss company's public website, get back **sourced company facts, an explainable lead score and a French or English outreach draft that a person must approve**. Nothing is ever sent.

- Every accepted fact carries its page URL and a verbatim quote; scoring is written YAML rules, never a model's opinion
- Human approval gate by construction — no SMTP, no mail API, no send route or button
- 236 pytest tests, Next.js review UI, fully offline synthetic demo (stub-model benchmark labelled as such; real-model evaluation marked PENDING)

**Stack:** Python · FastAPI · PostgreSQL 17 · Next.js 16 · TypeScript · Docker · GitHub Actions

### 3. YouTube MCP Server

[**youtube-mcp**](https://github.com/khadim123/youtube-mcp) — 8 tools over the YouTube Data API v3 + Analytics APIs (videos, scheduling, thumbnails, channel analytics) for any MCP client. Python standard library only, OAuth2, 23 offline tests with CI.

## Selected production work

Case studies at [prfdesigner.com/portfolio](https://www.prfdesigner.com/portfolio):

| Product | What it does | Stack |
| :--- | :--- | :--- |
| **Gym Nail Lounge** | Multi-tenant salon booking SaaS — tenant isolation, 6-step booking flow, staff scheduling | Next.js · Supabase · Tailwind |
| **BistroOS** | Restaurant OS — online ordering, real-time kitchen display, payment handling | Next.js · Supabase · Stripe |
| **Actiness Méthode** | Coaching platform — diagnostic quiz, Stripe → automated onboarding via webhooks, admin analytics | Next.js · Supabase · Stripe |
| **Atlas Suisse** | Swiss financial advisory — multi-step analysis funnel, live consultation booking | Next.js · TypeScript |

## More public repositories

| Repository | What it is | Stack |
| :--- | :--- | :--- |
| [**Redacted Activity Feed**](https://github.com/khadim123/redacted-activity-feed) | Activity-feed service that strips personal data before storage, tenant-scoped API, cursor pagination | TypeScript · Node.js |
| [**robotscout**](https://github.com/khadim123/robotscout) | CLI + library for `robots.txt` rule checks and sitemap discovery — built for ethical crawling | TypeScript · Node.js |
| [**proxy-scout**](https://github.com/khadim123/proxy-scout) | CLI + library for checking HTTP/HTTPS proxy health, latency and exit IP | TypeScript · Node.js |

## Tech stack

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white)
![Stripe](https://img.shields.io/badge/Stripe-635BFF?style=for-the-badge&logo=stripe&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![WordPress](https://img.shields.io/badge/WordPress-21759B?style=for-the-badge&logo=wordpress&logoColor=white)
![Shopify](https://img.shields.io/badge/Shopify-7AB55C?style=for-the-badge&logo=shopify&logoColor=white)

## Let's work together

Fixed-scope first: a paid pilot, agreed safety scenarios, written handover, optional monthly care.

- **MCP server build** — $1,500–3,000
- **AI booking / support agent** — $2,500–4,000
- **Agent eval / release-gate sprint** — $1,000–2,500
- **Full-stack SaaS / booking platforms** — scoped per project

I label proof honestly — public repo, private demo, synthetic benchmark, or live system; you'll always know which one you're looking at.

**Best way to reach me:** [contact@prfdesigner.com](mailto:contact@prfdesigner.com) · [prfdesigner.com/portfolio](https://www.prfdesigner.com/portfolio) · [LinkedIn](https://www.linkedin.com/in/khadim-hussain-432b3383/)

Based in Rawalpindi, Pakistan · Working with clients across Europe, the Middle East and North America · Typical response time: under 24 hours
