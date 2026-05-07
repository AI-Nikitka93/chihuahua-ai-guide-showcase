# Architecture Overview

This is a public architecture overview for employer review. It intentionally omits source code and operational wiring.

## Runtime Shape

```mermaid
flowchart LR
  Browser["Browser"] --> Astro["Astro SSR application"]
  Astro --> Islands["React islands"]
  Astro --> Api["API routes"]
  Api --> Ai["AI router"]
  Ai --> Providers["Provider fallback chain"]
  Api --> PetData["Pet data storage"]
  Api --> Operator["Operator endpoints"]
  Operator --> BlogDrafts["AI blog draft workflow"]
```

## Product Surfaces

| Surface | Purpose |
| --- | --- |
| Home | Explain value and route users into Companion, Vet Guard, account, and guides |
| Guides | Breed-specific scenarios and educational material |
| Ask AI | Everyday owner questions and structured AI responses |
| Vet Guard | Risk-aware symptom triage with escalation language |
| Account | Pet profile, journal, reminders, and continuity |
| Blog | Fresh editorial layer with AI-assisted drafts and quality review |
| Operator | Internal quality, prompt, metrics, privacy, and incident workflows |

## Safety Model

- Emergency wording is explicit.
- AI is not presented as a veterinarian.
- Vet Guard escalates red flags instead of reassuring too quickly.
- Privacy and data deletion/export flows are part of the product scope.
- Operator review exists for content and AI-blog quality.

## Showcase Boundary

No GitHub Actions, deployment scripts, source code, provider keys, or production env files are included in this showcase repository.
