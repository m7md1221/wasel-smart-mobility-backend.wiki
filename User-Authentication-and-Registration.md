Page Title (use this in GitHub): 
 🔐 User Authentication and Registration 
Suggested filename: User-Authentication.md
📋 Copy ALL content between the lines below and paste it into GitHub Wiki's markdown editor:
# 🔐 1. User Authentication and Registration
 
## 📖 Overview
 
Authentication in Wasel is implemented using **stateless JSON Web Tokens (JWT)**. This choice provides horizontal scalability (no server-side session store) and straightforward integration with mobile clients.
 
Every protected route verifies the JWT via middleware, extracts the user identity and role, and injects it into `req.user` so that downstream controllers can apply fine-grained logic.
 
---
 
## 🔄 Authentication Workflow
 
```
┌──────────┐   1. POST /users/signup    ┌──────────────┐
│  Client  │ ─────────────────────────▶ │   Backend    │
└──────────┘                            └──────┬───────┘
                                               │ hash password (bcrypt)
                                               │ insert user (role=CITIZEN)
                                               ▼
                                        ┌──────────────┐
                                        │  PostgreSQL  │
                                        └──────┬───────┘
                                               │
┌──────────┐   2. POST /users/login     ┌──────▼───────┐
│  Client  │ ─────────────────────────▶ │  Verify pw   │
└────┬─────┘                            │  Sign JWT    │
     │                                  └──────┬───────┘
     │   3. { token, user }                    │
     │ ◀────────────────────────────────────── ┘
     │
     │   4. Authorization: Bearer <token>
     └─────────────────────────────────────▶  Protected routes
```
 
### Step-by-Step
 
1. **Registration** — The client sends credentials to `POST /users/signup`. The server hashes the password, creates the user, and assigns the default `CITIZEN` role.
2. **Login** — The client sends credentials to `POST /users/login`. On success, the server signs a JWT containing `{ userId, role }` and responds with the token.
3. **Authenticated Requests** — The client attaches the token on every subsequent request using the `Authorization: Bearer <token>` header.
4. **Token Verification** — The `auth.js` middleware validates the signature, expiration, and payload.
5. **Authorization Check** — For role-restricted endpoints, `rolesAuthorize.js` enforces that `req.user.role` matches one of the allowed roles.
 
---
 
## 🧱 Middleware Logic
 
### `src/middlewares/auth.js`
 
Responsibilities:
- Extract the token from the `Authorization` header.
- Reject requests missing the header with `401 Missing authorization header`.
- Verify the JWT signature using `JWT_SECRET`.
- Decode and attach the payload to `req.user`.
- Pass control to the next handler or return `401 Invalid/Expired token`.
 
### `src/middlewares/rolesAuthorize.js`
 
Responsibilities:
- Implemented as `authorizeRole(...roles)` — a factory that accepts one or more allowed roles.
- Reads `req.user.role` (populated by `auth.js`).
- Returns `403 Forbidden` if the user's role is not in the allowed list.
- Otherwise, calls `next()`.
 
**Typical composition example:**
```js
router.post('/users', auth, authorizeRole('ADMIN'), userController.create);
```
 
---
 
## 🔌 API Endpoints
 
All endpoints live under `/api/v1`.
 
| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| `POST` | `/users/signup` | Public | Register a new user (defaults to CITIZEN) |
| `POST` | `/users/login` | Public | Log in and receive a JWT |
| `GET`  | `/users/myprofile` | 🔐 Auth | Fetch the authenticated user's profile |
 
### Example: Login
 
```bash
curl -X POST http://localhost:4000/api/v1/users/login \
  -H "Content-Type: application/json" \
  -d '{ "email": "citizen@example.com", "password": "MySecret#1" }'
```
 
**Response:**
```json
{
  "token": "eyJhbGciOiJIUzI1NiIs...",
  "user": { "id": 42, "email": "citizen@example.com", "role": "CITIZEN" }
}
```
 
### Example: Authenticated Request
 
```bash
curl -X GET http://localhost:4000/api/v1/users/myprofile \
  -H "Authorization: Bearer <token>"
```
 
---
 
## 🔑 Token Handling Notes
 
- **Signing Algorithm:** HS256 (symmetric)
- **Secret:** Loaded from the `JWT_SECRET` environment variable — **never** committed to source control
- **Payload:** `{ userId, role, iat, exp }`
- **Expiration:** Configurable; tokens should be short-lived for security
- **Transport:** Always sent via the `Authorization: Bearer <token>` header
- **Rotation:** If `JWT_SECRET` is leaked, rotate it and invalidate all issued tokens
- **GraphQL:** The same JWT is accepted via `src/graphql/auth.js`, enabling unified auth across REST and GraphQL
 
> ⚠️ **Security Tip:** Never log JWTs, never store them in localStorage for web clients (prefer httpOnly cookies), and always serve the API over HTTPS in production.
 
---
 
## 🔒 Closing Summary
 
Authentication in Wasel is intentionally simple, stateless, and production-ready. JWT provides scale-friendly identity verification, while the `auth + authorizeRole` middleware pair keeps route-level security declarative and easy to audit.

