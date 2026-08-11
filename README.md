# Ritik Kapoor

Engineer working in AI/ML. Everything below is personal work — products I've designed, built, and shipped on my own time.

MS in Machine Learning Engineering from Drexel University. Two IEEE ICCE publications on UAV perception and long-range drone detection.

**Most of my repositories are private.** This page is the tour.

---

## Troupd &nbsp;·&nbsp; [troupd.com](https://troupd.com)

*Team management platform for competitive performance teams — web and native iOS.*

Bhangra, Bollywood fusion, Raas/Garba, hip hop, cheer, show choir. Troupd replaces the group-chat-and-spreadsheet chaos with one tool covering the full season: practices, competitions, finances, music coordination, and paperwork. Built and shipped solo.

| Layer | Stack |
| --- | --- |
| Web | Next.js 14 (App Router) · TypeScript |
| iOS | SwiftUI (iOS 17+) · Swift 5.10 · `@Observable` · MVVM + repository pattern |
| Data | Supabase — PostgreSQL, Row-Level Security, Realtime, Storage |
| Infra | Vercel · Sentry · XcodeGen |
| Testing | Vitest · Playwright · XCUITest |

<details>
<summary><b>Architecture notes</b></summary>

<br>

**Multi-tenant isolation without recursion.** Every query is scoped to the user's active team through PostgreSQL Row-Level Security backed by `SECURITY DEFINER` helper functions (`my_team_id()`, `my_team_role()`). Active team lives in the user's profile row, so scoping persists across devices and drives all policy evaluation.

**A six-role permission matrix** — owner, captain, board, member, DJ, dholi — with granular configurable permissions on the board role. Enforced client-side for UI gating and again in RLS server-side, so the client is never the security boundary.

**One backend, two clients.** The iOS app talks to the same Supabase instance and the same RLS policies as the web app; adding the native client required zero backend changes. Repositories mirror the web's query layer one-to-one, and a pure static permissions service mirrors the web's rules exactly.

**Team-type configuration system** mapping team type to feature flags, terminology overrides, and role options — the same product surfaces different vocabulary for a Bhangra team than for a dance academy.

**Tested at three levels.** Vitest unit and integration suites, nine Playwright end-to-end specs covering the full season lifecycle, and XCUITest suites on iOS mirroring the Playwright specs.

</details>

---

## Riyan & Aartik Properties &nbsp;·&nbsp; [riyanproperties.com](https://riyanproperties.com)

*Tenant and property management platform.*

Replaces a paper-and-text-message workflow with a real system: online applications, lease assignment, recurring rent payments, maintenance requests, and document management. Live on 6 units, with 10 more properties migrating.

| Layer | Stack |
| --- | --- |
| App | Next.js 16 · React 19 · TypeScript |
| Data | Supabase — PostgreSQL, Row-Level Security, Storage |
| Services | Stripe (recurring payments) · Resend (transactional email) |

<details>
<summary><b>What's in it</b></summary>

<br>

**Two surfaces on one data model.** An admin console covering properties, tenants, leases, applications, maintenance, announcements, surveys, and a financial ledger — and a tenant portal for payments, maintenance requests, documents, and profile management.

**Application intake without accounts.** Applicants apply through a dedicated API and track status through a lookup flow, so nobody has to create a login before they're a tenant.

**Lifecycle in one place.** Apply → lease → pay → request maintenance, previously spread across paper forms, text messages, and a spreadsheet.

</details>

---

## How I build

I lean heavily on AI coding agents — Codex, Claude Code, MCP servers — and treat that as an engineering discipline rather than a shortcut. Phased implementation, robustness review at each boundary, and a test suite that has to pass before the next feature starts. The architecture, data modeling, and integration decisions are mine; the typing is increasingly not, and I think that's the right trade.

| | |
| --- | --- |
| **Languages** | Python · TypeScript · Swift · SQL |
| **ML** | PyTorch · TensorFlow · Transformers · OpenCV |
| **Product** | Next.js · React · SwiftUI · Supabase/PostgreSQL |
| **Infra** | Docker · AWS · Vercel |

---

## Elsewhere

[LinkedIn](https://linkedin.com/in/ritik-kapoor) &nbsp;·&nbsp; [troupd.com](https://troupd.com) &nbsp;·&nbsp; [riyanproperties.com](https://riyanproperties.com) &nbsp;·&nbsp; rk846@drexel.edu
