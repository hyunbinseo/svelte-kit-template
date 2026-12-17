# 08 Queries

**Goal**: SvelteKit server modules read through queries ([CQRS](https://martinfowler.com/bliki/CQRS.html)), so they hold no SQL.

## Rules

### Boundary

1. Modules in `src/` outside `src/db/` (remote files, `+server`, `+page.server`, `+layout.server`, `hooks.server`, `src/lib/server`), except a route's `queries.ts` (rule 13), don't build SQL, so they read as what they do, not how they query. Lint bans their value imports of `drizzle-orm` (and its subpaths) and `schema.ts`, and any property access on `db`. Passing `db` to a query or command, and type imports for key types ([07](./07-commands.md) rule 10), stay allowed. The `db` ban matches by name, so an alias or destructuring gets past it; accepted.
2. `db.transaction` also takes `behavior: 'deferred'` (07 rule 1), whose `tx` only reads. That `tx` and `DrizzleDb` have no `insert`, `update`, `delete`, `run`, or `with` (its builder can write), so only an immediate `tx`, opened only in commands and tests (07 rule 7), can write. Raw SQL through `all`, `get`, or `values` gets past them; accepted. Without `with`, a query can't use a CTE; accepted.
3. Commands and CLI scripts may build SQL: a command's SQL sits beside its guards.
4. Lint bans `sql.raw` and `inlineParams` everywhere, so values stay bound and out of error text ([05](./05-database.md) rule 13). Identifiers use `sql.identifier`; `sql.raw` on a constant takes an inline disable.
5. An enum's `as const` array ([06](./06-schema.md) rule 11) lives outside `src/db/server/`, since the UI and remote files' Valibot schemas import it too; `schema.ts` imports it from there.

### Queries

6. A query only reads. Every write is a command.
7. A query takes `db: AppDbOrTx` (`AppDb`, `AppTx`, or `AppReadTx`) first, then one object keyed as commands are (07 rules 8–10): `findActiveUser(db, { userId })`. A query with no keys takes `db` alone. A command may call it with its `tx`.
8. Writes may land between a query's statements, unless a command calls it with its `tx`. A query whose reads must share one snapshot (a list and its count) takes `db: AppDb` and opens one deferred transaction, since a `tx` has no `transaction` (07 rule 3). Under WAL, it doesn't block commands. Lint allows `transaction` calls in query files, as 07 rule 7 does in command files, but bans `immediate` there, and bans `deferred` in command files (07 rule 1).
9. A query reads no clock: the caller passes `now` (07 rule 14).
10. A query states its expiry filter inline, and its soft-delete filter inline or through a relation named for it (06 rule 18), since Drizzle has no global scopes. Its name says the state it narrows to (`findActiveUser`), and, when it filters by row access (rule 11), whose rows, with `As` or `Own` (07 rules 21–22). Never `Any`, which reads as "find any one".
11. Row access (is this draft the viewer's?) is a filter in the query, not a check after it: `findDraftPostAsAuthor(db, { postId, actorId })` takes a `SessionUserId` (07 rule 19) and returns `undefined` for a missing, published, or another user's post alike. So a missed check can't leak the row, and one 404 for all three reveals no IDs.
12. A query selects the columns its callers need, never a whole row, so a secret or personal column can't reach the browser unnoticed. A relational query sets `columns` at every level. In query files, lint bans `select()` and `selectDistinct()` without arguments, `findFirst` and `findMany` without a top-level `columns`, and `false` in `columns`, which alone selects every other column. Nested levels and a whole table as a field (`select({ post: postTable })`) aren't checked; accepted. Unlike command keys (07 rule 8), results may nest by table: `{ id, author: { id, name } }`.
13. A query lives in the `queries.ts` of its `from` table's prefix folder (05 rule 3), unless only one route folder (subfolders included) calls it: then it lives in that folder's `queries.ts`, and moves to the prefix folder once anything else calls it. Query files follow 07 rule 12, its lint ban included, so a command can call them from the CLI.
14. Each query has tests next to it, on `createTestAppDb`, seeding inactive rows beside active ones, and rows the access filter excludes (rule 11).

## Files

- `src/db/server/shared/drizzle.ts`: `DrizzleDb` changed, `DrizzleDbOrTx` added.
- `src/db/server/app/drizzle.ts`: `AppDbOrTx` and `AppReadTx` added.

## Checks

- [ ] A value import of `drizzle-orm` or a `schema.ts`, and `db.select`, fail lint in a remote file, a `+page.server.ts`, `hooks.server.ts`, and a `src/lib/server` module; a type import and `findX(db, …)` pass.
- [ ] `db.select` passes lint in a `queries.ts` under `src/routes/`.
- [ ] `db.insert`, `db.update`, `db.delete`, and `db.run` fail `vpr check`, on `db` and a deferred `tx`; the same calls on an immediate `tx` pass.
- [ ] A sample query accepts `db`, an immediate `tx`, and a deferred `tx`, and `db.insert` inside it fails `vpr check`.
- [ ] In a query file, a deferred transaction passes lint and an immediate one fails; in a command file, a deferred one fails.
- [ ] In a query file, `select()`, `selectDistinct()`, and `findFirst` or `findMany` without `columns` or with `false` in it fail lint; with the columns they need, they pass.
- [ ] `sql.raw` and `inlineParams` fail lint.
- [ ] A `$app/*` or `#db/app/client.ts` import in a query file fails lint.
