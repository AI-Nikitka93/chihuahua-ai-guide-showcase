# Chihuahua AI Guide

[English](README.md) | [Русский](README.ru.md)

Portfolio showcase for an AI-assisted Chihuahua care portal built with Codex/GPT workflows.

This repository is intentionally a presentation surface. The operational product repository, automation workflows, provider keys, production configuration, and application source code are not published here.

![Chihuahua AI Guide product preview](docs/assets/screenshots/hero-current-2026-05-07.png)

## Demo Video

[![English demo video contact sheet](docs/videos/chihuahua-ai-guide-demo-en-final-v1-contact-sheet.png)](https://ai-nikitka93.github.io/chihuahua-ai-guide-showcase/watch-en.html)

Click the preview to open the English video player. The video is an owner-facing walkthrough of the live product, free starter tools, personal pet context, AI guidance boundaries, trust copy, and account flow.

Watch: [GitHub Pages player](https://ai-nikitka93.github.io/chihuahua-ai-guide-showcase/watch-en.html) · [MP4 file](docs/videos/chihuahua-ai-guide-demo-en-final-v1.mp4) · [WebM](docs/videos/chihuahua-ai-guide-demo-en-final-v1.webm) · [captions](docs/videos/chihuahua-ai-guide-demo-en-final-v1-captions.srt) · [script](docs/videos/chihuahua-ai-guide-demo-en-final-v1-script.md)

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
| ![English home card](docs/assets/screenshots/card-home-en-current.png) | ![Russian home card](docs/assets/screenshots/card-home-ru-current.png) |

| Blog | Ask AI |
| --- | --- |
| ![Blog index card](docs/assets/screenshots/card-blog-en-current.png) | ![Ask AI card](docs/assets/screenshots/card-ask-ai-ru-current.png) |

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

The product is built as a hybrid system: public content and scenarios, AI assistant routes, a personal pet-memory layer, and operator review for quality, privacy, and post-launch learning.

Read the compact technical map in [docs/ARCHITECTURE_OVERVIEW.md](docs/ARCHITECTURE_OVERVIEW.md).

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
