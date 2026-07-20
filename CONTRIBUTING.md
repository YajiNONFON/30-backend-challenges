# Working conventions (solo repo, public)

This repo is worked on solo but treated exactly like a team repo: branches, issues, PRs, review, merge. The goal isn't speed — it's a verifiable trail.

## Commits — Conventional Commits
```
feat(12-db-growing): add table size analysis query
fix(17-double-payment): add unique constraint on idempotencyKey
docs(08-n-plus-1-problem): add concept explanation notes
chore(wip): end-of-session checkpoint — resume tomorrow
refactor(28-rigid-monolith): split routes/services/data-access
test(13-race-condition): add concurrent request test
```

## Golden rule
**Never more than 24h of unpushed work.** Even if incomplete → `chore(wip): ...` and `git push`. The GitHub history (commits + issues + PRs) is the proof of work, not memory.

## What never gets pushed
- Empty folders or placeholder folders with no real code
- A challenge folder for a challenge that isn't finished (work stays on its branch until done — see `docs/WORKFLOW.md`)
