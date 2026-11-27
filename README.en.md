<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="screenshots/ryko-mark-white.svg">
    <img src="screenshots/ryko-mark.svg" alt="RYKO" width="56">
  </picture>
</p>

<h1 align="center">RYKO</h1>

<p align="center">
  SaaS platform for gym front desks: check-in, members, memberships, payments, classes and a members' app.<br>
  <a href="https://rykoapp.pages.dev"><strong>rykoapp.pages.dev</strong></a> · <a href="README.md">Leer en español</a>
</p>

---

> RYKO's source code lives in a private repository. This repo showcases the project: what it does, how it looks and how it is built.
> **In an interview I'm happy to walk through the code live**: the architecture, offline sync, licensing or the test suite.

## What it is

RYKO is a complete product that I designed, built and run end to end. It is multi-tenant and sold as a subscription. Each gym turns on only the features it uses, with no custom code per customer.

The UI is in Spanish because RYKO is built for gyms in Mexico.

| App | For | Runs on | What it does |
|---|---|---|---|
| **RYKO Recepción** (front desk) | Receptionists | Windows (Electron) | QR check-in, members, memberships, payments, cash register, counter shop and kiosk mode. **Works offline** and syncs when the connection returns |
| **RYKO Admin** | Gym owners and managers | Desktop and browser | Today's dashboard, members at risk of leaving, catalog, classes, workout routines, reports, cash closings, staff and brand customization |
| **Members' app** | Gym members | PWA on any phone | QR credential, membership and payments, class booking, routines and progress, branded for each gym |
| **RYKO Control** | RYKO operations | Private web app (VPN) | Gyms, plans, per-device licenses, releases and server health |

## Screenshots

All screenshots use **Fénix Gym**, the demo gym with six months of fictional data that the platform generates itself.

**RYKO Recepción (front desk)**: who is in the gym right now, search by name, phone or QR, and sync and license status always visible.

![RYKO Recepción](screenshots/recepcion.png)

**Member profile at the front desk**: check in, renew, book a class and show the credential.

![Member profile](screenshots/recepcion-socio.png)

**RYKO Admin**: the dashboard shows only what matters today: revenue, check-ins, memberships about to expire and members at risk of leaving.

![RYKO Admin](screenshots/admin-inicio.png)

<table>
  <tr>
    <td width="50%"><img src="screenshots/admin-reportes.png" alt="Reports"><br><sub><b>Reports</b>: revenue, attendance, member lifetime value and Excel export.</sub></td>
    <td width="50%"><img src="screenshots/admin-clases.png" alt="Classes"><br><sub><b>Classes</b>: weekly schedule by room, trainers and capacity.</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="screenshots/admin-oscuro.png" alt="Dark theme"><br><sub><b>Dark theme</b> across every app, from day one.</sub></td>
    <td width="50%" align="center"><img src="screenshots/app-socio.png" alt="Members' app" width="240"><br><sub><b>Members' app</b> (PWA): days left, credential, payments and classes.</sub></td>
  </tr>
</table>

## Architecture

```mermaid
flowchart TB
  subgraph Clients["Frontend · a single React + TypeScript codebase"]
    direction LR
    REC["RYKO Recepción<br/>Electron · Windows<br/>IndexedDB offline"]
    ADM["RYKO Admin<br/>Electron / browser"]
    MEM["Members' app<br/>PWA · Web Push"]
    CTL["RYKO Control<br/>private web app"]
  end

  PAGES["rykoapp.pages.dev<br/>Cloudflare Pages<br/>signed endpoint.json (Ed25519)"]

  subgraph Infra["Infrastructure · self-hosted server with Docker Compose"]
    direction TB
    TUN["Cloudflare Tunnel<br/>no open ports"]
    CADDY["Caddy<br/>HTTPS and routing"]
    subgraph Backend["Backend · FastAPI (Python)"]
      direction LR
      API["api/v1<br/>routes"] --> SVC["services<br/>business rules and permissions"] --> REPO["repositories<br/>tenant-scoped data access"]
    end
    WORKER["worker<br/>emails and daily jobs"]
    PG[("PostgreSQL 16")]
    OPS["Encrypted backups (restic)<br/>Uptime Kuma · Tailscale"]
  end

  REC & ADM & MEM -- "1 · where is the API?" --> PAGES
  REC & ADM & MEM -- "2 · HTTPS /api/v1" --> TUN
  CTL -. VPN .-> CADDY
  TUN --> CADDY --> API
  REPO --> PG
  WORKER --> PG
  PG -.-> OPS
```

**Backend.** FastAPI, async SQLAlchemy 2, Pydantic 2 and Alembic on PostgreSQL 16, with strict layers: routes only parse the request and call one service, services hold the business logic and permissions, and only repositories touch the database. Every business query is scoped by tenant (`tenant_id` comes from the token, never from the request body), and tests check that gyms can't see each other's data.

**Frontend.** React 19, TypeScript, Vite and Tailwind 4 on top of Radix UI and Motion. One codebase builds four app profiles (front desk, admin, members and control). API types are generated from the backend's OpenAPI schema, so the contracts have a single source of truth. All styling comes from design tokens, and each gym customizes its brand, color, font and theme without touching code.

**Infrastructure.** Everything runs on a self-hosted server with Docker Compose, at zero infrastructure cost. Cloudflare Tunnel exposes the API without opening ports, Caddy handles HTTPS and routing, and Tailscale protects server administration. The apps find the API through an **Ed25519-signed** `endpoint.json`, so the server address can change without reinstalling any app. Releases are deployed by a GitHub Actions runner on the server itself.

## Technical decisions I like to talk about

- **Offline-first with sync.** The front desk stores data in IndexedDB (Dexie) and records check-ins and payments without internet. When the connection returns it syncs using `change_seq` and `row_version`, with client-generated IDs and business rules for conflicts.
- **Per-device licensing.** Each register is activated with a code. The server stores only a hash of the token and issues a signed license that allows offline operation. If a gym stops paying, its devices are suspended from RYKO Control.
- **Per-gym features.** Classes, shop, capacity limits, kiosk, turnstile, family plans and more are switched on or off per gym, and subscription plans set the limits.
- **Auto-updates without code signing.** Windows installers are built in Docker (electron-builder), and auto-updates support required versions that upload pending data before updating.
- **A demo the platform generates itself.** A visitor gets their own Fénix Gym with months of history (members, payments, visits, classes and routines) and opens each app in one click.

## Stack

| Layer | Technologies |
|---|---|
| Backend | Python, FastAPI, SQLAlchemy 2 (async), Pydantic 2, Alembic, PostgreSQL 16 |
| Frontend | React 19, TypeScript, Vite, Tailwind CSS 4, Radix UI, Motion, Dexie (IndexedDB) |
| Desktop and mobile | Electron + electron-builder, PWA with Service Worker and Web Push |
| Infrastructure | Docker Compose, Caddy, Cloudflare Tunnel and Pages, Tailscale, restic, Uptime Kuma |
| Quality | pytest, Ruff, Vitest, Playwright (e2e), GitHub Actions with a self-hosted runner |

## By the numbers

- 4 apps on a single frontend codebase and a single backend
- ~245 REST endpoints across 45 API modules
- 350+ backend tests and 26 Playwright end-to-end suites that walk through the front desk, admin and members' app the way a gym would
- 40 database migrations and 85+ reviewed pull requests since October 2026

---

<p align="center">Want to see the code? I'm happy to walk you through it on a call.</p>
