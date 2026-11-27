<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="screenshots/ryko-mark-white.svg">
    <img src="screenshots/ryko-mark.svg" alt="RYKO" width="56">
  </picture>
</p>

<h1 align="center">RYKO</h1>

<p align="center">
  Plataforma SaaS para la recepción de gimnasios: check-in, socios, membresías, cobros, clases y una app para los socios.<br>
  <a href="https://rykoapp.pages.dev"><strong>rykoapp.pages.dev</strong></a> · <a href="README.en.md">Read in English</a>
</p>

> **🇺🇸 In English:** RYKO is a multi-tenant SaaS platform for gym front desks that I designed, built and run end to end. It has four apps from one codebase: an offline-first front desk (Electron), an owner dashboard, a members' PWA and an operations console. It's built with FastAPI, PostgreSQL, React and TypeScript, and self-hosted with Docker and Cloudflare Tunnel. The code is private, and I'm happy to walk through it live in an interview. **[Full README in English →](README.en.md)**

---

> El código de RYKO está en un repositorio privado. Este repo es una vitrina del proyecto: qué hace, cómo se ve y cómo está construido.
> **En una entrevista puedo enseñar el código en vivo** y recorrer cualquier parte: la arquitectura, la sincronización offline, las licencias o las pruebas.

## Qué es

RYKO es un producto completo, diseñado, construido y operado de punta a punta por mí. Es multiempresa y se cobra por suscripción: cada gimnasio prende solo las funciones que usa, sin código especial por cliente.

| App | Para quién | Dónde corre | Qué hace |
|---|---|---|---|
| **RYKO Recepción** | Recepcionistas | Windows (Electron) | Check-in por QR, socios, membresías, cobros, caja, tienda de mostrador y modo kiosco. **Funciona sin internet** y sincroniza al volver |
| **RYKO Admin** | Dueños y gerentes | Escritorio y navegador | Tablero del día, socios en riesgo, catálogo, clases, rutinas, reportes, cortes de caja, equipo y personalización de marca |
| **App del socio** | Socios del gimnasio | PWA en cualquier celular | Credencial QR, membresía y pagos, reservas de clases, rutinas y progreso, con la marca de cada gimnasio |
| **RYKO Control** | Operación de RYKO | Web privada (VPN) | Gimnasios, planes, licencias por dispositivo, versiones y salud del servidor |

## Capturas

Todas las capturas usan **Fénix Gym**, el gimnasio de demostración con seis meses de datos ficticios que genera la propia plataforma.

**RYKO Recepción**: quién está dentro, búsqueda por nombre, teléfono o QR, y el estado de sincronización y licencia siempre visible.

![RYKO Recepción](screenshots/recepcion.png)

**Ficha del socio en Recepción**: registrar entrada, renovar, reservar clase y credencial.

![Ficha del socio](screenshots/recepcion-socio.png)

**RYKO Admin**: el tablero muestra solo lo de hoy: ingresos, entradas, membresías por vencer y socios en riesgo de irse.

![RYKO Admin](screenshots/admin-inicio.png)

<table>
  <tr>
    <td width="50%"><img src="screenshots/admin-reportes.png" alt="Reportes"><br><sub><b>Reportes</b>: ingresos, asistencia, valor de un socio y exportación a Excel.</sub></td>
    <td width="50%"><img src="screenshots/admin-clases.png" alt="Clases"><br><sub><b>Clases</b>: horario semanal por sala, entrenadores y cupos.</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="screenshots/admin-oscuro.png" alt="Tema oscuro"><br><sub><b>Tema oscuro</b> en todas las apps, desde el primer día.</sub></td>
    <td width="50%" align="center"><img src="screenshots/app-socio.png" alt="App del socio" width="240"><br><sub><b>App del socio</b> (PWA): días restantes, credencial, pagos y clases.</sub></td>
  </tr>
</table>

## Arquitectura

```mermaid
flowchart TB
  subgraph Clientes["Frontend · un solo código React + TypeScript"]
    direction LR
    REC["RYKO Recepción<br/>Electron · Windows<br/>IndexedDB offline"]
    ADM["RYKO Admin<br/>Electron / navegador"]
    MEM["App del socio<br/>PWA · Web Push"]
    CTL["RYKO Control<br/>web privada"]
  end

  PAGES["rykoapp.pages.dev<br/>Cloudflare Pages<br/>endpoint.json firmado (Ed25519)"]

  subgraph Infra["Infraestructura · servidor propio con Docker Compose"]
    direction TB
    TUN["Cloudflare Tunnel<br/>sin puertos abiertos"]
    CADDY["Caddy<br/>HTTPS y enrutamiento"]
    subgraph Backend["Backend · FastAPI (Python)"]
      direction LR
      API["api/v1<br/>rutas"] --> SVC["services<br/>reglas de negocio y permisos"] --> REPO["repositories<br/>acceso a datos por empresa"]
    end
    WORKER["worker<br/>correos y tareas diarias"]
    PG[("PostgreSQL 16")]
    OPS["Respaldos cifrados (restic)<br/>Uptime Kuma · Tailscale"]
  end

  REC & ADM & MEM -- "1 · ¿dónde está la API?" --> PAGES
  REC & ADM & MEM -- "2 · HTTPS /api/v1" --> TUN
  CTL -. VPN .-> CADDY
  TUN --> CADDY --> API
  REPO --> PG
  WORKER --> PG
  PG -.-> OPS
```

**Backend.** FastAPI, SQLAlchemy 2 async, Pydantic 2 y Alembic sobre PostgreSQL 16, con capas estrictas: las rutas solo parsean y llaman a un servicio, los servicios tienen la lógica de negocio y los permisos, y solo los repositorios tocan la base de datos. Cada consulta de negocio se filtra por empresa (`tenant_id` sale del token, nunca del cuerpo de la petición), y hay pruebas que verifican el aislamiento entre gimnasios.

**Frontend.** React 19, TypeScript, Vite y Tailwind 4 sobre Radix UI y Motion. Un solo código se compila en cuatro perfiles (Recepción, Admin, socio y Control). Los tipos de la API se generan desde el OpenAPI del backend, así que los contratos tienen una sola fuente de verdad. Todo el estilo sale de tokens de diseño, y cada gimnasio personaliza su marca, color, fuente y tema sin tocar código.

**Infraestructura.** Todo corre en un servidor propio con Docker Compose, a costo de infraestructura cero: Cloudflare Tunnel publica la API sin abrir puertos, Caddy enruta con HTTPS y Tailscale protege la administración. Las apps encuentran la API leyendo un `endpoint.json` **firmado con Ed25519**, así que la dirección del servidor puede cambiar sin reinstalar ninguna app. Los releases se despliegan con un runner de GitHub Actions dentro del propio servidor.

## Decisiones técnicas que me gusta explicar

- **Operación offline con sincronización.** Recepción guarda en IndexedDB (Dexie) y registra check-ins y cobros sin internet. Al volver la conexión sincroniza por `change_seq` y `row_version`, con IDs generados en el cliente y reglas de negocio para los conflictos.
- **Licencias por dispositivo.** Cada caja se activa con un código. El servidor guarda solo el hash del token y emite una licencia firmada que permite operar offline. Si un gimnasio deja de pagar, sus dispositivos se suspenden desde RYKO Control.
- **Funciones por gimnasio.** Clases, tienda, aforo, kiosco, torniquete, planes familiares y más se prenden o apagan por gimnasio, y los planes de suscripción definen los límites.
- **Actualizaciones automáticas sin firma de código.** Instaladores de Windows compilados en Docker (electron-builder) y auto-update con versiones obligatorias que primero suben lo pendiente.
- **Demo generada por la plataforma.** Un visitante obtiene su propio Fénix Gym con meses de historia (socios, pagos, visitas, clases y rutinas) y abre cada app con un clic.

## Stack

| Capa | Tecnologías |
|---|---|
| Backend | Python, FastAPI, SQLAlchemy 2 (async), Pydantic 2, Alembic, PostgreSQL 16 |
| Frontend | React 19, TypeScript, Vite, Tailwind CSS 4, Radix UI, Motion, Dexie (IndexedDB) |
| Escritorio y móvil | Electron + electron-builder, PWA con Service Worker y Web Push |
| Infraestructura | Docker Compose, Caddy, Cloudflare Tunnel y Pages, Tailscale, restic, Uptime Kuma |
| Calidad | pytest, Ruff, Vitest, Playwright (e2e), GitHub Actions con runner propio |

## En números

- 4 aplicaciones sobre una sola base de código de frontend y un solo backend
- ~245 endpoints REST en 45 módulos de API
- 350+ pruebas de backend y 26 suites end-to-end con Playwright que recorren Recepción, Admin y la app del socio como lo haría un gimnasio
- 40 migraciones de base de datos y 85+ pull requests revisados desde octubre de 2026

---

<p align="center">¿Quieres ver el código? Con gusto lo recorro contigo en una llamada.</p>
