# Fleetis

**English** | [Português](README(PT-BR).md)

> Multi-tenant SaaS for freight & fleet management, built for Brazilian trucking companies.

![Laravel](https://img.shields.io/badge/Laravel-11-FF2D20?logo=laravel&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?logo=postgresql&logoColor=white)
![Vue 3](https://img.shields.io/badge/Vue-3-4FC08D?logo=vuedotjs&logoColor=white)
![Inertia](https://img.shields.io/badge/Inertia.js-9553E9?logo=inertia&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)

A trucking company usually runs on three disconnected spreadsheets and the owner's memory: freights in one file, finance in another, the fleet in someone's head. **Fleetis pulls all of it into one system** — fleet, commercial operations and finance, with proper access control per role.

> **This is a showcase repository.** The product is actively in development and the source is private, so this repo documents the architecture and engineering decisions behind it rather than the code itself. There's an open live demo below — the fastest way to understand it is to log in and click around.

---

## 🔗 Live demo

**[demo.fleetis.com.br](https://demo.fleetis.com.br)** &nbsp;<!-- TODO: trocar pela URL real da demo -->

Three seeded accounts, **one per role** — log in with each one to watch the permissions change in real time. This is the RBAC working, not a mockup:

| Role | Email | Password | What they can do |
|------|-------|----------|------------------|
| **Admin** | `admin@demo.com` | `password` | Everything |
| **Operator** | `operador@demo.com` | `password` | Fleet, drivers, clients and freights |
| **Financial** | `financeiro@demo.com` | `password` | Finance, reports and dashboard |

*Demo data resets periodically, so feel free to create, edit and break things.*

---

## 📸 Screenshots

<!-- TODO: substituir pelos prints reais. Sugestão: dashboard, lista de fretes, contas a receber, e a mesma tela vista por dois cargos diferentes (prova visual do RBAC). -->

| Dashboard | Freight management |
|-----------|--------------------|
| ![Dashboard](docs/screenshots/dashboard.png) | ![Freights](docs/screenshots/freights.png) |

| Accounts receivable | Vehicle profit report |
|---------------------|-----------------------|
| ![Receivables](docs/screenshots/receivables.png) | ![Report](docs/screenshots/report.png) |

---

## What it does

**🚚 Operations** — Fleet and driver registry, clients with freight pricing tables (flat rate or per km), and full freight management with a status workflow that runs from quote to delivery.

**💰 Finance** — Accounts receivable and payable (including recurring ones), payment settlement, expenses, fuel, maintenance and driver payroll. Receivables are created automatically as a freight advances through its lifecycle.

**📊 Management** — Financial dashboard with revenue, expenses and fuel by period; cost-and-profit report per vehicle; and role-based access so each person only sees and does what their job requires.

---

## Technical highlights

The parts I'm most proud of, and the reason this exists as a showcase:

- **Real multi-tenancy with defense in depth.** Isolating each company's data isn't just `where company_id = ?`. On top of the application scoping, I added **Row-Level Security in PostgreSQL** as a second layer — if the application code ever slips, the database itself refuses to return another tenant's rows.

- **RBAC enforced at the policy layer, not the UI.** Authorization checks two things together: the *permission* (`$user->can('clients.view')`) **and** *tenant ownership* (`belongsToTenant()`). Per-role permission sets (Admin / Operator / Financial) are defined and synced by a dedicated seeding action, so roles are configuration, not scattered `if` statements.

- **The freight lifecycle is an explicit state machine.** `ToStart → InRoute → AwaitingPayment → Finished`, with side effects (like creating the receivable) bound to transitions rather than fired ad-hoc from controllers. The states drive what the rest of the system is allowed to do with a freight.

- **I audited my own app and hardened what I found.** Rate limiting on authentication, input sanitization where untrusted data reached the database, closing cross-tenant object access (IDOR), and security headers at the Nginx layer.

- **Containerized, deployed for real.** Separate Docker stacks for production, demo and tests; Nginx as reverse proxy with Certbot-managed TLS. Running this in prod taught me more than any tutorial — green tests don't guarantee a working production, and a real bug gets fixed by finding the root cause, not by patching the symptom.

---

## Stack

**Backend:** Laravel 11 · PHP · PostgreSQL (with Row-Level Security)
**Frontend:** Vue 3 · Inertia.js
**Infra:** Docker · Nginx · Certbot/Let's Encrypt

---

## Why the source is private

Fleetis is a product I'm actively building, aimed at a real market I have direct access to through the freight sector. Keeping the source private is a product decision, not a portfolio one — this repository is here to document the engineering behind it. I'm happy to walk through the actual codebase in an interview.

---

## About

Built and maintained by **Arthur** — full-stack developer with a logistics background (route tracking and fiscal documents like CT-e / MDF-e), moving from junior toward mid-level. Fleetis is where I get to own the whole thing end to end: domain modeling, multi-tenant architecture, security and deploy.

- GitHub: [@ksrzinn](https://github.com/ksrzinn)
- LinkedIn: <!-- TODO: seu link -->

Feedback is genuinely welcome — open an issue or reach out.
