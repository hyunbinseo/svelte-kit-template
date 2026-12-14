# 06 Commands

**Goal**: Every write runs in a command ([CQRS](https://martinfowler.com/bliki/CQRS.html)): a plain function that guards and writes in one transaction.

## Rules

### Transactions

1. `db.transaction` requires `behavior: 'immediate'`, and its `tx` can write. Not `deferred`: reading then writing can fail with `SQLITE_BUSY_SNAPSHOT`, which the busy timeout ([05](./05-database.md) rule 9) doesn't retry. 07 Queries adds a read-only `deferred`.
2. A callback that returns a promise is a type error, since `node:sqlite` is sync and an async callback would commit at its first `await`. Casts and callbacks typed `any` or `unknown` get past it; accepted.
3. A `tx` has no `transaction`, so no savepoints.
4. `DrizzleDb` and `DrizzleTx` apply rules 1–3 to Drizzle's client and `tx` types, generic over the schema so every database's client shares them. `AppDb` and `AppTx` are them for the app schema (05 rule 10). `createAppDb` casts Drizzle's client to `AppDb`, unchecked at runtime; accepted.
5. Database code is sync, so any query or command can run in a transaction (rule 2): statements end in `.run()`, `.all()`, or `.get()`. Lint bans `await` under `src/db/` and in `cli/db/`'s `commands.ts` files; `DrizzleDb` can't, since every chained builder is awaitable. CLI scripts in `cli/db/` may await.

### Shape

```ts
closeUser(db: AppDb, input: {
	userId: UserSelect['id'];
	closedBy: UserSelect['closedBy'];
	closedReason: NonNullable<UserSelect['closedReason']>;
})
```

6. A command takes `db: AppDb` first, then one object, so keys can't be swapped by position.
7. It calls `db.transaction` once and returns its result. Lint bans calling any `transaction` method outside command files and tests, matched by name, so an aliased client is caught. Bracket access and destructuring get past it; accepted. An unrelated `transaction` method (e.g. IndexedDB's) takes an inline disable.
8. Keys stay flat, not nested per table (`{ user: { id } }`), since a value written to several tables (rule 24) belongs to no one table.
9. A key is its column's name, prefixed with its table's for `id` (`userId`) and for a name two tables share with different values (`organizationName`, `teamName`).
10. Each key's type is its column's `Select` type, not `Insert`, whose nullable columns are optional, so a forgotten key would skip the column instead of writing `null`. A nullable column the command must set uses `NonNullable<…>`; a narrower value uses its own type.
11. Values the command derives (the clock, a cascade's actor and reason, foreign keys it reads) aren't passed in.
12. A command names one intent (`closeUser`, `grantRole`); a catch-all `updateUser` would mix several intents' guards.
13. Commands import neither `$app/*` nor any database's `client.ts`, so `cli/` and tests can call them ([02](./02-cli-separation.md)). Lint enforces it in command files.

### Placement

14. A command lives in its prefix folder's `commands.ts` (05 rule 3): under `cli/db/` while only CLI scripts call it, so SvelteKit can't import it, and under `src/db/` once SvelteKit needs it.

### Time

15. A command reads the clock once, inside its transaction, and uses it for every timestamp it writes (05 rule 27) and every expiry it compares.
16. Tests fake the clock the command reads.

### Guards

17. Authorization (is the actor an admin?) stays in the caller, since commands also serve the CLI, where the actor is `null`.
18. A command's guards check every row it depends on, inside its transaction: the target (exists and is active), the actor (an active user or `null`), and the state (allows the change). A failed guard returns its code (rule 19): closing a user who is already closed returns `{ ok: false, error: 'user_not_found' }`.
19. A command declares its return type, `CommandResult<Values, ErrorCode>` in Rust's `Result<T, E>` order, since an inferred code widens to `string`: `{ ok: true, …values }`, or `{ ok: false, error }` naming the failed guard. Not a throw or a falsy return, so the caller picks the response (a form issue, a 404, a CLI message) without a second read, and a missed case can't become a 500.
20. On success it may return values it already has, which strict [CQS](https://martinfowler.com/bliki/CommandQuerySeparation.html) wouldn't, so the caller needn't query for them. Each is named as a key (rule 9): `{ ok: true, userId }`, never `id` or a whole row. `Values` is such an object or `void` (`CommandResult<void, 'user_not_found'>`); the type rejects anything else, and an `ok` or `error` key.
21. A failed guard writes nothing. A command whose failure must still write (a recorded login attempt) states it in a comment, and its test checks that write.

### Writes

22. An update to a soft-delete group has `[verb]At IS NULL` in its `WHERE` (05 rule 30), even after a guard checked it.
23. A delete across tables deletes children first (05 rule 25).
24. A cascade (closing a user revokes their roles) runs in the same transaction as the write that triggers it, with that write's clock and actor.

### Tests

25. Each command has tests next to it, on `createTestAppDb` (05 rule 38), covering success and each guard's code, with no row changed on a failed guard.
26. Tests seed inactive rows (soft-deleted, expired) beside active ones, and check that the command leaves them alone.

### Concurrency

27. Commands behave as if they ran one at a time: no other write lands between a guard's read and the writes that depend on it. On `node:sqlite`, rules 1 and 2 provide this.
28. A transaction callback does database work only; side effects (network, file, queue) run in the caller after `ok`, since a throwing callback rolls back its writes but not its side effects, and other drivers may retry a callback on a conflict. Not checked; accepted.
29. A guard on a rule that 05 rules 32–33 make a constraint still runs: the guard returns the code, and the constraint holds even if rule 27 doesn't.
30. Another driver keeps rules 27–29 and replaces rules 1, 2, and 5. An async one (libSQL/Turso, Postgres) also makes all database code and its callers async; accepted.

## Files

- `src/db/server/shared/drizzle.ts`: `DrizzleDb`, `DrizzleTx`.
- `src/db/server/shared/command.ts`: `CommandResult`.
- `src/db/server/app/drizzle.ts`: `AppDb` and `createAppDb` changed, `AppTx` added.

## Checks

- [ ] A transaction without `behavior`, with `exclusive`, or with an async callback fails `vpr check`, and a write method on its `tx` passes.
- [ ] `tx.transaction` fails `vpr check`.
- [ ] `await` under `src/db/` or in a `cli/db/` `commands.ts` fails lint, and passes in a `cli/db/` script.
- [ ] A `transaction` call outside a command file fails lint, on `db` and on an alias of it.
- [ ] A sample command with a guard returns the guard's code, writes nothing, and its result narrows on `ok` in a caller.
- [ ] `CommandResult` accepts `void` and an object of values, and rejects a primitive, an array, and an `ok` or `error` key.
- [ ] A `$app/*` or `#db/app/client.ts` import in a command file fails lint.
