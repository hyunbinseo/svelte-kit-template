# 11 Sessions

**Goal**: Browsers hold sessions the server checks and can revoke, following [Pilcrow's auth book](https://auth.pilcrowonpaper.com/sessions).

## Rules

### Table

1. `user_session` sits in `user/schema.ts` ([05](./05-database.md) rule 3): `id` (a UUID, [06](./06-schema.md) rule 2, since the cookie holds it), `userId`, `secretHash`, `createdAt`, `expiresAt`, and a `revoked` soft-delete group (06 rule 9). `secretHash` is a `blob`. `CHECK`s: `secretHash` is 32 bytes, `expiresAt` is after `createdAt`, and `revokedAt` isn't before `createdAt`. `userId` is indexed (06 rule 14).
2. Sessions store no IP or user agent, which closing would have to erase (06 rule 17); the insert's audit entry already holds the IP ([09](./09-audit-logging.md) rule 15).
3. Reason codes are snake-case `[actor]_[verb]`, the prefix naming who decided: `user_`, `admin_`, `system_` (no user acts), or `cascade_` (a parent row ended), so an audit entry shows it without resolving `[verb]By`. `revokedReason` starts with `user_logged_out`.

### Token

4. The cookie value is `[userSessionId].[secret]`, the secret being 32 random bytes in base64url. Only the secret's SHA-256 hash is stored (09 rule 3), compared with `timingSafeEqual` after the row is found by ID, so a leaked database holds no usable token.
5. A token parses only in canonical form: a lowercase UUID (as `randomUUIDv7` produces), a dot, and 43 base64url characters that re-encode to themselves, so one secret has one cookie value. Anything else counts as no session.
6. `token.ts` imports no `$app/*`, so commands, seeds, and the CLI can use it ([02](./02-cli-separation.md) rule 5).

### Cookie

7. The `session` cookie is `HttpOnly`, `Secure`, and `SameSite=Lax`, with path `/`, expiring with its session. SvelteKit drops `Secure` on `http://localhost` ([SvelteKit cookies](https://svelte.dev/docs/kit/@sveltejs-kit#Cookies)), so [10](./10-e2e-harness.md)'s server URL uses the host `localhost`, not `127.0.0.1`, reachable over IPv4 and IPv6.
8. The cookie has no `__Host-` prefix, which requires `Secure`; accepted.

### Requests

9. Without a cookie, `handle` reads nothing, so prerendering touches no database. Otherwise it reads the active session (unrevoked and unexpired at `now`) by ID with one query and compares the hash. On a match, it sets `locals.session` to `{ userId, userSessionId }`, casting `userId` to `SessionUserId` ([07](./07-commands.md) rule 19), which nothing else outside tests does. Otherwise (malformed, unknown, wrong secret, expired, revoked), it deletes the cookie and leaves `locals.session` unset.
10. Nothing about a session is cached across requests, so revocation and expiry apply to the next request.
11. Sessions last 30 days and slide: once less than half is left, `extendUserSession` resets `expiresAt` to `now` plus the lifetime, and the cookie is set again, so a session writes at most once per half lifetime. If `extendUserSession` returns a code (the session ended meanwhile), the request has no session, as in rule 9. There's no absolute lifetime; accepted, since logout and closing revoke. The lifetime lives in `src/lib/auth/config.ts`, importable by client code.
12. The audit context's `userId` (09 rule 16) is `locals.session?.userId`, set before the extension, so the extension's entry names its user.
13. `requireSession` returns `locals.session`, throwing `error(401)` without one. `requireLoggedOut` redirects (`303`) home with one. Both read `getRequestEvent()`, so they work in loads and remote functions.
14. `/account`, guarded by `requireSession`, holds the logout form.

### Logout

15. `logout` is a remote form, since SvelteKit's CSRF check rejects a cross-site `POST` but not a `GET`. It revokes the session with `revokeUserSession` (`user_logged_out`, by its user), deletes the cookie, and redirects (`303`) home. Without a session, or when `revokeUserSession` returns a code, it still deletes the cookie and redirects.
16. `revokeUserSession` fails with a code when the session isn't active, or the actor isn't an active user or `null` (07 rule 25).

### Purge

17. `purgeUserSessions`, a CLI-only command (07 rule 13), deletes sessions more than 4 days past their expiry or revocation and returns `purgedCount`, so with a daily run none outlives 5 days: 개인정보 is destroyed 지체 없이 once its purpose ends ([개인정보 보호법](https://www.law.go.kr/법령/개인정보보호법) 제21조 ①), which [표준 개인정보 보호지침](https://www.law.go.kr/행정규칙/표준개인정보보호지침) 제10조 ① reads as within 5 days.
18. `cli/db/purge.ts` (09 rule 27) runs it and prints its count.
19. It runs daily through 09 rule 29's sample units.

### Tests

20. `seedUser` and `seedUserSession` live in `src/db/server/app/testing.ts` (10 rule 20). `seedUserSession` returns the cookie value with the row.
21. Unit tests cover token parsing (canonical and each malformed form) and each command (07 rule 34).
22. E2E tests cover the cookie lifecycle on `/account`: kept, extended, and deleted for each failed case (rule 9), and logout.

## Files

- `src/db/server/app/user/schema.ts`: `userSessionTable`, `UserSessionInsert`, `UserSessionSelect` added.
- `src/db/server/app/relations.ts`: `userSessionTable` added.
- `src/db/server/app/user/queries.ts`: `findActiveUserSession`.
- `src/db/server/app/user/commands.ts`: `extendUserSession`, `revokeUserSession`.
- `src/db/server/app/testing.ts`: `seedUser`, `seedUserSession` added.
- `src/db/server/app/client.ts`: the context's `userId` set.
- `src/lib/enums/user.ts`: `userSessionRevokedReasons`, `UserSessionRevokedReason`.
- `src/lib/auth/config.ts`: `SESSION_LIFETIME_MS`.
- `src/lib/auth/logout.remote.ts`: `logout`.
- `src/lib/server/auth/token.ts`: `createSecret`, `formatToken`, `parseToken`, `hashSecret`, `isSameHash`.
- `src/lib/server/auth/session.ts`: `handleSession`, `setSessionCookie`, `deleteSessionCookie`, `requireSession`, `requireLoggedOut`.
- `src/hooks.server.ts`: `handle`.
- `src/app.d.ts`: `App.Locals['session']`.
- `src/routes/account/`
- `cli/db/app/user/commands.ts`: `purgeUserSessions`.
- `cli/db/purge.ts`: runs `purgeUserSessions`.
- `tests/session.e2e.ts`
- `drizzle/app/[timestamp]_init/` regenerated (05 rule 15).

## Checks

- [ ] A seeded session's cookie opens `/account`, and the cookie keeps its value.
- [ ] A cookie from `setSessionCookie` is `HttpOnly`, `SameSite=Lax`, and `Path=/`, and expires at the row's `expiresAt`; on a non-localhost origin it's also `Secure` (a unit test).
- [ ] A session with under half its lifetime left is extended in the database and its cookie's expiry moves.
- [ ] A malformed cookie, a wrong secret, an expired session, and a revoked session each get a `401` on `/account` and a deleted cookie.
- [ ] Logout revokes the session with `user_logged_out`, deletes the cookie, and the old cookie then gets a `401`. A logout whose session was revoked meanwhile still deletes the cookie and redirects.
- [ ] A logout form posted from another origin is rejected.
- [ ] `parseToken` rejects a non-UUID ID, an uppercase ID, a short or long secret, and a non-canonical last character.
- [ ] No column or audit param holds a session secret: a seeded session's and the logout's entries hold only its hash.
- [ ] In mode `e2e`, the extension's audit entry has the session's `userId`.
- [ ] `requireLoggedOut` redirects a signed-in request from a sample route.
- [ ] `purgeUserSessions` deletes sessions more than 4 days past expiry or revocation and keeps one at exactly 4 days, on a faked clock.
- [ ] `cli/db/purge.ts` prints the session purge's count.
