<!-- Template — /setup replaces [UPPER_SNAKE_CASE] tokens. Lifecycle: created by /setup, extended by /expand (additive), cleared by /reset. -->

## Identity

- **Name:** Nicolás Nitri
- **Location:** Santa Fe, Argentina
- **Phone:** +54 342 514-0962
- **Email:** nitri.nicolas@gmail.com
- **LinkedIn:** linkedin.com/in/nicolás-nitri
- **Languages:** Spanish (native); English (intermediate: advanced technical reading, basic conversation)
- **Employment Status:** Actively searching
- **Constraints:** Hybrid only in Santa Fe; any role outside Santa Fe must be fully remote. Argentine companies preferred; Spanish-speaking LATAM/Spain companies hiring remotely from Argentina are also acceptable.

---

## Education

- **Degree:** Ingeniería en Informática (incomplete: partial studies, ~3 years of coursework)
- **Field:** Computer Engineering (Informática)
- **Period:** Enrolled 2012–2022
- **Institution:** Universidad Nacional del Litoral (UNL)
- **Key Topics:** Data structures, algorithms, object-oriented programming, mathematical foundations, software development methodologies and lifecycle, team dynamics

---

## Professional Experience

### Front-End Developer — DINOIA
**Period:** October 2020 – June 2026 | **Location:** Santa Fe, Argentina

- Implemented each screen from the Figma design provided, across all the projects below.

**CaravanTechs — Livestock and agricultural management platform with real-time monitoring**
*Angular · TypeScript · Mapbox GL · Socket.IO · RxJS*
- Developed all new product features within a multidisciplinary team (design, backend, PM).
- Identified and led a complete structural refactor: migrated from monolithic modules to a modular architecture with lazy loading, drastically reducing the initial load (previously ~100 MB) and the initial load time.
- Established folder structure, module conventions and code standards that allowed new features to be developed in an orderly, scalable way.
- Worked on a legacy codebase with outdated dependencies, applying modern patterns within the existing constraints.

**Punto de Venta — Web application for the operational and financial management of parking facilities**
*Next.js 15 · React 19 · TypeScript · Tailwind CSS · shadcn/ui · Zustand · SWR · Firebase · Zod · React Hook Form · Orval · next-intl*
- Completed the full migration of a legacy React application to Next.js 15 with App Router, implementing a functional-domain architecture and a subdomain-based multitenant architecture.
- Implemented authentication with Firebase Authentication, multi-layer middlewares protecting public/private routes, custom guards and secure session handling.
- Designed a subdomain-based multitenant architecture in which a single codebase serves 6+ municipalities, with dynamic themes, isolated Firebase projects, feature flags and per-environment configuration, resolved via Next.js middleware without per-client rebuilds.
- Implemented Orval + OpenAPI to auto-generate the typed HTTP client, with a custom mutator that abstracts Firebase authentication, automatic token refresh and multi-format responses (JSON/PDF/Excel).

**Parking Web QR App — QR-based parking payment application**
*React 18 · TypeScript · Firebase*
- Designed a multitenant architecture with a single build and dynamic tenant detection at runtime by subdomain or query param, without environment variables and with per-client theming.
- Implemented a 3-step payment flow integrating 3 external payment gateways (Mercado Pago, Plus Pagos, Pago Tic).
- Integrated Firebase Anonymous Auth to allow payment without registration, using ID tokens to authenticate all backend API calls.

**Parking Dashboard — Web application for the operational management of urban parking zones**
*React 18 · TypeScript · Redux Toolkit · MUI v5 · Node.js/Express (BFF) · OAuth 2.0 PKCE · Deck.GL · Mapbox GL*
- Designed a subdomain-based multitenant architecture with automatic tenant detection and per-tenant feature flags.
- Built a BFF (Backend for Frontend) in Express that centralizes OAuth authentication, proxies to microservices, manages sessions and generates guest JWT tokens for embedded analytics.
- Implemented a real-time interactive map with Deck.GL and Mapbox GL, with dynamic layers, occupancy heatmaps and 3D perspective.

---

## Independent Projects

### Crypto Tracker — Cryptocurrency tracking REST API
*Node.js 24 · TypeScript · Express 5 · MongoDB/Mongoose · Agenda · Firebase Auth · Zod · Pino · Vitest · Docker Compose · GitHub Actions · Render*
- Built a backend that polls CoinGecko prices every 10 minutes, stores them as a time series and exposes a 33-operation REST API documented with OpenAPI 3.0, with contract tests validating every route against the specification.
- Separated the API from a scheduled-jobs worker (Agenda), with a distributed lock (lease) on MongoDB to prevent duplicate executions across instances.
- Implemented watchlists and price alerts with email notifications using the transactional outbox pattern (multi-document transactions, optimistic concurrency, idempotent deduplication), hysteresis and cooldown.
- Implemented authentication with Firebase Auth and roles, Zod validation, per-IP and per-user rate limiting, CORS allowlist, helmet and structured logging (pino).
- Modeled prices in time-series collections with TTL and indexes verified by execution-plan tests (IXSCAN).
- Built a suite of 600+ tests (Vitest, Supertest, in-memory MongoDB with replica set) that includes the API contract tests and the index execution-plan tests; CI on GitHub Actions.
- Worked with spec-driven development (OpenSpec): took requirements to spec proposals and developed each spec separately on its own branch (implementation, archive, commit and merge) before moving to the next; 50+ specs in total.

---

## Technical Skills

- **Primary:** TypeScript, JavaScript, React 18/19, Next.js 15 (App Router), Angular, HTML/CSS (advanced)
- **Secondary:** Redux Toolkit, Zustand, SWR, RxJS, Orval + OpenAPI, Tailwind CSS, shadcn/ui, MUI v5, React Hook Form, Zod, Node.js / Express (BFF), MongoDB / Mongoose, Firebase Authentication, OAuth 2.0 PKCE, Socket.IO
- **Domain:** Multitenant architecture, responsive design, lazy loading / code splitting, internationalization (next-intl), geospatial and maps (Mapbox GL, Deck.GL), legacy migration and refactoring, spec-driven development with AI tools
- **Tools:** Git, Docker (Compose), GitHub Actions (CI/CD), Vercel, Render, Jira, Bitbucket, Figma, Confluence, Claude Code, OpenSpec

---

## References

Available upon request.

---

## AI Tool Override

<!-- Optional. If set, this name is used instead of "Claude Code" in all generated documents (DEC-017). -->
- **AI Tool Name:** Claude Code
