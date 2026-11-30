# Keep the skills current

Most Orbit skills describe the Orbit application repository: its CI jobs, its scripts, its conventions. When that repository changes and the skills do not, they give confidently wrong instructions (a skill that told people to run ESLint after the project moved to oxlint, a table of five CI jobs when there are six). This guide is the refresh routine.

## Where each fact lives

A skill should point at the source of truth and carry only the part that is hard to rediscover. Check the source, not the skill, when they disagree.

| A skill states | Source of truth in the Orbit app repository |
| --- | --- |
| Which CI jobs exist and what they run | `.github/workflows/ci.yml`, the `needs:` of the `ci-status` job |
| Lint, format, unused-code, test and build commands | `package.json` scripts, `.oxlintrc.json`, `.oxfmtrc.json`, `knip.json` |
| Docker targets (`make ...`) | `Makefile` |
| Backend checks and the coverage floor | `composer.json` scripts, `phpunit.xml`, `tests/Pest.php` |
| Architecture and conventions | `CLAUDE.md` (the Conventions section changes most often) |
| Commit and pull request format | `.github/git-commit-instructions.md`, `.github/pull_request_template.md` |
| Dependabot behaviour and commit prefixes | `.github/dependabot.yml` |
| Which extension guides exist | `documentation/en/README.md` and each category's `README.md` |
| Component, translation and story rules | `documentation/en/storybook/`, `documentation/en/i18n/` |
| Merge methods of a repository | `gh repo view --json mergeCommitAllowed,squashMergeAllowed,rebaseMergeAllowed` |

## The routine

1. **See what moved.** In the Orbit app checkout, list what changed in the files above since the last refresh (`git log --since=<date> --oneline -- .github/workflows package.json Makefile composer.json CLAUDE.md .github`), and read the diff of `CLAUDE.md`.
2. **Hunt for stale names.** From this repository:

   ```bash
   rg -n -i "eslint|prettier|headlessui|ShortcutContext|legacy-peer-deps|tailwind\.config|five jobs|all five|bg-\[var" skills/
   ```

   Extend the pattern with whatever the previous step showed was removed or renamed. A hit is not always wrong (a skill may say that something no longer exists), so read each one.
3. **Check the commands you reference.** Every command in a skill should exist: `rg -n '"<script>"' package.json`, `rg -n '^<target>:' Makefile`. A skill must not name a script the repository does not have.
4. **Edit the skill, then the catalog.** A new or renamed skill also goes into the table in `documentation/en/skills/README.md` and its Polish twin. The `description` in `SKILL.md` frontmatter must equal the catalog description in `src/skills/catalog.ts` character for character, and `npm run validate:catalog` fails otherwise. Change both in the same commit.
5. **Verify.**

   ```bash
   npm run typecheck
   npm test
   npm run validate:catalog
   npm run check:package
   ```

6. **Commit by purpose**, one skill per commit, with a `fix(skill): ...` message for corrections and `feat(skill): ...` for a new skill. release-please reads these messages.

## Writing rules that keep skills from going stale

- Say "read `ci.yml`, its `needs:` list is authoritative" next to any table of jobs, so a reader trusts the file over the table.
- Name conventions, not their history. A skill says what is true now; "added after the first version" belongs in the changelog.
- Prefer a pointer to `CLAUDE.md` or a guide over copying a long rule. Copy only the short subset that causes the costliest mistakes, and say that `CLAUDE.md` wins on conflict.
- Do not hardcode versions that change (a Node or PHP number in a skill goes stale within a month). Tell the reader where to read them.
- Mention a component or file only if it exists on the default branch of the Orbit repository. For something that may not be there yet, say "if present".
- Keep dangerous commands out of the happy path and state the guard next to them (`migrate:fresh`, `--admin`, `git reset --hard`, formatters pointed at whole directories).
