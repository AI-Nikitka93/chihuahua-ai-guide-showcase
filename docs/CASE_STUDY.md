# Case Study

## Problem

Chihuahua owners face a specific information problem: generic dog advice often misses the size, fragility, stress patterns, feeding sensitivity, and escalation risks of very small dogs.

The product goal was to create a calm, breed-specific assistant that helps with everyday interpretation while staying honest about medical boundaries.

## Product Decision

The product is shaped as a hybrid:

- public discovery layer for scenarios, guides, trust, and blog content;
- AI assistant layer for direct questions;
- Vet Guard layer for risk-aware symptom triage;
- private account layer for pet memory and continuity;
- operator layer for quality control, prompts, drafts, metrics, and safety review.

## AI-Assisted Build Process

Codex/GPT was used as an implementation and review partner across:

- product framing;
- UI iteration;
- bilingual copy structure;
- architecture review;
- QA script expansion;
- launch readiness;
- GitHub packaging.

The implementation was still treated as engineering work: claims needed proof, UI changes needed screenshots/checks, and safety-sensitive behavior needed explicit boundaries.

## What Makes It More Than A Landing Page

- Live production deployment.
- Multi-surface product: guides, AI chat, Vet Guard, account, blog, operator dashboards.
- Bilingual RU/EN routing and content.
- Personal pet memory and vet handoff logic.
- Provider fallback and degraded AI behavior.
- Release, rollback, privacy, and incident-operation documents.

## Boundaries

The product does not diagnose pets. It helps users understand context, recognize risk, and escalate when waiting may be unsafe.

The public showcase does not publish source code, workflows, production configuration, secrets, or operational automation.
