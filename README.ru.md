# Chihuahua AI Guide

[English](README.md) | [Русский](README.ru.md)

Portfolio showcase для AI-assisted портала о чихуахуа, собранного с Codex/GPT workflows.

Этот репозиторий специально сделан как витрина для работодателя. Рабочий product repo, automation workflows, provider keys, production config и исходный код приложения здесь не публикуются.

![Chihuahua AI Guide product preview](docs/assets/screenshots/hero-preview.png)

## Что Это

Chihuahua AI Guide — bilingual продукт для владельцев чихуахуа. Он соединяет породоспецифичные материалы, AI-помощника, Vet Guard режим, личную память питомца и AI-blog workflow с редакторским контролем.

Главное обещание продукта:

> Помочь владельцу понять ситуацию, выбрать безопасный следующий шаг и не потерять важную историю конкретного питомца.

## Live Product

- Production demo: <https://chihuahua-ai-guide.vercel.app>
- AI entry: <https://chihuahua-ai-guide.vercel.app/ask-ai>
- Trust and safety: <https://chihuahua-ai-guide.vercel.app/trust>

## Почему Это Сильный Portfolio Case

Большинство pet-care сайтов слишком общие. Владельцу чихуахуа часто нужен спокойный и более точный слой: маленькая собака, хрупкость, стресс-сигналы, кормление, поведение, бытовые сценарии и моменты, когда ждать опасно.

Продукт закрывает это через:

- **Companion** для повседневного поведения, лая, рутины, привязанности и бытовых вопросов.
- **Vet Guard** для risk-aware сортировки симптомов без обещания диагноза.
- **Pet memory** для профиля питомца, дневника, напоминаний, лекарств, прививок и vet handoff summary.
- **RU/EN UX** для маршрутов, контента и trust copy.
- **AI blog workflow** с draft generation, quality gates, source packs и editorial review.
- **Operator layer** для промптов, черновиков, метрик, incident templates, privacy requests и post-launch review.

## Product Surfaces

Скриншоты в showcase намеренно компактные. Главная точка review — live site.

| Home EN | Home RU |
| --- | --- |
| ![English home thumbnail](docs/assets/screenshots/thumb-home-en.png) | ![Russian home thumbnail](docs/assets/screenshots/thumb-home-ru.png) |

| Blog | Article |
| --- | --- |
| ![Blog index thumbnail](docs/assets/screenshots/thumb-blog-en.png) | ![Article page thumbnail](docs/assets/screenshots/thumb-post-en.png) |

## Техническая Форма

Private operational implementation использует:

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

## Что Здесь Важно Для Работодателя

Это не просто "сайт, сгенерированный AI". Сильная часть проекта в том, что он прошёл через product framing, UI iteration, bilingual content structure, safety boundaries, QA gates и release-readiness checks.

Этот case показывает:

- продуктовую мысль, а не только красивый экран;
- frontend polish на реальных screens;
- safety-sensitive AI UX;
- bilingual content и route design;
- личный кабинет и continuity истории питомца;
- operational thinking вокруг release, rollback, privacy и quality.

## Почему Тут Нет Исходного Кода

Этот showcase repo не содержит application source code.

Причина:

- live product содержит оригинальную product structure, content, visual direction и implementation details;
- рабочий repo содержит automation/deployment wiring, который должен оставаться приватным;
- public surface нужен для employer review, а не для клонирования или reuse.

## Review Notes

Для работодателей и ревьюеров:

- live product — лучший первый proof;
- screenshots показывают текущий presentation direction;
- repo объясняет продукт, архитектуру и engineering decisions;
- GitHub Actions здесь нет специально;
- production secrets, operational workflows и source code намеренно исключены.

## License

Copyright (c) 2026 Nikita Kizevich / AI_Nikitka93.

All rights reserved. Этот репозиторий только для portfolio review. См. [LICENSE](LICENSE).
