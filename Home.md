
# 🏠 Welcome to the Wasel Smart Mobility Backend Wiki
 
Welcome to the official documentation hub for **Wasel Smart Mobility Backend** — an API-centric platform built to power intelligent mobility solutions across regions where real-time road conditions, checkpoint awareness, and crowdsourced traffic intelligence directly affect daily travel.
 
This wiki is your one-stop reference for understanding, deploying, integrating, and extending the Wasel platform.
 
---
 
## 🚦 What is Wasel?
 
Wasel is a production-grade backend system that enables:
 
- 🛣️ **Smart route estimation** with avoidance constraints (e.g., skip blocked checkpoints)
- 🚧 **Checkpoint status tracking** with full history
- 📢 **Crowdsourced incident reports** with voting, comments, and moderation
- 🔔 **Region-based alert subscriptions** delivered via email and Telegram
- 👮 **Admin and moderator control** over user-generated content
- ⚡ **High-performance** REST + GraphQL APIs backed by PostgreSQL
 
Built for scale. Designed for real-world mobility challenges.
 
---
 
## 🧭 Navigation Guide
 
Use the sidebar or the links below to navigate the documentation:
 
| Section | Description |
|---------|-------------|
| 📌 **Overview** | System architecture, tech stack, and design philosophy |
| 🔐 **User Authentication** | JWT flows, middleware, and registration |
| 👥 **User Roles & Profiles** | Citizens, Moderators, and Admins |
| 🚗 **F1 — Route Estimation** | Smart routing with avoid-constraints |
| 📢 **F2 — Reports System** | Crowdsourced reports, votes, comments, moderation |
| 📦 **F3 — Checkpoints & Incidents** | Lifecycle and moderation workflows |
| 🔔 **F4 — Alerts & Notifications** | Subscription-based delivery system |
| 🧠 **F5 — Moderation & Audit Logic** | Advanced content intelligence |
| 🤝 **F6 — Integrations** | ORS, Telegram, Nodemailer |
| 📊 **F7 — Admin Dashboard & Control** | System-wide oversight |
 
---
 
## 🚀 Quick Links
 
- 📘 **Swagger UI:** `GET /api-docs`
- 📄 **OpenAPI JSON:** `GET /swagger-output.json`
- 🧪 **Performance Tests:** `k6/` directory
- 🐳 **Docker Compose:** One-command local environment
- 🌐 **Base API Path:** `/api/v1`
 
---
 
> 💡 **New here?** Start with the **Overview** page to understand the full architecture, then dive into the specific feature page that matters to you
