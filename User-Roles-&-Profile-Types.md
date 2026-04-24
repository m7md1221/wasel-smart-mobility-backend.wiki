
The content stewards of the platform. Moderators keep crowdsourced data clean, accurate, and trustworthy.
 
**Can do (everything a Citizen can, plus):**
- Access the moderation queue, stats, logs, and duplicate detection
- Approve, reject, or delete reports
- Create checkpoints and update their status
- Update incident status lifecycle
- View all users (read-only)
- Receive and manage global alerts
 
**Cannot do:**
- Create, delete, activate, or deactivate user accounts
- Access system-level admin settings
 
---
 
### ADMIN
 
The highest-privilege role with **full operational control**.
 
**Can do (everything a Moderator can, plus):**
- Create users directly via `POST /users`
- Delete users
- Activate or deactivate user accounts
- Update any user's profile
- Full access to every moderation and audit endpoint
- Manage every checkpoint and incident
 
---
 
## Role Summary Table | Capability | CITIZEN | MODERATOR | ADMIN | |------------|:-------:|:---------:|:-----:| | Sign up / Log in | Yes | Yes | Yes | | View own profile | Yes | Yes | Yes | | Submit report | Yes | Yes | Yes | | Vote / Comment on reports | Yes | Yes | Yes | | Estimate route | Yes | Yes | Yes | | Subscribe to alerts | Yes | Yes* | Yes* | | View moderation queue | No | Yes | Yes | | Moderate / delete reports | No | Yes | Yes | | Manage checkpoints / incidents | No | Yes | Yes | | List all users | No | Yes | Yes | | Create user | No | No | Yes | | Delete user | No | No | Yes | | Activate / Deactivate user | No | No | Yes | <sub>*Moderators and Admins can unsubscribe any user from categories/locations.*</sub>
 
---
 
## Endpoints Per Role
 
### Citizen-accessible
 
```
POST /users/signup
POST /users/login
GET /users/myprofile
PUT /users/:id (own profile)
POST /alertSubscriptions/subscribe
DELETE /alertSubscriptions/unsubscribeAll/:userId
PUT /alertSubscriptions/update/category
PUT /alertSubscriptions/update/location
POST /reports
POST /reports/:id/vote
POST /reports/:id/comments
DELETE /reports/:id/comments/:commentId
POST /incidents
POST /routes/estimate
```
 
### Moderator-accessible (in addition to Citizen)
 
```
GET /users
GET /users/:id
GET /reports/moderation/queue
GET /reports/moderation/stats
GET /reports/moderation/logs
GET /reports/moderation/duplicates
POST /reports/:id/moderate
DELETE /reports/:id
POST /checkpoints
PUT /checkpoints/:id/status
PUT /incidents/:id/status
GET /alerts
```
 
### Admin-only
 
```
POST /users
DELETE /users/:id
POST /users/deactivate/:id
POST /users/activate/:id
```
 
---
 
## Verification & Account-State Workflows
 
### Account Activation Flow
1. A new user signs up — record created with an active state by default.
2. If an admin deactivates the account, all subsequent login attempts are rejected.
3. `POST /users/activate/:id` — restores access; the user can log in again.
 
### Account Deactivation Flow
1. Admin calls `POST /users/deactivate/:id`.
2. The user's `isActive` flag is set to `false`.
3. Existing JWTs remain valid until expiration (short-lived tokens mitigate this).
4. Next login attempt returns a `403 Account deactivated` error.
 
### Role Assignment
- The `CITIZEN` role is assigned automatically at signup.
- `MODERATOR` and `ADMIN` roles can only be granted via `POST /users` or `PUT /users/:id` by an existing admin.
 
---
 
## Closing Summary
 
Wasel's three-tier role system is lean but effective — it covers the everyday citizen, the community moderator, and the platform admin without introducing unnecessary complexity. Every endpoint's required role is explicit and enforced at the middleware layer, making the security model transparent and auditable.
