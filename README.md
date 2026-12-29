# INS: operations platform for commodity trading

A web app for trading companies to follow their contracts, shipments, customs and teams.
I designed and built it alone with React 19, TypeScript, Python (Odoo 20) and PostgreSQL.
Version 1.0 was released in December 2026, and the first company goes live in January 2027.

![A tour of INS: dashboard, shipments, one shipment, case dashboards, organization chart, Ask, Arabic and dark mode](media/tour.gif)

**[Watch the one-minute video](https://hkhodkar.github.io/ins-demo/)** · Live demo and code walk-through on request:
[LinkedIn](https://www.linkedin.com/in/hatef-khodkar) · [hkhodkar.github.io](https://hkhodkar.github.io)

> This repository shows the product: screenshots, a video and how it is built. The source code is
> private because a company is about to use it. Every name, company and number here is made up.

## Screens

| Dashboard | Shipments |
| --- | --- |
| ![Dashboard with key figures and charts](screenshots/02-dashboard-en-light.png) | ![Shipments table with status, documents and stage](screenshots/03-shipments-en-light.png) |
| Every chart also has a table with the same numbers. | One table component for every list. Filters and sorting live in the URL. |

| One shipment | Shipments as a board |
| --- | --- |
| ![A shipment's timeline from booking to the warehouse](screenshots/05-shipment-en-light.png) | ![Shipments as cards in columns by status, dark mode](screenshots/04-board-en-dark.png) |
| Its life from booking to the warehouse, with the days spent at each stage. | The same data by status, with late arrivals marked. |

| Case dashboards | Organization chart |
| --- | --- |
| ![Port and customs days with charts](screenshots/08-case-dashboards-en-light.png) | ![Organization chart with filled and vacant seats](screenshots/12-org-en-light.png) |
| Port and customs days, joined from several modules. | Works with the mouse or only the keyboard. Shows vacant seats. |

| Ask | My tasks |
| --- | --- |
| ![Ask answers a question about one contract](screenshots/11-ask-en-light.png) | ![Tasks with deadlines and points](screenshots/09-my-tasks-en-light.png) |
| Answers from the records. Every number links to its list. | Work, deadlines and approvals of one person. |

### Arabic, right to left

| Light | Dark |
| --- | --- |
| ![Dashboard in Arabic](screenshots/02-dashboard-ar-light.png) | ![Dashboard in Arabic, dark mode](screenshots/02-dashboard-ar-dark.png) |

One click turns the whole app from left-to-right to right-to-left. The layout uses CSS logical
properties (start and end, never left and right), so there is no second stylesheet. Contract
numbers and Latin names stay left-to-right inside Arabic text. A native speaker has not reviewed
the Arabic wording yet.

## How it is built

```mermaid
flowchart LR
  B["Browser<br/>React 19, TypeScript"] --> C["Caddy<br/>HTTPS, one origin"]
  C --> O["REST API<br/>Python, Odoo 20"]
  C --> S["Built<br/>React app"]
  O -.-> L["Self-hosted model<br/>optional, private"]
  O --> P[("PostgreSQL 16")]
  S ~~~ E[" "]
  style E fill:none,stroke:none
```

| Part | Tools |
| --- | --- |
| Front end | React 19, TypeScript (strict), Vite, TanStack Query, Router, Table and Virtual, Tailwind CSS 4, shadcn/ui, Recharts, React Flow, i18next, Zod |
| Back end | Python, Odoo 20 Community, own REST API, PostgreSQL 16 |
| Quality | 1,100+ front-end tests (Vitest), 2,600+ back-end tests, Playwright, axe accessibility checks, GitHub Actions |
| Delivery | Docker Compose, Caddy, scripted releases |

### Decisions I would explain in an interview

- **Lists stay fast.** The server sorts, filters and pages; the browser draws one page.
- **Pages load on demand.** Each page is its own file, loaded when it is needed and preloaded on hover.
- **Permissions live on the server.** The interface hides what you cannot do, and the server refuses it.
- **Accessibility is tested.** Keyboard use, visible focus, status in words and not only in color,
  and automatic WCAG 2.1 AA checks in both languages, light and dark.
- **AI has a small, safe job.** Ask answers with rules, not with a model. The full version can use a
  self-hosted model for questions the rules cannot read. The model only rewrites the question. It
  never sees the records and never calculates, and rules check its reply and drop it if it fails.
  It is off in this demo.

### Speed

Built app on my own machine (Apple M4, 16 GB, no network delay), empty cache, median of 5 runs,
29 December 2026. Over a real network the first visit is slower.

| Screen | First visit | Opened again in the app |
| --- | --- | --- |
| Dashboard | 0.25 s | 75 ms |
| Shipments | 0.30 s | 92 ms |
| Contracts | 0.28 s | 78 ms |
| Case dashboards | 0.56 s | 116 ms |
| My tasks | 0.17 s | 56 ms |
| Organization | 0.53 s | 71 ms |

The slowest API call on these screens took 88 ms.

## How I worked

I am the only developer. I used Claude Code with written project rules, my own skills and a
reviewed pull request for each step, 60+ merged so far. I wrote the requirements, made the product
and technical decisions, and reviewed and tested the result.

---

© 2026 Hatef Khodkar. All rights reserved. The images and video are here to view, not to reuse.
