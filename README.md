# Ritik Kapoor

Engineer working in AI/ML. Everything below is personal work — products I've designed, built, and shipped on my own time.

MS in Machine Learning Engineering from Drexel University. Two IEEE ICCE publications on UAV perception and long-range drone detection.

**Most of my repositories are private.** This page is the tour.

---

## Troupd — [troupd.com](https://troupd.com)

Team management platform for competitive performance teams — Bhangra, Bollywood fusion, Raas/Garba, hip hop, cheer, show choir. It replaces the group-chat-and-spreadsheet chaos with one tool covering the full season: practices, competitions, finances, music coordination, and paperwork.

Built and shipped solo. Live with real teams.

**Web** · Next.js 14 (App Router) · TypeScript · Supabase (PostgreSQL, RLS, Realtime, Storage) · Vercel · Sentry
**iOS** · SwiftUI (iOS 17+) · Swift 5.10 · `@Observable` · MVVM + repository pattern · XcodeGen

The parts I'd point at in a code review:

- **Multi-tenant isolation without recursion.** Every query is scoped to the user's active team through PostgreSQL Row-Level Security backed by `SECURITY DEFINER` helper functions (`my_team_id()`, `my_team_role()`). Active team lives in the user's profile row, so scoping persists across devices and drives all policy evaluation.
- **A six-role permission matrix** (owner, captain, board, member, DJ, dholi) with granular configurable permissions on the board role — enforced client-side for UI gating and again in RLS server-side, so the client is never the security boundary.
- **One backend, two clients.** The iOS app talks to the same Supabase instance and the same RLS policies as the web app. Adding the native client required zero backend changes. Repositories mirror the web's query layer one-to-one, and a pure static permissions service mirrors the web's rules exactly.
- **Team-type configuration system** mapping team type to feature flags, terminology overrides, and role options — the same product surfaces different vocabulary for a Bhangra team versus a dance academy.
- **Tested at three levels.** Vitest unit and integration suites, nine Playwright end-to-end specs covering the full season lifecycle, and XCUITest suites on iOS mirroring the Playwright specs.

---

## Riyan & Aartik Properties — [riyanproperties.com](https://riyanproperties.com)

A property management platform replacing a paper-and-text-message workflow with a real system: online applications, lease assignment, recurring rent payments, maintenance requests, and document management. Live on 6 units with 10 more properties migrating.

**Stack** · Next.js 16 · React 19 · Supabase · Stripe · Resend

Two surfaces on one data model — an admin console for properties, tenants, leases, applications, maintenance, announcements, and a financial ledger; and a tenant portal for payments, maintenance requests, documents, and profile management. Application intake runs through a dedicated API with a lookup flow so applicants can track status without an account.

---

## How I build

I lean heavily on AI coding agents — Codex, Claude Code, MCP servers — and treat that as an engineering discipline rather than a shortcut. Phased implementation, robustness review at each boundary, and a test suite that has to pass before the next feature starts. The architecture, data modeling, and integration decisions are mine; the typing is increasingly not, and I think that's the right trade.

**Tools** · Python · TypeScript · Swift · PyTorch · TensorFlow · Supabase/PostgreSQL · Next.js · SwiftUI · Docker · AWS

---

## Elsewhere

[LinkedIn](https://linkedin.com/in/ritik-kapoor) · [troupd.com](https://troupd.com) · [riyanproperties.com](https://riyanproperties.com) · rk846@drexel.edu
