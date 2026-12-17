# 06 Schema

**Goal**: Every table follows the same conventions, and the database enforces what it can.

## Rules

### Tables

1. Tables are `snakeCase.table`.
2. A table whose ID reaches clients (URLs, forms, cookies) has a UUIDv7 primary key, `text`, defaulting to `node:crypto`'s `randomUUIDv7`, so IDs reveal no row counts and can't be guessed in sequence. They reveal creation time; accepted.
3. Other tables use `integer().primaryKey({ autoIncrement: true })`, except a one-to-one table, keyed by its parent's ID (`user_profile.userId`).
4. Either key never reuses a deleted ID, since audit entries that outlive a purged row would point at a new one.
5. Columns stay in table order: schema files opt out of lint's sorted keys.
6. Foreign keys don't cascade or set null, since a cascade deletes from tables no logged statement names ([09 Audit Logging](./09-audit-logging.md)). So deleting a still-referenced row fails.

### Columns

7. Timestamps are `[verb]At`, `integer({ mode: 'timestamp_ms' })`, with no default, SQL or `$defaultFn`, so `Insert` requires non-null ones: commands pass the time they read ([07](./07-commands.md) rule 14).
8. Actors are `[verb]By`, a nullable foreign key to `user`; `null` means the system, or no user yet. So a user referenced as an actor can't be deleted (rule 6).
9. Soft delete is a `[verb]At`/`[verb]By`/`[verb]Reason` group, enforced by a `CHECK`: a set `At` marks the row soft-deleted and requires `Reason`; `By` is its actor (rule 8). `Reason` and `By` stay null while `At` is.
10. A soft-deleted row is never restored; restoring means inserting a new row, and an update to a group targets only a row whose `At` is null, as a guard checks (07 rule 25). Raw SQL can still restore one (rule 15); accepted.
11. Enums are `text({ enum })`, checked only by TypeScript and Valibot; accepted. Not a `CHECK`, since lists grow (rule 13). They never shrink, since stored rows keep old values. Each list is one `as const` array, shared by the schema, Valibot, and UI labels.

### Constraints

12. "One active row" rules are unique indexes filtered on the group's `At` being null (e.g. one unrevoked grant per user and role).
13. Rules on a row's own columns that won't change are `CHECK`s (e.g. date format, hash length, expiry after creation).
14. A foreign key column gets an index where it's looked up.
15. No triggers, since drizzle-kit can't declare one and silently drops it when rebuilding a table ([drizzle-orm#6693](https://github.com/drizzle-team/drizzle-orm/issues/6693)).

### Personal Data

16. A user who leaves keeps their `user` row, closed (rule 9), and rows referencing it stay; closing erases their personal data, so the rest no longer identifies them. A project needing more may add a command that deletes a user's rows, children first, then the user; it fails while another row references them as an actor.
17. Personal data lives only where closing can erase it: nullable columns on `user` (e.g. `contact`), set to null, or tables keyed to the user (e.g. `user_profile`), whose rows are deleted. Free text a user writes into other tables isn't erased; accepted.

### Relations

18. A relation with a predefined `where` names the state it narrows to: `activeAuthor` is `null` for a closed user, while `author` returns one in any state. A predefined `where` can't read the clock, so a query filters expiry itself.

### Tests

19. Each `schema.ts` has a test next to it, with a `describe` per table, covering each of its constraints.

## Checks

- [ ] After a sample table's latest row is deleted, the next insert gets a new ID.
- [ ] Deleting a `user` that another row references fails (with a sample child table).
- [ ] A sample soft-delete group rejects a set `At` without `Reason`, and a `Reason` or `By` without `At`.
- [ ] A sample "one active row" index rejects a second active row, and allows one once the first is soft-deleted.
- [ ] A sample relation with a predefined `where` returns `null` for a row it excludes.
- [ ] A new `CHECK` without a regenerated migration fails its schema test.
