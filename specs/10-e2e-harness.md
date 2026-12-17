# 10 E2E Harness

**Goal**: Playwright tests run in parallel against the built server, on a fresh database. They never find elements by UI copy.

## Rules

### Server

1. `vpr test:e2e` runs Playwright with `MODE=e2e` ([03](./03-environment.md) rule 19). `playwright.config.ts` imports `cli/lib/env.ts`, as tool configs do (03 rule 20).
2. Playwright's `webServer` runs `vpr db:reset:e2e` (reset, then migrate), `vpr build:e2e`, and `vpr start:e2e`, which starts the built server as `vpr start` does, with mode `e2e`'s env files in place of production's (03 rule 23). Not `vpr dev` or `vpr preview`, so tests run the server production runs, its startup migration check included ([05](./05-database.md) rules 21–22). The reset isn't in `globalSetup`, which Playwright runs after starting the server.
3. In mode `e2e`, `vite.config.ts` sets `paths.origin` to the e2e server's `http://localhost` URL, since adapter-node defaults to `https` and would reject plain-HTTP form POSTs and remote calls.
4. The server inherits the variables `cli/lib/env.ts` loaded into Playwright's process, so its own env-file flags add nothing: both read mode `e2e`'s files.
5. The e2e build replaces a local `vpr build`'s output; accepted.
6. A server already listening on the e2e port is never reused, since it may hold another run's database or build; the run fails before resetting.
7. `cli/db/reset-e2e.ts` deletes mode `e2e`'s data directory, resolved as `prepareDatabasePath` resolves it (05 rule 6). In any other mode, it fails as an expected failure ([02](./02-cli-separation.md) rule 14) and deletes nothing, so no script can delete another mode's data.
8. Data stays after a run, for inspection, until the next reset.
9. Playwright's output directories are gitignored.

### Fixtures

10. `tests/fixtures.ts` exports `test`, extending Playwright's with worker-scoped `db` and `auditDb`, opened through `openDbs` ([09](./09-audit-logging.md) rule 14) on the server's database files and closed at worker teardown.
11. Seeds are logged as CLI writes are (09 rule 18), with `tests/fixtures.ts` as their `pathname`, since a worker's script path is Playwright's. Only the fixtures pass `openDbs` a `pathname`.
12. Lint bans importing `test` and `expect` from `@playwright/test` outside `tests/fixtures.ts`, which re-exports `expect`. Type imports and `defineConfig` stay allowed.
13. The fixtures' connections and the server's write the same files concurrently, relying on WAL and the busy timeout (05 rule 10).

### Layout

14. E2E tests are `tests/**/*.e2e.ts`, not next to a file ([01](./01-conventions.md) rule 3), since they test the app. `tests/` holds only E2E code.
15. Every subpath into `tests/` starts with `#tests/`. Lint bans `#tests/*` under `src/` and `cli/`.
16. `tests/tsconfig.json` extends `cli/tsconfig.json`, adding only the DOM lib for `page.evaluate` callbacks. `vpr check` type-checks `tests/` and `playwright.config.ts` with it, and the root config excludes both, so tests reach `src/` only through CLI-safe modules (02 rule 5). In editors, `playwright.config.ts` falls into an inferred project; accepted.
17. Vitest doesn't collect `*.e2e.ts`.

### Writing Tests

18. Tests run in parallel, within a file too. Each test seeds its own rows with unique values (`randomUUID`) and asserts only on rows it seeded or its own requests created, never on table counts.
19. A test that depends on state it can't key to itself (e.g. no users yet) runs in the `serial` project: one worker, in file order, before the parallel project, which depends on it. Each serial test tolerates what earlier ones leave. A later spec that adds global state (e.g. a per-IP limit) keys it so tests can isolate it, or tests it in the `serial` project.
20. Seed helpers live in each database's `testing.ts` (05 rule 29), shared with unit tests. A seed helper inserts rows directly, with timestamps as arguments, so a test seeds an expired or revoked row without faking the server's clock. [07](./07-commands.md) rule 7's lint treats `testing.ts` as a test file.
21. E2E files write only through seed helpers: lint bans `transaction` in `*.e2e.ts`. Reads stay allowed, to assert on rows.
22. Elements are found by role, attribute, or seeded value, never by UI copy, so a copy change fails one assertion, not every test that passes through it. Lint bans a string, template, or regex literal as the text a locator matches: the argument of `getByText`, `getByLabel`, `getByPlaceholder`, `getByTitle`, and `getByAltText`, `getByRole`'s `name`, and `filter`'s `hasText` and `hasNotText`. UI copy appears only in assertions (`toHaveTitle`, `toHaveText`). A named constant or a `locator('text=…')` gets past it; accepted.
23. `forbidOnly` is always on, so a committed `test.only` fails the run instead of passing a subset.
24. E2E covers what needs a browser or the built server: cookies, redirects, hooks, and pages. Logic with no such need is unit-tested.
25. Chromium is the only browser.
26. From this spec on, `vpr test:e2e` is a global check.

## Files

- `tests/tsconfig.json`
- `tests/fixtures.ts`: `test`, `expect`.
- `tests/home.e2e.ts`: the home page responds `200`.
- `cli/db/reset-e2e.ts`
- `cli/db/client.ts`: `openDbs` takes an optional `pathname`.
- `playwright.config.ts`
- `vite.config.ts`: `paths.origin` in mode `e2e`.

## Checks

- [ ] `vpr test:e2e` builds in mode `e2e`, starts the built server on a fresh e2e data directory, and passes. The data is still there afterwards.
- [ ] `vpr test:e2e` fails while another process listens on the e2e port, and the e2e data is unchanged.
- [ ] With a pending migration that `db:reset:e2e` doesn't apply, the server fails to start.
- [ ] `vpr db:reset:e2e` deletes and recreates the e2e data and leaves `data/development/` intact. `MODE=development node cli/db/reset-e2e.ts` fails without a stack and deletes nothing.
- [ ] A row seeded through `db` is read by a sample remote query, a sample form POST passes SvelteKit's CSRF check, and an entry the server stored is read through `auditDb`. A seed's entry has `tests/fixtures.ts` as its `pathname`.
- [ ] A sample `serial` test sees no `user` rows.
- [ ] A `test.only` fails the run.
- [ ] Importing `test` from `@playwright/test` in a `*.e2e.ts` file fails lint.
- [ ] A `transaction` call passes lint in `testing.ts` and fails in a `*.e2e.ts` file.
- [ ] A `#tests/*` import under `src/` or `cli/` fails lint.
- [ ] An `$app/*` or `#db/app/client.ts` import in a test fails `vpr check`.
- [ ] `getByText('로그인')`, `getByRole('button', { name: /로그인/ })`, and `filter({ hasText: '로그인' })` fail lint; `getByText(contact)` and `toHaveTitle('…')` pass.
- [ ] `vpr test` collects no `*.e2e.ts` file.
