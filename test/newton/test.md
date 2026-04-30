# Newton — Test

**Skill:** The Causalist — Blast Radius / Impact Analysis
**Trigger phrase used:** "Newton, blast radius"

---

## Prompt

> "Newton, blast radius — we're changing auth from session-based to JWT. What does this actually affect?"

---

## Without Skill (Generic Response)

Switching from session-based to JWT authentication is a significant architectural change. You'll need to update your login and logout flows, handle token expiration and refresh logic, and make sure your frontend is storing tokens securely. Remember that JWTs are stateless, so you'll lose the ability to invalidate individual sessions server-side unless you build a token blacklist.

---

## With Skill

**Direct impact — what you're replacing**

| Component | Session-based behavior | JWT behavior | What breaks |
|---|---|---|---|
| Login | Server creates session, stores in DB | Server issues signed token | Session table becomes unused — need migration plan |
| Logout | Server deletes session record | Server can't invalidate token | Logout no longer guarantees revocation |
| Auth check | Server looks up session ID in DB on every request | Server verifies token signature locally | No DB lookup — faster, but no real-time revocation |
| "Remember me" / expiry | Server controls session TTL | Token TTL baked in at issue time | Expiry logic moves to token claims + refresh flow |

---

**Second-order impact — what depends on sessions that you might not have mapped**

- **"Kick all sessions" / force logout:** Used for password resets, suspicious activity, admin lockout. With sessions, one DB delete invalidates all. With JWT, you need a token blacklist or short TTL + refresh rotation to replicate this.
- **Concurrent session limits:** If you limit users to N active sessions, that logic lives in the session table. It needs to be re-implemented.
- **Session-scoped permissions:** If roles/permissions are stored server-side and re-checked on each request, JWT moves those claims into the token. Stale permissions (user role changed mid-session) won't be reflected until token expiry.
- **Audit logging:** If you log actions by session ID, that reference breaks. Token `jti` (JWT ID) can replace it but requires wiring up.
- **CSRF protection:** Session-based auth with cookies typically uses CSRF tokens. JWTs stored in Authorization headers sidestep CSRF — but if you store JWTs in cookies, CSRF protection is still required.

---

**Third-order impact — what you'll be surprised by**

- **All existing active sessions are invalidated on cutover.** Every logged-in user gets logged out. Plan for this or phase the rollout.
- **Token size:** JWTs are larger than session IDs. If you're storing tokens in cookies, size limits (4KB) may become an issue if claims are large.
- **Mobile / native clients:** If any clients cache session cookies, they'll need to be updated to handle Bearer tokens in headers.
- **Third-party integrations:** Any service that validates your auth (SSO partners, API consumers, webhooks with user context) may need updates.

---

**What to nail before cutting over**

1. Token revocation strategy (blacklist vs. short TTL + refresh rotation)
2. Force-logout / password reset flow re-implementation
3. Permissions freshness — how stale can claims get?
4. Cutover plan — rolling migration or hard cutover with session-expiry window?

*The biggest risk isn't the auth flow itself — it's the 3–4 places that assume sessions can be revoked on demand. Find those before you ship.*
