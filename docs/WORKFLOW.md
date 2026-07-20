# Workflow — before / during / after each challenge

Nothing gets created on `main` until a challenge is actually solved. A folder only exists once it has real, working code inside it — never an empty placeholder.

Folder naming convention (created locally when you start, not before):
```
challenges/<number>-<slug>/
  README.md
  src/
```
Example: `challenges/08-n-plus-1-problem/`

---

## BEFORE starting a challenge

1. Open an issue for it (use `.github/ISSUE_TEMPLATE/challenge.md`):
```bash
gh issue create \
  --title "Challenge 08 — N+1 problem" \
  --body-file .github/ISSUE_TEMPLATE/challenge.md \
  --label "challenge,performance"
```
2. Sync `main` and create the branch:
```bash
git checkout main
git pull origin main
git checkout -b feat/08-n-plus-1-problem
```
3. Create the local working folder (not committed yet — it's empty at this point, and stays local-only until it has real code):
```bash
mkdir -p challenges/08-n-plus-1-problem/src
```

**Nothing is pushed yet at this stage.**

---

## DURING the challenge

Work and commit in stages — never a single dump-everything commit. A typical challenge produces 2–4 commits:

```bash
git add challenges/08-n-plus-1-problem
git commit -m "feat(08-n-plus-1-problem): reproduce the naive loop version"

git add challenges/08-n-plus-1-problem
git commit -m "feat(08-n-plus-1-problem): fix with Prisma include"

git add challenges/08-n-plus-1-problem
git commit -m "docs(08-n-plus-1-problem): add README with concept explanation"
```

Push at the end of every session, even if the challenge isn't finished:
```bash
git push origin feat/08-n-plus-1-problem
```
If unfinished at end of session, still commit and push — but be explicit it's WIP:
```bash
git add .
git commit -m "chore(wip): checkpoint — caching still to fix"
git push origin feat/08-n-plus-1-problem
```

---

## AFTER finishing the challenge

1. Make sure the folder has real code, not just a README — this is the check before opening the PR:
```bash
git status
git diff main --stat
```
2. Open the PR:
```bash
gh pr create \
  --base main \
  --head feat/08-n-plus-1-problem \
  --title "Challenge 08 — N+1 problem" \
  --body "Closes #8"
```
3. Self-review before merging:
```bash
git log main..feat/08-n-plus-1-problem --oneline
git diff main
```
4. Merge and clean up:
```bash
gh pr merge --squash   # squash if there were "wip" commits along the way
git checkout main
git pull origin main
git branch -d feat/08-n-plus-1-problem
```
5. Update tracking:
   - Check the box for the challenge in `README.md`
   - Add a line to `TRACKING.md`
6. Tag a milestone once a full category is done:
```bash
git tag -a v1-auth-security -m "6 auth & security challenges completed"
git push origin v1-auth-security
```

---

## Example commit list for a full challenge (reference)

```
feat(08-n-plus-1-problem): reproduce the naive loop version
feat(08-n-plus-1-problem): fix with Prisma include
test(08-n-plus-1-problem): add query count assertion
docs(08-n-plus-1-problem): add README with concept explanation
```

## Weekly Git command rotation (ties into the LinkedIn posting schedule)

| Day | Post type | Git command to practice that day |
|-----|-----------|-----------------------------------|
| Monday | Type 1 — technical explanation | `git log --oneline`, `git blame` on the fixed file, to trace the before/after for the post |
| Tuesday | Type 4 — broad visibility | `git shortlog`, `git diff --stat` for concrete numbers |
| Wednesday | Type 2 — client storytelling | `git tag`, `git show <tag>` to replay a finished challenge |
| Thursday | Type 4 — broad visibility | `git stash` / `git stash pop` if interrupted to write the post |
| Friday | Type 3 — how I work with clients | `git rebase -i` before merging, to keep history clean |

## Golden rules
- No challenge folder without real, working code inside it
- No merge without a PR
- No challenge without an issue
- Never more than 24h of unpushed work
