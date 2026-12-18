<div align="center">

# Kampusly

### *“Your Campus. Your Classes. Your Time.”*

A modern, web-based **Class Schedule Management & Notification System** built for higher-education academic departments — featuring automated multi-dimension conflict detection, role-scoped portals, an admin record archive system, targeted class announcements, and in-app notifications.

<p>
  <a href="https://github.com/JeriStack/Kampusly/actions/workflows/frontend-ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/JeriStack/Kampusly/frontend-ci.yml?branch=develop&label=Frontend%20CI&style=flat-square&logo=vue.js" alt="Frontend CI" /></a>
  <a href="https://github.com/JeriStack/Kampusly/actions/workflows/backend-ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/JeriStack/Kampusly/backend-ci.yml?branch=develop&label=Backend%20CI&style=flat-square&logo=php" alt="Backend CI" /></a>
  <a href="https://github.com/JeriStack/Kampusly/actions/workflows/repo-hygiene.yml"><img src="https://img.shields.io/github/actions/workflow/status/JeriStack/Kampusly/repo-hygiene.yml?branch=develop&label=Repo%20Hygiene&style=flat-square&logo=docker" alt="Repo Hygiene CI" /></a>
  <a href="./LICENSE"><img src="https://img.shields.io/badge/License-MIT-2563EB?style=flat-square" alt="MIT License" /></a>
</p>

<p>
  <img src="https://img.shields.io/badge/Vue-3.5-4FC08D?style=flat-square&logo=vue.js&logoColor=white" alt="Vue 3.5" />
  <img src="https://img.shields.io/badge/TypeScript-5.7-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript 5.7" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-3.4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind CSS" />
  <img src="https://img.shields.io/badge/PHP-8.2%2B_(Native)-777BB4?style=flat-square&logo=php&logoColor=white" alt="Native PHP" />
  <img src="https://img.shields.io/badge/MySQL-8.4-4479A1?style=flat-square&logo=mysql&logoColor=white" alt="MySQL 8.4" />
  <img src="https://img.shields.io/badge/OpenAPI-3.1-6BA539?style=flat-square&logo=openapiinitiative&logoColor=white" alt="OpenAPI 3.1" />
  <img src="https://img.shields.io/badge/Docker-Compose-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker Compose" />
</p>

<p>
  <a href="#core-roles--capabilities">Roles</a> &bull;
  <a href="#key-highlights">Highlights</a> &bull;
  <a href="#technology-stack--architecture">Stack</a> &bull;
  <a href="#quick-start">Quick Start</a> &bull;
  <a href="#documentation">Docs</a> &bull;
  <a href="#community--governance">Governance</a>
</p>

</div>

---

## Overview

<div align="justify">

**Kampusly** replaces fragmented spreadsheets and scattered messaging channels with a centralized, role-based academic scheduling platform. Engineered as a containerized **Modular Monolith** (Vue 3 + Native PHP REST API + MySQL 8.4), it enforces server-side schedule conflict prevention, strict three-role access control (`admin`, `instructor`, `student`), non-destructive record archiving, rich-text section announcements, term-gated schedule change requests, and per-user in-app notifications.

</div>

---

## Key Highlights

- **Deterministic Conflict Prevention:** Half-open interval overlap detection (`max(S1, S2) < min(E1, E2)`) prevents room, instructor, and section double-booking while permitting back-to-back sessions.
- **Admin Archive Record System:** Safely archive, search, restore (with conflict & dependency validation), or permanently delete unreferenced Users, Subjects, Rooms, Sections, and Schedules.
- **Modern Adaptive UI:** Collapsible Admin sidebar with persistent minimize state, dual Light/Dark themes, collapsible Faculty/Student profile bars, and keyboard-accessible notification and session popovers.
- **Hardened Security Baseline:** HTTP-only session cookies (`SameSite=Lax`), global CSRF verification (`X-CSRF-Token`), login rate limiting (`5 attempts / 60s`), server-side RBAC middleware, parameterized PDO queries, and `audit_logs`.
- **Live OpenAPI 3.1 Contract:** Interactive Swagger UI (`/api/v1/docs`) and raw OpenAPI spec (`/api/v1/openapi.yaml`) served directly through Nginx and PHP-FPM.

---

## Core Roles & Capabilities

<table>
  <thead>
    <tr>
      <th align="center">Role</th>
      <th align="center">Capabilities</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center"><strong>Administrator</strong></td>
      <td align="justify"><div align="justify">Manages user accounts (with one-time generated passwords and resets), students, instructors, subjects, rooms, sections, and academic terms via a collapsible sidebar portal; builds and publishes conflict-free schedules; reviews student schedule-change requests; archives, restores, or permanently deletes unreferenced records.</div></td>
    </tr>
    <tr>
      <td align="center"><strong>Instructor</strong></td>
      <td align="justify"><div align="justify">Views assigned teaching schedules with day and section filters; publishes, edits, archives, and restores formatted section-and-subject announcements (7-day archive retention) that automatically notify enrolled students.</div></td>
    </tr>
    <tr>
      <td align="center"><strong>Student</strong></td>
      <td align="justify"><div align="justify">Views published enrolled section timetables grouped by weekday; reads and personally archives class announcements; receives real-time in-app notifications with independent read/unread tracking; submits and tracks schedule-change requests within active term windows.</div></td>
    </tr>
  </tbody>
</table>

---

## Technology Stack & Architecture

<table>
  <thead>
    <tr>
      <th align="center">Layer</th>
      <th align="center">Technology</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center"><strong>Frontend</strong></td>
      <td align="justify"><div align="justify">Vue 3.5 (Composition API), Vue Router 4.5, TypeScript 5.7, Vite 6, Tailwind CSS 3.4, custom accessible component library with Light/Dark themes</div></td>
    </tr>
    <tr>
      <td align="center"><strong>Backend</strong></td>
      <td align="justify"><div align="justify">Native PHP 8.2+ / 8.4-FPM REST API (zero external framework), Composer PSR-4 (<code>Kampusly\</code>), PDO MySQL with prepared statements, OpenAPI 3.1 contract</div></td>
    </tr>
    <tr>
      <td align="center"><strong>Database</strong></td>
      <td align="justify"><div align="justify">MySQL 8.4 (<code>InnoDB</code>, <code>utf8mb4_unicode_ci</code>), 16 application tables + <code>schema_migrations</code> (10 versioned forward &amp; rollback SQL migrations)</div></td>
    </tr>
    <tr>
      <td align="center"><strong>Infrastructure</strong></td>
      <td align="justify"><div align="justify">Docker &amp; Docker Compose, Nginx <code>1.27-alpine</code>, PHP-FPM, phpMyAdmin <code>5.2</code>, Mailpit <code>v1.21</code>, GitHub Actions CI</div></td>
    </tr>
  </tbody>
</table>

<div align="justify">

**Architecture:** Modular Monolith organized into DDD-inspired bounded contexts (`IdentityAccess`, `Academic`, `Scheduling`, `Announcements`, `ClassNotices`, `Notifications`, and `Shared`).

</div>

<details>
<summary><strong>View High-Level System Architecture</strong></summary>

```mermaid
flowchart LR
    Browser["Browser Client"] --> SPA["Vue 3 + TypeScript SPA (:5173)"]
    SPA -- "JSON + Cookie + X-CSRF-Token" --> Nginx["Nginx 1.27 Gateway (:8080)"]
    Nginx -- "FastCGI :9000" --> PHP["Native PHP Modular Monolith (/api/v1)"]
    PHP -- "PDO Prepared Statements" --> MySQL["MySQL 8.4 (:3306)"]
    PHP -. "Optional SMTP :1025" .-> Mailpit["Mailpit (:8025)"]
```

</details>

---

## Quick Start

### Prerequisites
- **Git** `2.40+`
- **Docker Engine** `24+` & **Docker Compose** `v2` *(recommended)*
- **Node.js** `20.19+` or `22+` & **PHP** `8.2+` + **Composer** `2.x` *(optional, for host CLI runs)*

### 1. Clone & Configure Environment
```bash
git clone https://github.com/JeriStack/Kampusly.git
cd Kampusly

cp .env.example .env
cp backend/.env.example backend/.env
cp frontend/.env.example frontend/.env
```

### 2. Start Services & Apply Migrations
```bash
# Build images and start the stack (all host ports bind strictly to 127.0.0.1)
docker compose up -d --build

# Verify container health
docker compose ps

# Apply all database migrations
docker compose exec php composer migrate
```

### Local Service URLs

| Service | URL / Address | Purpose |
| :---: | :---: | :---: |
| **Frontend (Vite)** | `http://localhost:5173` | Vue 3 SPA (proxies `/api/*` to Nginx) |
| **API Gateway (Nginx)** | `http://localhost:8080/api/v1` | REST API entry point |
| **Swagger / OpenAPI** | `http://localhost:8080/api/v1/docs` | Interactive API docs (`openapi.yaml` at `/api/v1/openapi.yaml`) |
| **Health Probes** | `http://localhost:8080/api/v1/health/live` | Liveness & readiness (`/health/ready`) endpoints |
| **MySQL 8.4** | `127.0.0.1:3306` | `kampusly` relational database |
| **phpMyAdmin** | `http://localhost:8081` | Local database admin UI |
| **Mailpit** | `http://localhost:8025` | Local SMTP capture UI (SMTP `127.0.0.1:1025`) |

> For host-only workflows, migration rollbacks, and troubleshooting, see [`docs/runbooks/local-setup.md`](./docs/runbooks/local-setup.md) and [`docs/database/migrations-and-seeding.md`](./docs/database/migrations-and-seeding.md).

---

## Project Structure & Quality Checks

<details>
<summary><strong>Repository Layout</strong></summary>

```text
Kampusly/
├── frontend/                  # Vue 3 + TypeScript + Vite SPA
├── backend/                   # Native PHP REST API (PSR-4: Kampusly\ -> src/)
│   ├── bin/                   # CLI scripts (migrate, seed, health-check, cs-check, static-check, test-runner)
│   ├── config/                # App, database, logging, mail, security config
│   ├── database/              # Versioned SQL migrations, rollbacks, seeders, factories
│   ├── public/                # Nginx document root (index.php)
│   ├── routes/                # /api/v1 route definitions
│   ├── src/                   # Bounded contexts (IdentityAccess, Academic, Scheduling, ...)
│   └── tests/                 # Unit and Feature test suites
├── infrastructure/            # Dockerfiles (php, frontend), MySQL init, Nginx config
├── docs/                      # Categorized project documentation & capstone docs (see docs/README.md)
├── .github/                   # CI workflows & PR template
└── docker-compose.yml         # Local development stack
```

</details>

<details>
<summary><strong>Verification &amp; Quality Commands</strong></summary>

```bash
# Frontend (lint, format, type-check, 13 unit tests, production build)
npm --prefix frontend run lint
npm --prefix frontend run format:check
npm --prefix frontend run type-check
npm --prefix frontend run test
npm --prefix frontend run build

# Backend (syntax lint, PSR-12 style, static analysis, 92 automated tests)
composer --working-dir=backend validate --strict
docker compose exec -T php composer check
```

</details>

---

## Documentation

<div align="justify">

All project specifications, architecture diagrams, database designs, API contracts, and operational runbooks are indexed in [`docs/README.md`](./docs/README.md):

</div>

| Category | Location | Highlights |
| :---: | :---: | :--- |
| **System Documentation** | [`docs/system-documentation.md`](./docs/system-documentation.md) | Complete consolidated capstone specification (+ `.docx` build) |
| **Requirements** | [`docs/requirements/`](./docs/requirements) | Functional, non-functional, acceptance criteria & traceability |
| **Architecture & UML** | [`docs/architecture/`](./docs/architecture) | Modular monolith design, deployment & UML diagrams |
| **Design System** | [`docs/design/`](./docs/design) | Color tokens, typography, and UI/UX specifications |
| **Database** | [`docs/database/`](./docs/database) | Finalized ER specification, data dictionary & migration policy |
| **OpenAPI 3.1 Contract** | [`docs/api/openapi.yaml`](./docs/api/openapi.yaml) | Live REST API schema powering `/api/v1/docs` |
| **Setup Runbook** | [`docs/runbooks/local-setup.md`](./docs/runbooks/local-setup.md) | Local Docker & host CLI setup and troubleshooting |

---

## Community & Governance

| Resource | File | Description |
| :---: | :---: | :--- |
| **Contributing** | [`CONTRIBUTING.md`](./CONTRIBUTING.md) | `develop`-based branching strategy, Conventional Commits & PR checks |
| **Code of Conduct** | [`CODE_OF_CONDUCT.md`](./CODE_OF_CONDUCT.md) | Community standards and enforcement guidelines |
| **Security Policy** | [`SECURITY.md`](./SECURITY.md) | Private vulnerability reporting & contributor security baseline |
| **License** | [`LICENSE`](./LICENSE) | Released under the **MIT License** |

### Maintainers
- **Lead Maintainer:** Jeril Mark Estinsu ([jerilpalin@gmail.com](mailto:jerilpalin@gmail.com))
- **Core Maintainer:** Kevin Quijano
