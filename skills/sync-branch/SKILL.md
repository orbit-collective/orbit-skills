---
name: sync-branch
description: Bring the current Orbit feature branch up to date with the latest master by rebasing it safely (stash and restore uncommitted work, resolve conflicts with care, refresh dependencies, re-run the checks) without pushing. Use for /sync-branch and whenever the user asks to rebase on master, update the branch, or get the latest master code.
---

# Sync branch

Rebase the checked-out feature branch onto the current `origin/master`, keep the user's uncommitted work safe, and leave the checkout in a state where the tests mean something. Invoking this skill is the instruction to rebase; it is not an instruction to push.

## Boundaries

- Never push, force-push, open or edit a PR, or delete anything remote unless the user asked in the same request. If the branch had been pushed before, say that it now needs `git push --force-with-lease` and let the user decide.
- Never use `git reset --hard`, `git clean`, `git checkout -- .`, `git stash drop` or `git rebase --skip` to get out of trouble, and never resolve a conflict by blanket `-X ours` or `-X theirs`. Uncommitted work is the user's.
- Do not switch to, create or delete other branches. Do not touch the real database (`database/database.sqlite`): migrations that arrive with master are reported, not run.
- A branch that is part of a stack (`gh-stack`, a PR whose base is another feature branch) is not rebased onto `master`; use the `gh-stack` skill, or rebase onto the PR's actual base if the user says so.
- Stop and ask when the conflicts are semantic (both sides changed the same behaviour) and the right resolution is not obvious from the code and the commit messages.

## Step 1: look before you touch anything

```bash
git branch --show-current
git status --short
git fetch origin
git log --oneline HEAD..origin/master        # what is coming
git log --oneline origin/master..HEAD        # what the branch carries
git merge-base HEAD origin/master
```

- On `master` (or a detached HEAD): stop; there is nothing to sync.
- The local `master` is often stale. The base is always `origin/master` after the fetch.
- Check the PR's real base when one exists (`gh pr view --json baseRefName`); if it is not `master`, see Boundaries.
- Note which dependency and migration files master changed since the merge base:

  ```bash
  git diff --stat $(git merge-base HEAD origin/master) origin/master -- package.json package-lock.json composer.json composer.lock
  git diff --name-only $(git merge-base HEAD origin/master) origin/master -- database/migrations
  ```

- If there is nothing upstream (`HEAD..origin/master` is empty), say so and stop.

## Step 2: protect uncommitted work

If `git status --short` is not empty, stash everything, untracked files included, with a unique label, and record that this run created a stash. The user may already have stashes of their own; you restore only the one you made, never "the latest".

```bash
git stash list                                   # note what is already there
git stash push -u -m "sync-branch: <branch> $(date +%F-%H%M%S)"
git stash list | head -1                         # the entry you just made; remember it by its message
```

If the tree was clean, nothing is stashed and Step 4 is skipped entirely. Do not rebase with a dirty tree and do not commit the user's work on their behalf to get it out of the way. If the stash itself fails, stop and report.

## Step 3: rebase

```bash
git rebase origin/master
```

A branch with no commits of its own simply moves to the new base. With commits, resolve conflicts one commit at a time:

1. `git status` lists the conflicted files. Read both sides and the upstream commit that changed them (`git log origin/master -p -- <file>`), then edit the file so it keeps both intents. Remove every conflict marker.
2. In a rebase the words are reversed: `--ours` is the branch you are rebasing onto (upstream), `--theirs` is your commit being replayed. Use them only for files where one whole side is clearly right.
3. Lockfiles (`package-lock.json`, `composer.lock`): take upstream's version, then re-apply the branch's manifest change with the package manager (`npm install <pkg>@<version>`, `composer update <pkg>`), so the lockfile is regenerated rather than merged by hand. Prefer the Docker targets (`make npm-install`, `make composer-install`).
4. Generated or compiled output is not merged: regenerate it (`lang/php_*.json` is git-ignored and rebuilt by Vite).
5. `git add <files>` then `git rebase --continue`. If a commit becomes empty because upstream already contains it, that is expected: let git drop it and mention it.
6. If you lose the thread, `git rebase --abort` returns to the pre-rebase state; then report what blocked you.

After the rebase, confirm nothing went missing: `git log --oneline origin/master..HEAD` should show the same commit subjects as before (new hashes, minus any that became empty), and `git diff --stat ORIG_HEAD HEAD` shows only what you expect the upstream changes to account for.

## Step 4: restore the stash

Only if Step 2 created a stash. Find your entry by its message (`git stash list`), then apply that exact entry and keep what was staged:

```bash
git stash pop --index stash@{<n>}
```

`--index` restores the staged state as well as the working tree, so a commit split the user had prepared survives. If it reports a conflict the entry is kept: resolve the conflict like above and only then `git stash drop stash@{<n>}`; never drop a stash that did not apply cleanly, and never pop an entry you did not create. Afterwards compare `git status --short` with what you saw in Step 1 (changed, staged and untracked files).

## Step 5: refresh the environment

The Docker containers keep `node_modules` and `vendor` in anonymous volumes, so after master moved they test stale dependencies and can fail for reasons that have nothing to do with the branch (for example a test that lists the installed `lucide-react` icons).

- If the dependency diff from Step 1 was not empty: `make npm-install` and/or `make composer-install`. Prefer these over a host `npm install`, which can die with `ENOTEMPTY` or `Permission denied` on a `node_modules` created through Docker. If you must install on the host and it fails, do not delete `node_modules` with elevated rights; report it and let the user choose.
- If new migrations arrived: tell the user. Do not run them on the real database; tests run them on in-memory SQLite anyway.
- If `.env.example` or `docker-compose.yml` changed, mention that the stack may need a restart.

## Step 6: verify

Run what the merge could have broken, scaled to how much changed:

```bash
npx tsc --noEmit
npx oxlint resources/js
npx oxfmt --check resources/js
npx vitest run                       # or: make test-js
php artisan test                     # or: make test   (when backend files changed upstream or in conflicts)
```

For a clean rebase of a small branch, the affected tests plus `tsc` are enough; after any conflict resolution in code, run the full suites. Separate failures that also occur on `origin/master` (check in a temporary worktree at `origin/master`, then remove it) from failures the branch causes. Never claim a suite passed that you did not run.

## Final report

State the old and new base (short hashes), how many upstream commits arrived, whether the branch's commits applied cleanly, each conflict (file, what both sides did, how you resolved it), commits git dropped as empty, the stash status (restored and dropped, or kept and why), the dependency refresh you ran, the check results, and what the user has to do next (a `--force-with-lease` push if the branch was already pushed, running new migrations).
