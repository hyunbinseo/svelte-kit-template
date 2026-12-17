# 13 App Shell

**Goal**: The root layout syncs the session across tabs and shows offline and new-version toasts; controls share one look, and forms can opt into a shared layout.

## Rules

### Layout

1. Every page renders inside the root layout's container, which fills at least the small viewport height (`svh`) and holds the background layer (rule 3). Each page's `<main>` fills the rest and centers its card, so a header doesn't push the page past the screen.
2. Pages scroll on the body, not inside a container, which would escape `layout.css`'s `body:has(dialog:modal)` lock under an open modal. The scrollbar's gutter is kept only while the lock is on, so the layout doesn't shift. `layout.css`'s `page-*` utilities change to match.
3. The background is a fixed layer sized to the large viewport height (`lvh`), so an image doesn't rescale as mobile browser bars move.
4. `src/app.html` adds only the browser check and a `<noscript>` warning to the scaffold. Layout classes stay out of it.

### Head

5. Each page's `<title>` is `[page] - [SITE_NAME]`; home's is `SITE_NAME` alone.
6. The root layout renders the only robots tag, since crawlers take the most restrictive of several: `noindex, nofollow`, unless a page's `load` returns `robots` (typed in `App.PageData`).
7. Fonts aren't preloaded, since the variable font is large; they load with `font-display: swap`.

### Copy

8. UI copy is Korean, inline in the page or module that shows it, or in `src/lib/auth/errors.ts` ([12](./12-login-and-onboarding.md) rule 29), `src/hooks.ts` (rule 9), or `src/app.html`. Hangul appears nowhere else in `src/` (not in identifiers, logs, or stored values), so one search finds every string to translate.
9. Valibot's messages are Korean, set once in `src/hooks.ts`, which runs on the server and the client: one generic global message, plus specific messages for the actions forms use (e.g. `email`). They hold no input value, and [03](./03-environment.md) rule 13's test also runs with them set. No schema passes its own message, so `AGENTS.md`'s default-message rule holds. Not `@valibot/i18n`, a new dependency whose messages echo the input.
10. `AGENTS.md` lists what switching the UI language touches: the copy in each place rule 8 names, `lang` in `src/app.html`, and Valibot's messages.

### Error Page

11. The error page's title comes from the status: one each for 400, 401, 403, and 404, one for other 4xx, and one for 5xx, since SvelteKit's own messages are English ([sveltejs/kit#11633](https://github.com/sveltejs/kit/issues/11633)). So an `error()` message is never shown; a page that must explain a failure renders it instead of throwing.
12. Every status links home. A 401 adds a login link carrying the current path and query as `returnTo` (12 rule 19). A 5xx adds a form posting to `/clear-site-data`.
13. `POST /clear-site-data` logs out as `logout` does ([11](./11-sessions.md) rule 15), best-effort, since a 5xx often comes from the database: `handle` skips its session check for this path, the endpoint checks the cookie itself, and if checking or revoking throws, it reports the error and goes on. Then it deletes the cookie and redirects (`303`) home with `Clear-Site-Data: "cache", "cookies", "storage"`, dropping client state that keeps failing. As a `POST`, it's covered by SvelteKit's CSRF check.

### Pages

14. Home is prerendered as logged out, so hooks don't run for it. On mount, it calls `getSessionUserId` (the session's user ID, or `null`), and with a session its one button switches from login to `/account` in place, so nothing shifts.
15. Pages for onboarded users sit in the `(user)` group, `/account` included. Its layout reads `getCurrentUser`, which guards with `requireOnboarded` (12 rule 24), and its header shows the user's name, linking to `/account`, and the logout form.
16. A layout's guard protects neither its pages' `load`s, which run alongside it, nor their remote functions, which SvelteKit calls directly. Each `load` and remote function in `(user)` guards itself.
17. Links use `resolve()` with a pathname (`resolve('account')`), and a route ID only when a parameter needs filling, since a route ID carries groups like `/(user)/account` ([sveltejs/kit#14529](https://github.com/sveltejs/kit/issues/14529)).

### Tabs

18. After `logout` (11 rule 15) or a login (12) succeeds, the tab posts `null` on a `session` `BroadcastChannel`. The message carries no data, since each tab re-reads the session itself (rule 19).
19. When a `session` message arrives, the tab becomes visible, or the page is restored from the back/forward cache, the root layout re-reads `getSessionUserId` (rule 14) and reloads if it changed, dropping client state (e.g. the Sentry user ID, [14](./14-observability.md) rule 9). A failed read changes nothing, so going offline isn't a logout.

### Toasts

20. The root layout has one toast stack, with `role="status"`: an offline toast while the browser is offline, and a new-version toast with a reload button once `updated.current` is set.
21. Once a new version is detected, a client navigation becomes a full load, since the old client would call the new server's remote functions ([04](./04-build-output.md) rule 13 keeps only its chunks working). Until a reload, the old page's remote calls may fail; accepted.

### Forms

22. Every control takes the [`@tailwindcss/forms` demo](https://tailwindcss-forms.vercel.app/)'s Simple look, overriding only what the plugin styles: corners, border color, shadow, focus ring, and checked color.
23. Invalid styling follows user interaction (`:user-invalid`) or the remote form (`aria-invalid`), not `:invalid`, which marks untouched required fields on load.
24. Field layout (labels, gaps, full-width controls) is opt-in through a `fields` class, like Typography's [`prose`](https://github.com/tailwindlabs/tailwindcss-typography). 12's forms use it.
25. The look and `fields` sit in `@layer base` and `@layer components`, so a utility on a control still overrides them.
26. A field is a `<label>` holding its text and control, followed by its issues, one `<p>` each. `AGENTS.md` shows the markup.

### Tests

27. E2E tests cover titles, the default robots tag and a page's override, the error page for 404, 401 (the login link's `returnTo`), and 5xx, `/clear-site-data`, both toasts (offline through the browser context; a new version by fulfilling `_app/version.json`), the home button for both states, the `(user)` header, and tabs following a session change (two pages in one browser context).

## Files

- `src/app.html`: `<noscript>` added.
- `src/app.d.ts`: `App.PageData['robots']`.
- `src/hooks.ts`
- `src/routes/+layout.svelte`
- `src/routes/+error.svelte`
- `src/routes/+page.svelte`, `src/routes/+page.ts`
- `src/routes/remote.ts`: `getSessionUserId`.
- `src/routes/(user)/+layout.svelte`
- `src/routes/(user)/remote.ts`: `getCurrentUser`.
- `src/routes/(user)/account/`: moved from `src/routes/account/`.
- `src/routes/clear-site-data/+server.ts`
- `src/routes/layout.css`: `page-*` utilities changed; the control look and `fields` added.
- `src/lib/auth/channel.ts`: `sessionChannel`.
- `AGENTS.md`: the UI language list; the default-message rule names `src/hooks.ts`; the markup `fields` styles.
- `tests/app-shell.e2e.ts`

## Checks

- [ ] Each page's title follows rule 5, and the default robots tag is `noindex, nofollow`; a sample page's `robots` replaces it.
- [ ] A 404, a 401 (with `returnTo`), and a 5xx (with a sample route) render their Korean titles and links.
- [ ] `/clear-site-data` logs out and responds with the header; a cross-site `POST` is rejected. With the session query or revoking made to throw, it still sends the header, deletes the cookie, and redirects.
- [ ] After logout in one tab, another tab on `/account` shows the 401 page without being focused; after a login as another user, it shows that user. The tab that logged out or in doesn't reload.
- [ ] A tab shown after its session was revoked by a command reloads into the 401 page; shown while offline, it stays.
- [ ] Offline and new-version toasts appear, and a navigation after a new version is a full load.
- [ ] Home is prerendered and switches its button for a session.
- [ ] A remote function and a sample `+page.server.ts` `load` in `(user)` without their own guard leak to a request without a session; with their guard, they return a `401`.
- [ ] A form's Valibot issue shows a Korean message holding no input value.
- [ ] A control outside `fields` has the Simple look without the field layout; a utility on a control overrides both.
- [ ] An empty required control isn't marked invalid on load, only after the user leaves it empty.
- [ ] 03 rule 13's test passes with `src/hooks.ts`'s messages set, and fails when one echoes the input.
- [ ] Under an open modal `<dialog>`, the page doesn't scroll or shift (by hand, at mobile and desktop widths).
- [ ] The background doesn't rescale as mobile browser bars move (by hand).
- [ ] With JS disabled, the `<noscript>` warning shows.
