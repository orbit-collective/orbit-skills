---
name: merge-pr
description: Merge a green GitHub pull request in an Orbit repository after verifying checks against the current head commit, mergeability and the repository's allowed merge methods, then confirm the result. Use for /merge-pr and only when the user explicitly asks to merge a pull request.
---

# Merge PR

Merge a pull request once, correctly, and prove afterwards that it landed. This skill exists because a merge is hard to undo and because the green check marks on a PR are easy to misread.

## Boundaries

- Merge only when the user asked for it in this session (or explicitly delegated the decision, for example by asking you to carry on without them). Opening or updating a PR is not a request to merge it.
- Never merge a draft, a PR with failing, pending or missing required checks, a PR with unresolved change requests, or a PR that conflicts with its base. Never use `--admin` or any other way to bypass branch protection, and never disable or edit a workflow to make a check pass.
- Merge the PR you were asked about, not its stack neighbours or Dependabot siblings. Do not merge a release-please release PR unless that is exactly what was asked.
- Do not force-push, rewrite the PR's history or change its base as part of merging. If the branch needs a rebase first, use the `sync-branch` skill and ask before pushing.
- Preserve the user's uncommitted changes; do not switch branches in their checkout just to merge (`gh pr merge` works on the remote).

## Step 1: read the real state

```bash
gh pr view <n> --json number,title,state,isDraft,baseRefName,headRefName,headRefOid,mergeable,mergeStateStatus,reviewDecision,statusCheckRollup,commits,url
gh pr checks <n>
gh repo view --json mergeCommitAllowed,squashMergeAllowed,rebaseMergeAllowed,deleteBranchOnMerge,defaultBranchRef
```

Establish, and stop if any answer is wrong:

- `state` is `OPEN`, `isDraft` is false, and `baseRefName` is the branch the user expects (`master` in the Orbit app, `main` in orbit-skills).
- `mergeable` is `MERGEABLE`. `CONFLICTING` means the branch needs a rebase; `UNKNOWN` means GitHub has not computed it yet, so wait a few seconds and read again.
- `mergeStateStatus` is `CLEAN` (or `HAS_HOOKS`/`UNSTABLE` only when every required check is green). `BEHIND` means the branch is not up to date with the base and the base requires it; `BLOCKED` means a required check or review is missing; `DIRTY` means conflicts.
- `reviewDecision` is not `CHANGES_REQUESTED`, and no review thread is still unresolved. `reviewDecision` says nothing about inline threads, and `gh pr view --comments` does not show whether a thread is resolved, so ask the API:

  ```bash
  gh api graphql --paginate -f query='query($owner:String!,$repo:String!,$n:Int!,$endCursor:String){repository(owner:$owner,name:$repo){pullRequest(number:$n){reviewThreads(first:100,after:$endCursor){pageInfo{hasNextPage endCursor} nodes{isResolved isOutdated comments(first:1){nodes{path body author{login}}}}}}}}' -f owner=<owner> -f repo=<repo> -F n=<n> --jq '.data.repository.pullRequest.reviewThreads.nodes[] | select(.isResolved|not)'
  ```

  `--paginate` follows `pageInfo` through every page (a variable named `$endCursor` is what it fills in); a query that reads only the first 100 threads can miss a later one that still asks for a change. No output means no unresolved thread.
  An unresolved thread that asks for a change and has not been addressed is a reason to stop and report it (bot reviewers such as CodeRabbit and Greptile leave real findings there). An outdated thread that the later commits already fixed is fine; say so.

## Step 2: judge the checks against the head commit

A list of green marks is only trustworthy for the commit that will be merged. From `statusCheckRollup`, keep the check runs for `headRefOid` and confirm that for every required workflow and matrix job the latest run on that commit succeeded:

- a `CANCELLED` run that was superseded by a newer green run of the same job on the same commit is fine (a force-push or a re-run cancels the old one);
- a `CANCELLED` or `FAILURE` run that is the latest of its job is not;
- `PENDING`/`IN_PROGRESS` means wait (`gh pr checks <n> --watch`), do not merge. Waiting is the default; `gh pr merge --auto` (merge when the checks pass) only if the user asked for that;
- checks for an older commit prove nothing: after a push, wait for the new runs;
- third-party reviewers that post a check (CodeRabbit, Greptile, CodeQL) count when they are required by the repository; a failing required one blocks.

If the PR has no checks at all although the repository has workflows, find out why (a path filter, a workflow that needs approval) before treating "no failures" as success.

## Step 3: choose the merge method

Use only methods the repository allows (`gh repo view` above), and follow what its history shows (`git log --oneline -20 origin/<base>`, `git log --merges -5 origin/<base>`):

- **Rebase merge** when the PR has several commits that are each a good Conventional Commit. It keeps the history and lets release-please see every `feat` and `fix` separately. Use it for a deliberately split series.
- **Squash merge** when the PR is one logical change with noisy or WIP commits, or the repository only allows squash. The PR title becomes the commit subject, so it must be a valid Conventional Commit (`type(scope): description`, under 72 characters); fix the title first if it is not. Pass a clean body and no AI attribution lines.
- **Merge commit** only when it is allowed and clearly the repository's convention.

If the repository allows several and the history does not settle it, prefer rebase for a multi-commit series of meaningful commits and squash otherwise, and say which you chose and why.

## Step 4: merge

Pin the merge to the commit you inspected, so a push that lands between your check and the merge cannot slip in unchecked (the merge is refused if the head changed; then go back to Step 2):

```bash
gh pr merge <n> --rebase --match-head-commit <headRefOid>
# or
gh pr merge <n> --squash --match-head-commit <headRefOid> --subject '<conventional title>' --body '<short body>'
```

Do not pass `--delete-branch`: it deletes the local branch as well as the remote one, which is the user's checkout. If the repository deletes merged branches by itself (`deleteBranchOnMerge` is true) there is nothing to do; otherwise delete only the remote branch, and only when the user wants it (`git push origin --delete <branch>`). Never add `--admin`. If the command is refused, read the message, do not retry with a weaker rule, and report it.

## Step 5: confirm

```bash
gh pr view <n> --json state,mergedAt,mergeCommit,url
git fetch origin
git log --oneline -5 origin/<base>
```

Check that `state` is `MERGED`, that the expected commits are on the base branch, and that the remote branch is gone if it should be. Then look at what the merge set in motion: a push to the base runs CI and, in repositories using release-please, opens or updates a release PR for `feat` and `fix` commits. Report them; do not merge the release PR unless asked.

Leave the user's local checkout and local branches alone. Offer the follow-up (`git switch <base> && git pull --ff-only`, deleting the local branch) instead of doing it.

## Final report

The PR (number, title, URL), the state you found (checks per job for the head commit, mergeability, review state), the method you chose and why, the exact merge commands, the result on the base branch, the follow-up workflows or release PR that appeared, and anything you did not or could not verify.
