# 05 Database

**Goal**: SvelteKit, CLI scripts, and tests open each SQLite database the same way, on a schema that changes only through migrations.

## Rules

### Layout

1. `app` is the only database here; code is written per database name, so [09 Audit Logging](./09-audit-logging.md) adds `audit` beside it.
2. Database code lives in `src/db/server/[database]/`, where SvelteKit rejects client imports ([server-only modules](https://svelte.dev/docs/kit/server-only-modules)), reached through `#db/*` (e.g. `#db/app/user/schema.ts`). Code shared by every database sits in `src/db/server/shared/`.
3. Inside a database folder, one folder per table name prefix (e.g. `user/` for `user`, `user_session`) holds that prefix's `schema.ts`, its test, and later its queries and commands.

### Files on Disk

4. A database's file is `[DATA_DIR]/[mode]/[database].db`, so modes never share one ([03](./03-environment.md) rule 3).
5. `DATA_DIR` is optional, private, and non-static, defaulting to `data` relative to the working directory, and `.gitignore` ignores `/data/`.
6. `prepareDatabasePath` takes `dataDir`, `mode`, and the database name as arguments, since `src/db/` can't read `$app/*` or `import.meta.env` under `cli/`'s config ([02](./02-cli-separation.md) rule 5): the SvelteKit client passes `import.meta.env.MODE`, parsed with `ModeSchema` so an unknown mode fails, and `cli/` passes `mode`.
7. In mode `production`, a relative `DATA_DIR` fails, since the database can't live inside a release directory ([04](./04-build-output.md) rule 7). So `vpr start` in a checkout needs an absolute `DATA_DIR` in `.env.production.local`, migrated with `MODE=production node cli/db/migrate.ts`; accepted.
8. The mode's directory is created owner-only (`700`). An existing one with other permissions fails, except on Windows.
9. While `building`, the SvelteKit client opens `:memory:`, so a build creates no files and prerendered pages can't read the database; accepted.

### Connections

10. Every connection comes from `openConnection`: a 5-second busy timeout, so concurrent processes wait instead of failing, and WAL for file databases. Foreign keys stay on. Lint bans value imports from `node:sqlite` elsewhere; type imports stay allowed.
11. Each database's client type is bound to its relations (`AppDb` to `appRelations`, rule 26), so it can't be passed to another database's code.
12. The SvelteKit client closes its connection on `sveltekit:shutdown`, except in dev, which doesn't emit it and would add a listener per module reload.
13. Query errors never hold bound values, in any field or message; SQL text stays. Drizzle omits them unless `paramsInErrors` is set ([drizzle-orm#5939](https://github.com/drizzle-team/drizzle-orm/issues/5939)). A test on a db from `createAppDb` fails when a prepare or run error's fully inspected output holds a bound value.

### Migrations

14. Migrations live in `drizzle/[database]/` and ship with the template, so a fresh clone or deployment works without generating.
15. Until the template's first release, a spec that changes the schema regenerates the single `init` migration instead of adding one.
16. `cli/db/drizzle-kit/[database].ts` is the drizzle-kit config for one database, reading env through `cli/lib/env.ts` (03 rule 20). `vpr db:generate` and `vpr db:studio` run it in mode `development`.
17. drizzle-kit loads `.env` into `process.env` first ([drizzle-kit v0.20.0](https://github.com/drizzle-team/drizzle-kit-mirror/releases/tag/v0.20.0)), outranking the other env files, so a variable its config uses (`DATA_DIR`) is never set in `.env`, as a `.env` comment states; accepted.
18. No `db:push`: the schema changes only through migrations.
19. `cli/db/migrate.ts` applies every database's migrations for its mode with Drizzle's migrator on an `openConnection` connection, so it waits out the server's writes. Not `drizzle-kit migrate`, whose connection options may differ. `vpr db:migrate:development` and `vpr db:migrate:preview` run it.
20. Starting the server never migrates. A production deploy migrates with rule 24's unit after `release:build` and before `release:activate`; neither script migrates.
21. The SvelteKit client fails on open when the database is behind the release's migrations in `drizzle/[database]/`, except while `building`. Ahead passes, so an older release starts (rule 27).
22. `hooks.server.ts` imports `#db/app/client.ts`, so a skipped migration fails the server's start, not a request. Dev loads hooks on its first request; accepted.

### Deployment

23. `deploy/app.service` sets an absolute `DATA_DIR`: a directory systemd creates for the service, outside the deploy root, shared by every release. Not the deploy root's `shared/`, so app state stays out of the deploy tree and systemd gives the directory the service's owner.
24. `deploy/app-migrate@.service` is a sample oneshot unit, instanced by SHA: it runs `cli/db/migrate.ts` with that release's `node`, from that release, with `MODE=production` and `app.service`'s `DATA_DIR` and state directory, so nothing is retyped.
25. Every sample unit that opens a database runs as `app.service`'s user with the same state directory, so the directory and files it creates (`-wal` and `-shm` included) stay openable by the server even before `app.service` starts.

### Relations

26. `appRelations` declares every table and its relations, and `createAppDb` passes it to Drizzle, so `db.query` reads related rows in one statement. Later specs add theirs.

### Compatibility

27. A migration keeps older releases working ([expand, then contract](https://martinfowler.com/bliki/ParallelChange.html)): it runs while the previous release still serves, and stays in place when an older release is activated (04 rule 11). Drizzle can't revert one, so undoing a migration is a new one. Not checked; accepted.

### Tables

28. `user` is the first table: `id` (a UUID, [06 Schema](./06-schema.md) rule 2) and `createdAt` (06 rule 7). Later specs add the columns they need.

### Tests

29. `createTestAppDb` opens an in-memory db and applies every `drizzle/app/` migration, as production does. It's disposable with `using`.

## Files

- `src/lib/env.ts`: `DbEnvSchema`.
- `src/env.ts`: `DATA_DIR` added.
- `src/hooks.server.ts`: imports `#db/app/client.ts`.
- `src/db/server/shared/database.ts`: `DatabaseName`, `prepareDatabasePath`.
- `src/db/server/shared/connection.ts`: `openConnection`.
- `src/db/server/app/user/schema.ts`: `userTable`, `UserInsert`, `UserSelect`.
- `src/db/server/app/relations.ts`: `appRelations`.
- `src/db/server/app/drizzle.ts`: `AppDb`, `createAppDb`.
- `src/db/server/app/client.ts`: `db`.
- `src/db/server/app/testing.ts`: `createTestAppDb`.
- `cli/lib/env.ts`: `dbEnv` added.
- `cli/db/drizzle-kit/app.ts`
- `cli/db/migrate.ts`
- `deploy/app.service`: `DATA_DIR` and state directory added.
- `deploy/app-migrate@.service`
- `drizzle/app/[timestamp]_init/`

## Checks

- [ ] Importing `#db/app/client.ts` from a client `.svelte` file fails `vpr build`.
- [ ] `vpr db:migrate:development` creates `data/development/app.db` in a `700` directory, and `vpr dev` reads it.
- [ ] Opening a database fails on an existing `755` mode directory.
- [ ] The production server and `app-migrate@[sha]` fail with a relative `DATA_DIR`.
- [ ] After `vpr db:migrate:preview`, `vpr preview` opens `data/preview/app.db`.
- [ ] `vpr build` creates no `data/`.
- [ ] After a request to the built server, SIGTERM closes its connection (by hand: the listener runs).
- [ ] `vpr db:migrate:development` succeeds while another connection holds a write lock for under 5 seconds.
- [ ] A `node:sqlite` value import outside `connection.ts` fails lint; a type import passes.
- [ ] The rule 13 test fails with `paramsInErrors` set in `createAppDb`.
- [ ] `db.query.user` reads a `user`.
- [ ] `vpr db:generate` on an unchanged schema generates nothing.
- [ ] With `deploy/app.service`, the server opens its database under the service's state directory.
- [ ] With a pending migration, `vpr dev` fails on its first request and the production server on start, even for a route that doesn't read the database; after migrating, both serve, and an extra applied migration still starts.
- [ ] `app-migrate@[sha]` migrates that database from a built, unactivated release, while the server keeps serving the previous one.
- [ ] On a fresh state directory, the database files `app-migrate@[sha]` creates are owned by `app.service`'s user, and the server opens them.
- [ ] The production server built with an unknown mode fails on start.
