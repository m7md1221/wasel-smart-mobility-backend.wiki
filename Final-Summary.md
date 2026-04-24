
##  Platform Recap
 
**Wasel Smart Mobility Backend** is a production-grade, API-first mobility intelligence platform that brings together:
 
-  **Stateless JWT authentication** with three well-scoped roles
-  **Smart route estimation** with avoidance constraints and caching
-  **Crowdsourced reports** with voting, comments, moderation, and full audit trails
-  **Curated checkpoints and incidents** with lifecycle management
-  **Multi-channel notifications** via Telegram, Email, and in-app alerts
-  **Advanced moderation logic** including duplicate detection and KPI dashboards
-  **Clean integrations** with ORS, Telegram, Nodemailer, and GraphQL
-  **Complete admin control surface** ready for any dashboard frontend
 
---
 
##  What Makes Wasel Stand Out
 
1. **Layered architecture** — Clear separation between routes, controllers, services, and models.
2. **Dual API surface** — REST and GraphQL from the same business logic.
3. **Crowdsourced + curated hybrid** — Reports feed intelligence, but checkpoints/incidents provide curated truth.
4. **Production-grade concerns** — Caching, timeouts, validation, audit logs, and performance testing are all first-class citizens.
5. **Real-world impact** — Designed for regions where road conditions shift rapidly and matter deeply.
 
---
 
##  Getting Started
 
```bash
# 1. Clone the repo
git clone https://github.com/m7md1221/wasel-smart-mobility-backend.git
cd wasel-smart-mobility-backend
 
# 2. Install dependencies
npm install
 
# 3. Configure environment
cp .env.example .env
# ...edit values...
 
# 4. Start the server
npm run dev
```
 
The API is now live at `http://localhost:4000/api/v1`.
 
Open **Swagger UI** at `http://localhost:4000/api-docs` to explore every endpoint interactively.
 
---
 
##  Production with Docker
 
```bash
docker compose up --build -d
docker compose logs -f app
```
 
---
 
##  Built By
 
- **Mohammad Dawabsheh** — [LinkedIn](https://www.linkedin.com/in/mohammad-dawabsheh-193050308/)
- **Deema Daraghmeh** — [LinkedIn](https://www.linkedin.com/in/deema-daraghmeh)
- **Ameen Salah Aldeen** — [LinkedIn](https://www.linkedin.com/in/ameen-salahat)
- **Marah Sirhed** — [LinkedIn](https://www.linkedin.com/in/marah-sirhed)
 
---
 
##  Contributing
 
We welcome pull requests. Please:
 
1. Fork the repository
2. Create a feature branch: `git checkout -b feature/your-feature`
3. Run `npm run lint` and `npm run format`
4. Commit with clear messages
5. Open a PR with a concise description and test notes
 
---
 
>  **Wasel** — *Because mobility data is only as good as the community and system behind it.*
