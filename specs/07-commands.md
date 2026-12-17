# 07 Commands

**Goal**: Every write runs in a command ([CQRS](https://martinfowler.com/bliki/CQRS.html)): a plain function that guards and writes in one transaction.

## Rules

### Transactions

1. `db.transaction` requires `behavior: 'immediate'`, and its `tx` can write. Not `deferred`: reading then writing can fail with `SQLITE_BUSY_SNAPSHOT`, which the busy timeout ([05](./05-database.md) rule 10) doesn't retry. [08 Queries](./08-queries.md) adds a read-only `deferred`.
2. A callback that returns a promise is a type error, since `node:sqlite` is sync and an async callback would commit at its first `await`. Casts and callbacks typed `any` or `unknown` get past it; accepted.
3. A `tx` has no `transaction`, so no savepoints.
4. `DrizzleDb` and `DrizzleTx` apply rules 1–3 to Drizzle's client and `tx` types, generic over the relations so every database's client shares them. `AppDb` and `AppTx` bind them to `appRelations` (05 rule 11). `createAppDb` casts Drizzle's client to `AppDb`, unchecked at runtime; accepted.
5. Database code is sync, so any query or command can run in a transaction (rule 2): statements end in `.run()`, `.all()`, `.get()`, or a relational query's `.sync()`. Lint bans `await` under `src/db/` and in `cli/db/`'s `commands.ts` files; the types can't, since every chained builder is awaitable. CLI scripts in `cli/db/` may await.

### Shape

```ts
closeAnyAccount(db: AppDb, input: {
	userId: UserSelect['id'];
	closedBy: SessionUserId | null;
	closedReason: NonNullable<UserSelect['closedReason']>;
})
```

6. A command takes `db: AppDb` first, then one object, so keys can't be swapped by position.
7. It calls `db.transaction` once and returns its result. Lint bans calling any `transaction` method outside command files and tests, matched by name, so an aliased client is caught. Bracket access and destructuring get past it; accepted. An unrelated `transaction` method (e.g. IndexedDB's) takes an inline disable.
8. Keys stay flat, not nested per table (`{ user: { id } }`), since a value written to several tables (rule 33) belongs to no one table.
9. A key is its column's name, prefixed with its table's for `id` (`userId`) and for a name two tables share with different values (`organizationName`, `teamName`).
10. Each key's type is its column's `Select` type, not `Insert`, whose nullable columns are optional, so a forgotten key would skip the column instead of writing `null`. A nullable column the command must set uses `NonNullable<…>`; a narrower value uses its own type.
11. Values the command derives (the clock, `deletedBy` from a checked `actorId`, a cascade's actor and reason, foreign keys it reads) aren't passed in.
12. Commands import neither `$app/*` nor any database's `client.ts`, so `cli/` and tests can call them ([02](./02-cli-separation.md)). Lint enforces it in command files.

### Placement

13. A command lives in its prefix folder's `commands.ts` (05 rule 3): under `cli/db/` while only CLI scripts call it, so SvelteKit can't import it, and under `src/db/` once SvelteKit needs it.

### Time

14. A command reads the clock once, inside its transaction, and uses it for every timestamp it writes ([06](./06-schema.md) rule 7) and every expiry it compares.
15. Tests fake the clock the command reads.

### Actors

The command checks that `actorId` is:

- `deleteCommentAsAuthor`: the comment's author
- `deleteCommentAsPostAuthor`: the post's author, even on a locked comment
- `archiveProjectAsTeamOwner`: an owner of the project's team

The caller checks the role, and the command records the actor without comparing it with the row:

- `deleteAnyComment`: `deletedBy`
- `publishNotice`: `publishedBy`

A remote function calls `deleteCommentAsAuthor` with the session's user:

```ts
deleteCommentAsAuthor(db, {
	commentId, // from the form
	actorId: session.userId,
	deletedReason: 'user_requested',
});
```

16. Role checks (is the actor an admin?) stay in the caller, since commands also serve the CLI, where the actor is `null`. A caller that forgets one isn't caught; accepted. A membership in the row's team or organization is row access (rule 17), not a role check.
17. Row access (is this comment the actor's?) is a guard when the row's ID comes from user input (a form, a URL), so a caller can't forget it, except in an `Any` command (rule 23). The guard compares the actor with the row's column, read in the transaction; a membership (`AsTeamOwner`) is looked up instead.
18. The guarded actor is passed as `actorId`, not a column's name (rule 9): `authorId` would claim what the guard checks, and `deletedBy` is only recorded.
19. An `actorId` is a `SessionUserId`, a branded `user.id` that only a checked session yields ([11](./11-sessions.md) rule 9), so an ID from input is a type error. A recorded actor (`deletedBy`) is a `SessionUserId | null`. A cast gets past it; accepted.

### Naming

20. A command names one intent (`closeOwnAccount`, `grantRole`); a catch-all `updateUser` would mix several intents' guards.
21. A command's name says whose rows it takes when that isn't obvious, with `As` plus the actor's relationship to the row: a column's (`authorId` → `AsAuthor`), or a membership (`AsTeamOwner`). Not a role (`AsAdmin`), or a participle, which reads as the row's state (`closeAssignedTicket`).
22. `Own` replaces `As` where only one relationship is possible (`closeOwnAccount`).
23. `Any` marks a command that takes a row by an ID from user input without rule 17's guard, where an `As` or `Own` command could take the same row (`deleteAnyComment`). Not where none could (`grantRole`, `publishNotice`).
24. Relationships whose commands would differ only in rule 17's guard share one, named for what they have in common (`closeTicketAsParticipant` for its reporter and assignee); otherwise each gets its own.

### Guards

`deleteCommentAsAuthor` guards with:

```ts
const comment = tx.query.comment
	.findFirst({
		columns: { authorId: true, lockedAt: true },
		where: { id: commentId, deletedAt: { isNull: true } },
		with: { activeAuthor: { columns: { id: true } } },
	})
	.sync();

if (!comment || comment.authorId !== actorId) return { ok: false, error: 'comment_not_found' };
if (!comment.activeAuthor) return { ok: false, error: 'actor_not_found' };
if (comment.lockedAt) return { ok: false, error: 'comment_locked' };
```

25. A command's guards check every row it depends on, inside its transaction: the target (exists and is active), the actor (an active user or `null`), and the state (allows the change). An actor related to the target is checked in the target's query (`activeAuthor`, 06 rule 18), any other in its own.
26. A missing, inactive, or inaccessible (rule 17) target returns one code, `[table]_not_found`, before any other guard's, so only someone with access learns the row's state, or that it exists. Each later guard returns its own code.
27. A failed guard writes nothing. A command whose failure must still write (a recorded login attempt) states it in a comment, and its test checks that write.
28. A rule the database enforces (a unique index or `CHECK`, 06 rules 12–13) still gets a guard: the guard returns a code, and the constraint catches what the guard misses.

### Results

29. A command returns `CommandResult<Values, ErrorCode>`, in Rust's `Result<T, E>` order: `{ ok: true, …values }`, or `{ ok: false, error }` naming the failed guard. Not a throw or a falsy return, so the caller picks the response (a form issue, a 404, a CLI message) without a second read, and a missed case can't become a 500.
30. A command's return type is declared, since an inferred code widens to `string`. Lint requires a declared return type in command files, but not that it's `CommandResult`; accepted.
31. On success a command may return values it already has, which strict [CQS](https://martinfowler.com/bliki/CommandQuerySeparation.html) wouldn't, so the caller needn't query for them. Each is named as a key (rule 9): `{ ok: true, userId }`, never `id` or a whole row. `Values` is such an object or `void` (`CommandResult<void, 'user_not_found'>`); the type rejects anything else, and an `ok` or `error` key.

### Writes

32. A delete across tables deletes children first (06 rule 6).
33. A cascade (closing a user revokes their roles) runs in the same transaction as the write that triggers it, with that write's clock and actor.

### Tests

34. Each command has tests next to it, on `createTestAppDb` (05 rule 29), covering success and each guard's code, with no row changed on a failed guard.
35. Tests seed inactive rows (soft-deleted, expired) beside active ones, plus inaccessible ones where row access is a guard (rule 17), one of them related to the actor in another way (for `AsPostAuthor`, the actor's comment on someone else's post), and check that the command leaves them alone.

### Concurrency

36. Commands are serializable: no other write lands between a guard's read and the writes that depend on it. On `node:sqlite`, rules 1 and 2 provide this.
37. Side effects (network, file, queue) run in the caller after `ok`, not in the transaction callback, since a rollback can't undo them and another driver's retry would repeat them. Not checked; accepted.
38. Switching the driver or database means reviewing every related spec.

## Files

- `src/db/server/shared/drizzle.ts`: `DrizzleDb`, `DrizzleTx`.
- `src/db/server/shared/command.ts`: `CommandResult`.
- `src/db/server/app/drizzle.ts`: `AppDb` and `createAppDb` changed, `AppTx` added.
- `src/db/server/app/user/schema.ts`: `SessionUserId` added.

## Checks

- [ ] A transaction without `behavior`, with `exclusive`, or with an async callback fails `vpr check`, and a write method on its `tx` passes.
- [ ] `tx.transaction` fails `vpr check`.
- [ ] `await` under `src/db/` or in a `cli/db/` `commands.ts` fails lint, and passes in a `cli/db/` script.
- [ ] A `transaction` call outside a command file fails lint, on `db` and on an alias of it.
- [ ] A sample command with a guard returns the guard's code, writes nothing, and its result narrows on `ok` in a caller.
- [ ] A sample `As` command returns the same code for a missing, a soft-deleted, and another user's row.
- [ ] A `string` as an `As` command's `actorId`, or as an `Any` command's recorded actor, fails `vpr check`.
- [ ] A command without a declared return type fails lint.
- [ ] `CommandResult` accepts `void` and an object of values, and rejects a primitive, an array, and an `ok` or `error` key.
- [ ] A `$app/*` or `#db/app/client.ts` import in a command file fails lint.
