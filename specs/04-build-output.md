# 04 Build Output

**Goal**: Production runs releases ([build, release, run](https://12factor.net/build-release-run)): immutable builds of one commit, each with its own Node.js, switched by activating a SHA.

## Rules

### Build

1. Builds keep Kit's default `version.name`, except a release build's, which is its SHA: `release:build` sets an env var that `vite.config.ts` parses with `BuildEnvSchema` ([03](./03-environment.md) rules 13 and 19). It isn't app env, so `src/env.ts` doesn't declare it.

### Release

2. A release is `[deploy root]/releases/[sha]/`: that commit's tree, exported with `git archive`, as [Capistrano](https://capistranorb.com/documentation/getting-started/structure/) does. It holds no `.git`, so it doesn't depend on the checkout. The deploy root is an argument, and `release:build` fails if it's the checkout or inside it. Submodules and LFS files aren't exported; accepted.
3. `vpr release:build [deploy root]` fails on a dirty tree (untracked files included) or a complete release (rule 6). Otherwise it installs with a frozen lockfile, builds, and prints the SHA as the only line on stdout; child output goes to stderr.
4. Before building, `release:build` links the release's `.env.production.local` to `[deploy root]/shared/.env.production.local` by a relative path, whether or not it exists yet, so a changed secret applies on restart (03 rule 21). The other env files are committed or absent from a release. An older release, once activated, reads the current secrets, so secret names change only by adding; accepted. A changed `static` value still needs a rebuild; accepted.
5. The release holds a copy of the Node.js that ran `release:build` (`process.execPath`) at `releases/[sha]/node`, and production runs it. It runs only on hosts with the builder's OS and CPU architecture; accepted.
6. Node.js is copied last, to a temporary name renamed into place, so its presence marks a complete release. `release:build` removes an incomplete release before building, so a retry starts clean.
7. The server runs from the release directory with the release's `node`, loading env files as 03 rule 20 states.

### Activation

8. `vpr release:activate [deploy root] [sha]` fails unless the release is complete. It renames a new `current` link over the old one, so `current` always exists. Links point relative to the deploy root. To activate an older release, activate `previous`'s SHA, or build and activate an older commit. Concurrent activations may race; accepted.
9. Activation also points `previous` at the release `current` pointed to, renamed into place the same way. Re-activating the current release leaves `previous` unchanged.
10. When `previous` changes, activation removes the release it pointed to, unless it's the new `current`, so only `current` and `previous` remain of activated releases; never-activated builds stay. A server still running the removed release breaks; accepted, since the operator restarts after each activation (rule 13).
11. Requests for `/_app/immutable/*` are served from `current`, falling back to `previous`, so pages of the replaced build still load their chunks ([skew protection](https://vercel.com/docs/skew-protection)). Older pages rely on SvelteKit's reload ([12 App Shell](./12-app-shell.md)).
12. `deploy/Caddyfile` is a sample config for rule 11: it serves those chunks from the deploy root and proxies everything else to the server.
13. `deploy/app.service` is a sample systemd unit: it runs `current/node` from `current`, with 03 rule 20's flags, and restarts on failure. Activation doesn't restart it; the operator does. It binds loopback (`HOST`) and sets `PROTOCOL_HEADER` to match Caddy, so direct requests can't bypass Caddy to spoof `Host` or `X-Forwarded-*` headers and SvelteKit's CSRF check sees the proxied scheme.

### Scripts

14. Release scripts import nothing from `node_modules` and read no env, so they need no install or `MODE`. Passing rule 1's variable to the build is a child env extension (03 rule 19).
15. The template commits no lockfile, since projects made from it commit their own; `release:build` fails without one.

## Files

- `src/lib/env.ts`: `BuildEnvSchema`.
- `cli/release/build.ts`
- `cli/release/activate.ts`
- `deploy/Caddyfile`
- `deploy/app.service`

## Checks

- [ ] A release's `version.name` is its SHA, and a `vpr build` outside a release keeps Kit's default.
- [ ] In a clone with a committed lockfile and no `node_modules`, `release:build` creates `releases/[sha]/` with `build/`, `node`, and a link to the shared `.env.production.local`. Its stdout is only the SHA. `node` starts the server.
- [ ] While no variable is a required secret, `release:build` succeeds without a shared `.env.production.local`, and a later-added one is read after a restart.
- [ ] `release:build` fails on a modified file, an untracked file, a deploy root inside the checkout, a complete release, and a missing lockfile.
- [ ] After a `release:build` killed during the build or the Node.js copy, a retry succeeds.
- [ ] With no `node_modules`, a first activation of A creates `current` at A and no `previous`.
- [ ] Activating A, then B, then A again leaves `current` at A and `previous` at B. Activating A once more leaves `previous` at B, and B still exists.
- [ ] Activating A, then B, then C removes A and keeps an unactivated build D.
- [ ] Behind `deploy/Caddyfile`, a chunk only B has still loads after activating A, and an unknown chunk is a 404.
- [ ] `release:activate` fails for an unbuilt SHA and an incomplete release.
- [ ] With `deploy/app.service`, the server starts from `current`, reads the shared `.env.production.local`, and serves the activated release after a restart.
- [ ] Behind `deploy/Caddyfile` with `deploy/app.service`, an HTTPS form POST passes SvelteKit's CSRF check (with a sample form action).
