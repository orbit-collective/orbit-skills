---
name: add-migration
description: Add a safe database migration to the Orbit repository (schema change, data backfill, or a new permission granted to existing roles) that works with existing rows and SQLite, has a real down(), is tested, and never touches the user's real database. Use for /add-migration and whenever a change needs a new table, column, index or stored-data rewrite.
---

# Add migration

Orbit runs on SQLite by default (`database/database.sqlite`), and the same migrations run on the in-memory SQLite database of every Pest test. A migration here has to survive existing rows, behave on SQLite, and leave the caches and live channels that sit on top of the data consistent. A bad one destroys real user data, so this skill is mostly about not doing that.

## Boundaries

- Never run `php artisan migrate:fresh`, `make fresh`, `migrate:refresh`, `migrate:reset`, `db:wipe` or anything else that drops tables against the user's real `database/database.sqlite`. A `migrate:fresh` without a verified throwaway database has already destroyed a developer's data in this project. If you need an empty database, point the command at a temporary file you created (see "Run it safely") and check the connection first.
- Do not edit a migration that has already run or been merged. History is history: add a new migration that corrects it.
- Do not run `php artisan migrate` (or `make migrate`) on the real database unless the user asked for it, and take a snapshot first (see below).
- Do not change controllers, UI or unrelated models beyond what the schema change requires. Do not commit, push or open a PR unless asked.
- Preserve the user's uncommitted changes and follow `CLAUDE.md`.

## Step 1: decide what kind of migration it is

1. **Schema.** A new table, column or index. Look at a sibling first (`ls database/migrations | tail`, for example `create_dashboard_layouts_table`): anonymous class (`return new class extends Migration`), `foreignId(...)->constrained()->cascadeOnDelete()` for owned rows, short comments that explain why a column exists.
2. **Data.** Rewriting stored values (renaming an icon in `priorities`, backfilling a new column, converting a JSON column into a pivot). Use `DB::table(...)`, not Eloquent models: a model can change or disappear later and break an old migration. Make it idempotent so it can run twice, chunk large tables, and make `down()` restore the previous values (see `rename_lucide_alert_icons` and the issue-label pivot migration).
3. **Permission.** A new `App\Enums\Permissions\Permission` case is not granted to existing roles automatically (Owner and Admin included). Ship a migration that upserts the permission row and grants it to the right system roles (`grant_github_development_view_permissions_to_existing_roles` is the template), or tell the user to run `permissions:grant-to-existing-roles`. It must be additive and idempotent, leave custom roles alone, and bump `CacheVersion::MEMBERSHIP` inside a `try`/`catch (Throwable)`, because the cache may be unreachable while migrating.

## Step 2: write it

- File name `YYYY_MM_DD_HHMMSS_snake_case_description.php`, created with `php artisan make:migration <name>` (in Docker: `docker compose exec app php artisan make:migration <name>`), so the timestamp sorts after the last one.
- New required columns need a default or must be nullable, or the migration fails on a table that already has rows. Backfill in the same migration when the default is not enough.
- SQLite caveats: altering or dropping a column that has an index or a foreign key is fragile. Add the new index before dropping the old one (see `allow_several_issues_per_pull_request`), do one structural change per `Schema::table` call, and run the migration on SQLite before trusting it. Foreign keys cascade only if declared.
- `down()` must really reverse `up()`. If a step cannot be reversed without data loss, say so in a comment and in your report instead of leaving an empty `down()`.
- Everything the schema change implies on the PHP side: the model (`$fillable`, casts, relations), the factory (a new required column must have a factory default, or every test that creates the model fails), the Repository query, the Service that writes it, the TypeScript type in `resources/js/types/` if the column is sent to the page, and seeders if the table is seeded.
- Caches and live updates sit on top of the data. A migration that changes issues, issue types or workflow statuses through the query builder bypasses model events, so bump `CacheVersion::ISSUES`; one that changes membership, roles or role permissions bumps `CacheVersion::MEMBERSHIP`; either way guard the call so a missing cache does not fail the migration. Do not leave stale cached rows for ten minutes.

## Step 3: test it

Pest feature tests use `RefreshDatabase`, so the whole migration chain already runs on in-memory SQLite for every test; a failing migration fails the suite. Add targeted tests for what the migration does to data:

`RefreshDatabase` has already run the migration by the time your test starts, so the new objects exist. That decides how each kind is tested:

- **schema (table, column, index):** do not call `up()` again, it would fail on the object that already exists. Assert the resulting structure with `Schema::hasTable()`, `Schema::hasColumn()` and `Schema::getIndexes()`. To prove the backfill or the rollback, call `down()` first so the old shape is back, insert rows the way the old code wrote them (`DB::table(...)->insert`, since the factory may already target the new schema), then call `up()` and assert the values. Load the file with `(require database_path('migrations/<file>.php'))`;
- **data migrations:** the rows you insert in the test are newer than the migration, so run `->up()` on them directly and assert the rewritten values, then `->down()` and assert the old values (see `tests/Feature/CreateIssueLabelTableMigrationTest.php` and `RenameLucideAlertIconsMigrationTest.php`);
- **idempotency** for permission and data migrations: run `up()` twice and assert nothing duplicates. This is required of those kinds only; a schema migration is not expected to run twice.

Update factories and existing tests the schema change breaks. Run the new tests and then the whole backend suite (`php artisan test` or `make test`); a migration can break a test that has nothing to do with it.

## Run it safely

- To try the migration on a real-looking database without touching the user's, point Laravel at a consistent copy. Do not `cp` the file: the app may be writing to it and committed data can still sit in the write-ahead log, so the copy can be corrupt or stale. Use SQLite's own backup: `sqlite3 database/database.sqlite ".backup '<scratch dir>/orbit-try.sqlite'"` (or `VACUUM INTO`, or start from a snapshot that `make backup-now` wrote to `./backup`). Then run `DB_DATABASE=<scratch dir>/orbit-try.sqlite php artisan migrate` (or `docker compose exec -e DB_DATABASE=... app ...` with a path the container can see), and confirm which database Laravel used (`php artisan db:show`) before and after. `php artisan migrate --pretend` prints the SQL without running it.
- Before anything is applied to the real database, take a snapshot: `make backup-now` writes a consistent, integrity-checked copy into `./backup`. Restoring means stopping the stack and copying a snapshot over `database/database.sqlite`; never `migrate:fresh`.
- Applying it to the real database (`make migrate`) is the user's call. Say what it will change first.

## Step 4: verify and report

```bash
php artisan test --filter=<NewMigrationTest>
php artisan test                     # or: make test
vendor/bin/pint --test <changed PHP files>
```

Frontend types or pages touched by the change get the usual `npx tsc --noEmit`, `npx oxlint resources/js`, `npx oxfmt --check <files>` and `npx vitest run <paths>`. In Docker, `make test`, `make type-check`, `make test-js`. If the change adds a new coverage-relevant branch, `make test-coverage` keeps the 90% gate honest.

Report: the migration file and what `up()` and `down()` do, what happens to existing rows, which caches or channels it invalidates, the tests you added and their results, whether the migration was run (and on which database), and anything irreversible. A genuinely new extension point needs the en and pl guide the `CLAUDE.md` documentation rule asks for.
