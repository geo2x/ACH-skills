---
name: git-workflow
description: >-
  Use git like a careful professional: branch, stage, write clean commit messages,
  open and manage PRs, rebase/squash safely, and recover from mistakes. Enforces
  plain professional commit messages with no AI slop and never commits secrets.
  Use for any git/GitHub work: committing, history cleanup, PRs, resolving the
  "how do I undo this" situations. Pairs with the user's no-slop and ask-before-
  force-push rules.
---

# Git workflow (professional, safe)

How to use git so history stays clean and nothing breaks or leaks. This user is
not a git expert. Explain what a command does before running anything that
rewrites history or pushes, and never surprise them with a force-push.

## Daily loop

```bash
git status                       # always look before you act
git switch -c feature/thing      # branch off; never commit straight to main
# ... edit ...
git add -p                       # stage in reviewable hunks, not blind `git add .`
git commit -m "..."              # clean message (see below)
git push -u origin feature/thing
gh pr create --fill              # then refine title/body
```

## Commit messages (this user's hard rules)

Plain, professional, present-tense imperative, describing the change only.

- Good: `fix: handle integer Event IDs in markdown report`
- Good: `test: cover malformed BloodHound JSON ingestion`
- **Never**: mention internal passes ("stop-slop", "de-slop"), AI, or meta
  commentary. **Never** use em dashes or "not X but Y" phrasing.
- Conventional prefixes are fine (`feat/fix/docs/test/refactor/chore/ci`), one
  logical change per commit. Body (optional) explains *why*, wrapped at ~72 cols.

Before committing, scan the diff for secrets: `git diff --cached | grep -iE
'api[_-]?key|secret|password|sk-ant|BEGIN.*PRIVATE'`. Keep `.env`, `*.key`,
`API_KEY.txt` in `.gitignore`. If a key was already committed, rotating it is the
only real fix. History removal alone does not un-leak it.

## Rewriting history (changes commit IDs, needs care)

Rewriting means replacing commits with new ones that have different IDs. Safe on a
branch **only you** work on; dangerous on a shared branch because everyone else's
copy now disagrees with yours.

```bash
git rebase -i HEAD~3             # reword/squash/reorder the last 3 commits
#   reword = change the message; squash/fixup = fold commits together
git commit --amend               # fix the most recent commit (message or content)
```

A rebase or amend changes commit IDs, so the next push is **rejected** unless you
force it. Use the safe form:

```bash
git push --force-with-lease      # refuses if someone else pushed since you fetched
```

Never plain `git push --force` on anything shared. For this user: **ask before any
force-push**, explain exactly which commits change, and prefer
`--force-with-lease`.

## Squashing a messy branch into clean commits

```bash
git rebase -i <base-commit>      # mark the first keeper `pick`, the rest `squash`
# edit the combined message to one clean professional line
git push --force-with-lease
```
Or let GitHub do it at merge time with "Squash and merge": zero local history
rewrite, the public branch keeps its commits but the merge to main is one clean
commit. Prefer this when you want to avoid force-pushing entirely.

## Undo / recovery cheat sheet

| Situation | Fix |
|---|---|
| Unstage a file | `git restore --staged FILE` |
| Discard uncommitted edits | `git restore FILE` (destructive, confirm first) |
| Undo last commit, keep changes | `git reset --soft HEAD~1` |
| Undo last commit, discard changes | `git reset --hard HEAD~1` (destructive) |
| Fix last commit message | `git commit --amend` |
| "I lost commits after a reset/rebase" | `git reflog` then `git reset --hard <sha>` |
| Abort a rebase mid-way | `git rebase --abort` |

`git reflog` remembers where HEAD was for ~90 days, so almost nothing is truly
lost. Check it before panicking.

## PR hygiene

Title and description follow the same no-slop rules. Describe what changed and why,
list how it was tested, keep it factual. Don't @-mention real GitHub users unless
you mean to notify them. Don't merge the user's PR for them unless told to.
