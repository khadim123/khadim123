<div align="center">

# Khadim Hussain

### Full-Stack SaaS Engineer · Next.js · TypeScript · Laravel · Python

**I build SaaS products that go from empty repo to paying users — and keep working after launch.**

8+ years shipping production web applications for startups across Europe, the Middle East and North America.

[![Portfolio](https://img.shields.io/badge/prfdesigner.com-000000?style=for-the-badge&logo=firefox&logoColor=white)](https://prfdesigner.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/khadim-hussain-432b3383/)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:hussain31320@gmail.com)
[![WhatsApp](https://img.shields.io/badge/WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white)](https://wa.me/923136564391)

</div>

---

I take SaaS products from empty repo to paying users. Most of my work is **Next.js + TypeScript** on the front, **Node, Laravel or Python** on the back, with **PostgreSQL** underneath.

I care about the parts that decide whether a product survives contact with real users: typed boundaries end to end, auth that doesn't leak, Stripe that actually reconciles, and admin dashboards a non-technical operator can run without calling me.

## What I work on

- **SaaS & multi-tenant platforms** — auth, roles, subscription billing, admin dashboards
- **Booking & operations systems** — availability logic, scheduling, payments, real-time order flows
- **APIs, agents & integrations** — REST, webhooks, Stripe, Calendly, Zapier, LLM APIs, MCP servers
- **Data-minimising automation** — pipelines that collect only what they need, cite their sources and keep a human in the loop

## Featured open source — LeadFlow

[![CI](https://github.com/khadim123/swiss-lead-research-workflow/actions/workflows/ci.yml/badge.svg)](https://github.com/khadim123/swiss-lead-research-workflow/actions)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://github.com/khadim123/swiss-lead-research-workflow/blob/main/LICENSE)

[**swiss-lead-research-workflow**](https://github.com/khadim123/swiss-lead-research-workflow) — give it a Swiss company's public website, get back **sourced company facts, an explainable lead score and a French or English outreach draft that a person must approve**. Nothing is ever sent.

- **Four resumable steps** — collect → extract → score → draft, each result saved in PostgreSQL so a failed run resumes where it stopped.
- **Evidence or it didn't happen** — a fixed 17-fact schema where every accepted fact carries its page URL and a verbatim quote; scoring is written YAML rules, never a model's opinion.
- **Human approval gate by construction** — no SMTP, no mail API, no send route or button; approve/reject is recorded with both the original and edited text.
- **Tested and reproducible** — 236 pytest tests, a Next.js review UI, a fully offline synthetic demo, and a 30-company benchmark (deterministic stub model: 26/30 tier match, 439/439 facts verbatim-sourced; real-model and live-site evaluations are explicitly marked PENDING).

**Stack:** Python · FastAPI · PostgreSQL 17 · Next.js 16 · TypeScript · Docker · GitHub Actions

## Selected production work

Live products, built and shipped for clients:

| Product | What it does | Stack | Live |
| :--- | :--- | :--- | :--- |
| **Gym Nail Lounge** | Multi-tenant salon booking SaaS — tenant isolation, 6-step booking flow, staff scheduling | Next.js · Supabase · Tailwind · Framer Motion | [booking.gymnaillounge.com](https://booking.gymnaillounge.com/) |
| **BistroOS** | Restaurant OS — online ordering, real-time kitchen display system, payment handling | Next.js · Supabase · Stripe · Zustand | [bistro-os-weld.vercel.app](https://bistro-os-weld.vercel.app/) |
| **Actiness Méthode** | Coaching platform — diagnostic quiz, Stripe → automated onboarding via webhooks, admin analytics | Next.js · Supabase · Stripe · Hexfit API | [actinessmethode.com](https://www.actinessmethode.com/) |
| **Atlas Suisse** | Swiss financial advisory — multi-step analysis funnel, live consultation booking | Next.js · TypeScript · Framer Motion · Calendly | [atlas-suisse.ch](https://www.atlas-suisse.ch/) |

## Public repositories

| Repository | What it is | Stack |
| :--- | :--- | :--- |
| [**LeadFlow**](https://github.com/khadim123/swiss-lead-research-workflow) | Swiss lead research workflow with sourced facts, rule-based scoring and a human approval gate | Python · FastAPI · PostgreSQL · Next.js |
| [**YouTube MCP Server**](https://github.com/khadim123/youtube-mcp) | Local MCP server for YouTube Data API v3 + Analytics — videos, scheduling, thumbnails, channel analytics. Standard library only, OAuth2, 23 offline tests | Python |
| [**Redacted Activity Feed**](https://github.com/khadim123/redacted-activity-feed) | Activity-feed service that strips personal data before storage, with a tenant-scoped API and cursor pagination | TypeScript · Node.js |
| [**robotscout**](https://github.com/khadim123/robotscout) | CLI + library for `robots.txt` rule checks and sitemap discovery — built for ethical crawling | TypeScript · Node.js |
| [**proxy-scout**](https://github.com/khadim123/proxy-scout) | CLI + library for checking HTTP/HTTPS proxy health, latency and exit IP | TypeScript · Node.js |
| [**AISolutionHQ**](https://github.com/khadim123/AISolutionhq-public) | AI tool discovery platform — 1,200+ tools, real-time search, category and pricing filters, Stripe + PayPal subscriptions | Next.js · Prisma · Tailwind |
| [**Swiss LeadGen Pro**](https://github.com/khadim123/lead_generation_platform-public) | B2B lead engine for the Swiss market — multi-step qualification funnels, Prisma-backed | Next.js · TypeScript · Prisma |
| [**Actiness Méthode**](https://github.com/khadim123/Actiness_methode_public) | Coaching platform — diagnostic quiz, Stripe → automated onboarding pipeline | Next.js · Supabase · Stripe |
| [**Freelance Auto-Apply**](https://github.com/khadim123/freelance-auto-apply-public) | Chrome MV3 extension — LLM-scored job matching and tailored proposal drafting | JavaScript · Manifest V3 |

## Tech stack

**Frontend**

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-323330?style=for-the-badge&logo=javascript&logoColor=F7DF1E)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![Framer Motion](https://img.shields.io/badge/Framer_Motion-0055FF?style=for-the-badge&logo=framer&logoColor=white)
![Redux](https://img.shields.io/badge/Redux-593D88?style=for-the-badge&logo=redux&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css&logoColor=white)

**Backend**

![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white)
![Laravel](https://img.shields.io/badge/Laravel-FF2D20?style=for-the-badge&logo=laravel&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=for-the-badge&logo=prisma&logoColor=white)
![REST API](https://img.shields.io/badge/REST_APIs-005571?style=for-the-badge&logo=openapiinitiative&logoColor=white)

**Data**

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)

**Payments & integrations**

![Stripe](https://img.shields.io/badge/Stripe-635BFF?style=for-the-badge&logo=stripe&logoColor=white)
![PayPal](https://img.shields.io/badge/PayPal-003087?style=for-the-badge&logo=paypal&logoColor=white)
![Zapier](https://img.shields.io/badge/Zapier-FF4F00?style=for-the-badge&logo=zapier&logoColor=white)
![Resend](https://img.shields.io/badge/Resend-000000?style=for-the-badge&logo=resend&logoColor=white)
![Calendly](https://img.shields.io/badge/Calendly-006BFF?style=for-the-badge&logo=calendly&logoColor=white)
![LLM APIs](https://img.shields.io/badge/LLM_APIs-412991?style=for-the-badge&logoColor=white)

**Cloud & DevOps**

![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?style=for-the-badge&logo=cloudflare&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logoColor=white)

**CMS & commerce**

![WordPress](https://img.shields.io/badge/WordPress-21759B?style=for-the-badge&logo=wordpress&logoColor=white)
![Shopify](https://img.shields.io/badge/Shopify-7AB55C?style=for-the-badge&logo=shopify&logoColor=white)

**Tooling**

![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)
![Figma](https://img.shields.io/badge/Figma-F24E1E?style=for-the-badge&logo=figma&logoColor=white)
![Jest](https://img.shields.io/badge/Jest-C21325?style=for-the-badge&logo=jest&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=for-the-badge&logo=playwright&logoColor=white)
![Postman](https://img.shields.io/badge/Postman-FF6C37?style=for-the-badge&logo=postman&logoColor=white)
![ESLint](https://img.shields.io/badge/ESLint-4B3263?style=for-the-badge&logo=eslint&logoColor=white)

## GitHub activity

<div align="center">

![Activity Graph](https://github-readme-activity-graph.vercel.app/graph?username=khadim123&theme=tokyo-night&hide_border=true&area=true)

</div>

## Let's work together

I'm open to **freelance projects, long-term contracts and technical consulting** — especially SaaS builds, booking/operations platforms, and Next.js, Laravel or Python work that needs to reach production.

**Best way to reach me:** [hussain31320@gmail.com](mailto:hussain31320@gmail.com) · [prfdesigner.com](https://prfdesigner.com) · [WhatsApp](https://wa.me/923136564391)

<sub>Based in Rawalpindi, Pakistan · Working with clients across Europe, the Middle East and North America · Typical response time: under 24 hours</sub>
