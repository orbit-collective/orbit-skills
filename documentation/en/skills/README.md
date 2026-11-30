# Official skills

Orbit Skills ships a deliberately small catalog of reviewed skills. Each catalog entry is backed by a directory under `skills/` and is validated before any install, update, uninstall, dry-run, or info operation starts.

## Guides

1. [Add an official skill](01-adding-an-official-skill.md)
2. [Use the CLI and interactive menu](02-using-orbit-skills.md)
3. [Keep the skills current](03-keeping-skills-current.md)

## Catalog

`orbit-skills list` is the authoritative list; this table is a summary.

| Skill | What it does |
| --- | --- |
| `review` | Review changes and report confirmed bugs without editing code. |
| `fix-review` | Fix review findings one at a time, each with a regression test. |
| `frontend-polish` | Polish an existing screen for consistency, accessibility and feel. |
| `responsive-check` | Audit or fix layout across viewport widths, zoom and touch. |
| `add-component` | Build a component, hook or util with texts, test and story. |
| `add-translations` | Add, fix or audit English and Polish UI texts. |
| `add-migration` | Add a safe schema, data or permission migration. |
| `extend-orbit` | Add a new instance of a documented extension point. |
| `document-feature` | Write an en and pl developer guide for a feature. |
| `cleanup` | Remove verified dead code using knip, without changing behavior. |
| `commit` | Split changes into small Conventional Commits. |
| `create-pr` | Run the CI gate locally, then open a filled-in pull request. |
| `sync-branch` | Rebase the branch onto the latest master safely. |
| `merge-pr` | Merge a green pull request and confirm the result. |
| `fix-ci` | Diagnose and fix a failing CI run from its real logs. |
| `deps-update` | Land dependency updates after reading changelogs and running CI. |
