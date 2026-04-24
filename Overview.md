
Wasel Smart Mobility Backend is a layered, service-oriented Node.js platform designed to serve mobile and web clients with real-time mobility intelligence. It handles authentication, crowdsourced data ingestion, content moderation, route calculation, and multi-channel notification delivery — all through a well-structured REST and GraphQL API.
 
---
 
##  Core Features
 
-  **JWT-based Authentication** with role-based access control (Admin / Moderator / Citizen)
-  **Route Estimation** with avoidance constraints via OpenRouteService
-  **Checkpoint Management** with status history tracking
-  **Incident Reporting** with lifecycle management
-  **Crowdsourced Reports** supporting votes, comments, audits, and moderation
-  **Alert Subscriptions** filtered by category and geographic location
-  **Telegram Bot Integration** for interactive notifications
-  **Email Notifications** via Nodemailer (SMTP)
-  **Auto-generated API Documentation** via Swagger / OpenAPI
-  **Performance Testing** with k6 (read, write, mixed, soak, spike)
 
---
 
##  Additional Features
 
-  **GraphQL API** alongside REST for flexible querying
-  **Moderation Queue** with duplicate detection and audit logs
-  **Voting System** for community-driven report validation
-  **Comment Threads** on reports with ownership-based deletion
-  **Geolocation-aware filtering** for alerts and reports
-  **Docker & Docker Compose** ready
-  **ESLint + Prettier** for code quality
-  **Account activation/deactivation** by admins
 
---
 
##  Project Architecture
 
Wasel follows a **classic layered MVC-style architecture** that cleanly separates concerns across five horizontal layers:
 
```
┌─────────────────────────────────────────────┐
│           HTTP Clients (Web / Mobile)       │
└──────────────────┬──────────────────────────┘
                   │
┌──────────────────▼──────────────────────────┐
│  1. Routes Layer  (src/routes/v1/)          │
│     - Endpoint definitions                  │
│     - Middleware composition                │
└──────────────────┬──────────────────────────┘
                   │
┌──────────────────▼──────────────────────────┐
│  2. Middleware Layer (src/middlewares/)     │
│     - auth.js (JWT verification)            │
│     - rolesAuthorize.js (RBAC)              │
│     - validators                            │
└──────────────────┬──────────────────────────┘
                   │
┌──────────────────▼──────────────────────────┐
│  3. Controllers Layer (src/controllers/)    │
│     - HTTP request/response handling        │
└──────────────────┬──────────────────────────┘
                   │
┌──────────────────▼──────────────────────────┐
│  4. Services Layer (src/services/)          │
│     - Business logic                        │
│     - External API orchestration            │
└──────────────────┬──────────────────────────┘
                   │
┌──────────────────▼──────────────────────────┐
│  5. Models Layer (src/models/ — Sequelize)  │
│     - PostgreSQL persistence                │
└─────────────────────────────────────────────┘
```
 
###  Request Flow
 
1. An HTTP request enters the Express application.
2. Route-level middleware validates authentication, authorization, and input payloads.
3. The controller extracts validated data and delegates to a service.
4. The service executes business logic, interacts with models, and calls external APIs where needed.
5. A standardized JSON response is returned to the client.
 
This strict separation makes the system easier to test, extend, and reason about in production.
 
---
 
##  Tools & Technologies Used
 
### Backend Core
-  **Node.js 20+** — JavaScript runtime
-  **Express.js** — Minimalist web framework
-  **PostgreSQL 15+** — Primary relational database
-  **Sequelize ORM** — Model-to-database mapping
-  **JWT (jsonwebtoken)** — Stateless authentication
-  **fastest-validator** — Request payload validation
 
### GraphQL
-  **Apollo Server / graphql** — Flexible querying alongside REST
 
### Integrations
-  **OpenRouteService (ORS)** — Route and distance calculation
-  **Telegram Bot API** — Conversational alerts
-  **Nodemailer** — SMTP email delivery
 
### Tooling & DevOps
-  **Swagger UI + swagger-autogen** — Live API docs
-  **Docker + Docker Compose** — Containerized environments
-  **k6** — Load, soak, and spike testing
-  **ESLint + Prettier** — Linting and formatting
-  **Nodemon** — Hot-reload during development
 
---
 
##  Why Node.js?
 
Node.js was chosen as the backbone of Wasel for several deliberate reasons:
 
-  **Non-blocking I/O** — Perfect for an API-heavy, I/O-bound system that talks to a database, ORS, SMTP, and Telegram concurrently.
-  **Massive ecosystem** — Express, Sequelize, Nodemailer, and the GraphQL stack are all mature and production-proven.
-  **Lightweight concurrency** — The event-loop model handles thousands of simultaneous requests with low memory cost — critical for a mobility app where many users report and query at once.
-  **Unified language** — JavaScript on both client and server reduces the mental switch-cost for full-stack contributors.
-  **Fast iteration** — Hot reload with nodemon and rapid prototyping accelerate development speed without sacrificing quality.
 
---
 
##  File Structure
 
```
.
├── Dockerfile
├── docker-compose.yml
├── database/                 # SQL scripts & DB init assets
├── docs/wiki/                # Internal markdown wiki mirror
├── k6/                       # Performance testing scenarios
├── utils/                    # Standalone scripts and helpers
├── src/
│   ├── app.js                # Express app setup + Swagger UI mount
│   ├── server.js             # HTTP server & DB connection check
│   ├── config/               # DB, JWT, mailer, ORS configuration
│   ├── constants/            # Enums — including roles.js
│   ├── controllers/          # HTTP-layer request handlers
│   ├── middlewares/          # auth, rolesAuthorize, validators
│   ├── models/               # Sequelize ORM models
│   ├── routes/v1/            # Versioned route aggregator
│   ├── services/             # Business logic + integrations
│   ├── validators/           # fastest-validator schemas
│   ├── utils/                # Shared helpers
│   └── graphql/              # GraphQL typeDefs, resolvers, auth
├── swagger.js                # Generates swagger-output.json
├── swagger-output.json       # Generated OpenAPI spec
├── .env.example              # Environment template
└── package.json
```
 
###  Folder Purposes
 
- **`config/`** — Centralized config loaders (DB pool, JWT secret, SMTP settings, ORS URL/key).
- **`constants/`** — Static, shared enums like user roles, report types, and status codes.
- **`controllers/`** — Thin HTTP handlers. No business logic here — they just call services.
- **`middlewares/`** — Cross-cutting concerns: `auth.js` (JWT), `rolesAuthorize.js` (RBAC), input validation.
- **`models/`** — Sequelize model definitions mapping directly to PostgreSQL tables.
- **`routes/v1/`** — Versioned route registry. All endpoints are mounted under `/api/v1`.
- **`services/`** — The heart of the business logic. Reports moderation, routing, notifications, and auditing live here.
- **`validators/`** — fastest-validator schemas ensure request payloads are well-formed.
- **`graphql/`** — GraphQL schema, resolvers, and auth context wiring.
 
---
 
##  Database UML Overview
 
The PostgreSQL schema revolves around several key entities and their relationships:
 
### Primary Entities
 
- **`users`** — Stores citizens, moderators, and admins. One user can create many reports, votes, and subscriptions.
- **`reports`** — Crowdsourced incident/checkpoint reports created by users. Each report belongs to one user.
- **`report_votes`** — Junction table connecting users → reports. Each vote is a unique (user_id, report_id) pair.
- **`report_comments`** — Threaded comments on a report. Each comment belongs to a user and a report.
- **`report_audit`** — Audit trail for every status change or moderation action on a report.
- **`checkpoints`** — Physical checkpoints with current status and metadata.
- **`checkpoint_history`** — Immutable log of checkpoint status changes over time.
- **`incidents`** — Road incidents with a status lifecycle (reported → confirmed → resolved).
- **`alerts`** — Regional alerts triggered by reports/incidents.
- **`alert_subscriptions`** — Ties users to categories and/or locations they want to be alerted about.
 
###  Key Relationships
 
- `users` **1—N** `reports`
- `users` **N—M** `reports` (through `report_votes`)
- `reports` **1—N** `report_comments`
- `reports` **1—N** `report_audit`
- `checkpoints` **1—N** `checkpoint_history`
- `users` **1—N** `alert_subscriptions`
- `alert_subscriptions` → filter by **category** or **location**
 
This normalized design supports fast lookups, full audit traceability, and flexible subscription filtering.
 
---
 
##  API Documentation Overview
 
Wasel ships with a fully documented API surface accessible via **Swagger UI**:
 
-  **Swagger UI** → `GET /api-docs` (interactive)
-  **OpenAPI JSON** → `GET /swagger-output.json`
-  Regenerate → `node swagger.js`
 
###  API Exposure
 
- **REST:** `/api/v1` — Primary and most feature-complete surface.
- **GraphQL:** `src/graphql/` — Schema, resolvers, and auth for flexible client-driven queries.
 
Every endpoint is version-prefixed to support non-breaking evolution (`/api/v1` → `/api/v2`).
 
---
 
## Demo Section
 
>  **Live Demo:** _Coming soon_ — Demo video link will be published at `https://your-demo-link-here`.
>
>  **Screenshots:**
> - Swagger UI → `docs/images/swagger-ui.png`
> - Postman Collection Run → `docs/images/postman-run.png`
>
>  Contact the maintainers for early access or a guided walkthrough.
