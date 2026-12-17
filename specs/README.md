# Rewrite Specs

`rewrite/v0.2-attempt2` rebuilds the template from a fresh `sv` scaffold.

> [!IMPORTANT]
>
> - Drafting a spec: read `rewrite/v0.2-attempt1`'s specs and code for the decisions made there.
> - Implementing a spec: use only these specs, the current tree, and upstream docs. Don't read other branches or tags. A gap in a spec is a question for the user, not something to fill from old code.

## Format

Each spec has:

- **Goal**: one or two sentences.
- **Rules**: one ordered list, one decision per item, numbered across subsections. Cited as "05 rule 3"; a spec links another only at its first mention. A why appears only where a rule looks arbitrary. A known limitation the spec leaves unhandled ends with "accepted". A rule uses a term only after the rule that defines it, or cites that rule. Sample deploy files sit in a `Deployment` subsection. A subsection may open with an example its rules explain; it shows the rules, not code to add.
- **Files** (when the spec adds modules): paths and their exports. Names match exactly; function bodies are free.
- **Checks**: acceptance criteria, ticked when they hold. A check that needs a temporary change (a sample file, a broken config) tries each case separately, then reverts it. The global checks (Global Constraints) aren't repeated.

Specs say what must hold, not how. Config values and option names live in the code.

## Process

1. Specs are reviewed and frozen before implementation starts. Implement them in order. A spec builds on earlier ones: it may extend their files, but never changes their rules. It may cite a later spec's convention that its own files already follow (05's `user` table).
2. Check upstream docs (Svelte MCP, library docs) for current APIs.
3. Implement until every check holds, then tick the boxes.
4. Commit as `feat: <spec title>` (or `chore`/`refactor` as fitting), one spec per commit. The user reviews each commit before the next spec starts.

Stop and ask when a rule is unclear, wrong, or conflicts with another. An approved change lands as its own `docs(specs)` commit before the code that needs it.

## Specs

| #   | Spec                                                 |
| --- | ---------------------------------------------------- |
| 00  | Toolchain (no spec)                                  |
| 01  | [Conventions](./01-conventions.md)                   |
| 02  | [CLI Separation](./02-cli-separation.md)             |
| 03  | [Environment](./03-environment.md)                   |
| 04  | [Build Output](./04-build-output.md)                 |
| 05  | [Database](./05-database.md)                         |
| 06  | [Schema](./06-schema.md)                             |
| 07  | [Commands](./07-commands.md)                         |
| 08  | [Queries](./08-queries.md)                           |
| 09  | [Audit Logging](./09-audit-logging.md)               |
| 10  | [E2E Harness](./10-e2e-harness.md)                   |
| 11  | [Sessions](./11-sessions.md)                         |
| 12  | [Login and Onboarding](./12-login-and-onboarding.md) |
| 13  | [App Shell](./13-app-shell.md)                       |
| 14  | [Observability](./14-observability.md)               |

Specs are linked as they're drafted.

## Global Constraints

- Stack: Svelte 5 runes, SvelteKit 3 remote functions, Drizzle ORM 1 RC on `node:sqlite`, Valibot.
- Language target: ES2023 for the SvelteKit app (`src`), ESNext for CLI code.
- Ask before adding a dependency.
- Korean UI; English code and docs.
- Keep `src/routes/layout.css`'s theme, base styles, and `btn*` utilities.
- No PII in logs, errors, or telemetry, except the internal user ID in telemetry ([14](./14-observability.md) rule 9). Audit entries are a legal record, not a log ([09](./09-audit-logging.md) rule 3).
- `vpr check`, `vpr lint`, and `vpr test` pass after every spec, and `vpr test:e2e` from [10](./10-e2e-harness.md) on.
