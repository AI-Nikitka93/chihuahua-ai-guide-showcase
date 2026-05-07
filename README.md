# Chihuahua AI Guide

[English](README.md) | [Русский](README.ru.md)

Portfolio showcase for an AI-assisted Chihuahua care portal built with Codex/GPT workflows.

This repository is intentionally a presentation surface. The operational product repository, automation workflows, provider keys, production configuration, and application source code are not published here.

![Chihuahua AI Guide product preview](docs/assets/screenshots/hero-preview.png)

## What It Is

Chihuahua AI Guide is a bilingual product for Chihuahua owners. It combines calm breed-specific guidance, an AI assistant, a risk-aware Vet Guard mode, personal pet memory, and an operator-reviewed AI blog workflow.

The product is designed around one practical promise:

> Help an owner understand what is happening, choose the next safe step, and keep the important history of one real pet.

## Live Product

- Production demo: <https://chihuahua-ai-guide.vercel.app>
- AI entry: <https://chihuahua-ai-guide.vercel.app/ask-ai>
- Trust and safety: <https://chihuahua-ai-guide.vercel.app/trust>

## Why This Case Matters

Most pet-care websites are generic. Chihuahua owners often need a calmer, more specific layer that understands small-dog fragility, daily behavior, stress signals, feeding issues, and moments where waiting is unsafe.

This product turns that into a focused UX:

- **Companion** for everyday behavior, barking, routines, bonding, and small daily concerns.
- **Vet Guard** for risk-aware symptom triage that escalates red flags without pretending to diagnose.
- **Pet memory** for profiles, journal entries, reminders, medication/vaccine notes, and vet handoff summaries.
- **Bilingual UX** across Russian and English routes, content, and trust copy.
- **AI blog workflow** with draft generation, quality gates, source packs, and editorial review.
- **Operator layer** for prompts, drafts, metrics, incident templates, privacy requests, and post-launch review.

## Product Surfaces

The screenshots are intentionally compact in this showcase. The live site is the primary review surface.

| Home EN | Home RU |
| --- | --- |
| ![English home thumbnail](docs/assets/screenshots/thumb-home-en.png) | ![Russian home thumbnail](docs/assets/screenshots/thumb-home-ru.png) |

| Blog | Article |
| --- | --- |
| ![Blog index thumbnail](docs/assets/screenshots/thumb-blog-en.png) | ![Article page thumbnail](docs/assets/screenshots/thumb-post-en.png) |

## Technical Shape

The private operational implementation uses:

| Layer | Stack |
| --- | --- |
| App shell | Astro SSR, Vercel adapter |
| Interactive UI | React islands |
| Styling | Tailwind CSS 4 |
| AI runtime | Provider fallback, emergency guardrails, cache, rate limits, runtime logging |
| Personal data | Pet profile, journal, reminders, local JSON fallback, Postgres production mode |
| QA | Astro checks, production build, Playwright suites, live release-candidate smoke scripts |
| Ops | Health manifest, rollback scripts, incident templates, privacy/export workflows |

## Architecture

```mermaid
flowchart TD
  Owner["Chihuahua owner"] --> Public["Bilingual public site"]
  Public --> Guides["Guides and scenarios"]
  Public --> Assistant["AI assistant"]
  Assistant --> Companion["Companion mode"]
  Assistant --> VetGuard["Vet Guard triage"]
  Owner --> Account["Pet account"]
  Account --> Memory["Pet profile, journal, reminders, vet handoff"]
  Operator["Operator review"] --> Blog["AI blog drafts and quality gates"]
  Blog --> Public
  Safety["Medical and privacy boundaries"] --> Assistant
  Safety --> Account
```

## What I Built With AI Assistance

This project was built as a solo product engineering case using Codex/GPT as an implementation partner.

The useful part is not "AI generated a website". The useful part is that the project was pushed through product framing, UI iteration, bilingual content structure, safety boundaries, QA gates, and release-readiness checks.

The result is a portfolio case that shows:

- product thinking beyond a landing page;
- frontend polish across real screens;
- safety-sensitive AI UX;
- bilingual content and route design;
- personal account and pet-history continuity;
- operational thinking around release, rollback, privacy, and quality.

## Source Availability

This showcase repository does not include the application source code.

Reason:

- the live product contains original product structure, content, visual direction, and implementation details;
- the operational repository includes automation and deployment wiring that should stay private;
- this public surface is meant for employer review, not for cloning or reuse.

## Review Notes

For employers and reviewers:

- the live product is the best first check;
- screenshots show the current presentation direction;
- this repository summarizes the product, architecture, and engineering decisions;
- no GitHub Actions are present in this showcase repository by design;
- production secrets, operational workflows, and source code are intentionally excluded.

## License

Copyright (c) 2026 Nikita Kizevich / AI_Nikitka93.

All rights reserved. This repository is for portfolio review only. See [LICENSE](LICENSE).
