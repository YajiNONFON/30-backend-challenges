# 30 Days Backend Challenges

30 real-world backend problems, solved one at a time and documented publicly — authentication, performance, databases, Mobile Money payments, UX, deployment, architecture.

**Stack:** Node.js · TypeScript · PostgreSQL · Prisma

## How this repo works

This repo grows one challenge at a time. A challenge folder only exists **once the challenge is actually solved** — nothing empty or placeholder gets pushed. See [`docs/WORKFLOW.md`](docs/WORKFLOW.md) for the full before/during/after process followed for every single challenge.

## Progress

| # | Challenge | Category | Status |
|---|-----------|----------|--------|
| 01 | Session expires and the user loses their in-progress work | Auth & Security | ☐ |
| 02 | A user can access another user's page by changing the ID in the URL (IDOR) | Auth & Security | ☐ |
| 03 | JWT stored in localStorage — why it's dangerous | Auth & Security | ☐ |
| 04 | The API accepts requests without checking who sent them | Auth & Security | ☐ |
| 05 | Login form with no rate limiting — brute force | Auth & Security | ☐ |
| 06 | Passwords stored in plain text | Auth & Security | ☐ |
| 07 | A page that takes 8 seconds to load on mobile | Performance | ☐ |
| 08 | 50 SQL queries to render a list of 10 products (N+1) | Performance | ☐ |
| 09 | Uncompressed images blowing up data usage | Performance | ☐ |
| 10 | A mobile app recomputing everything on every scroll | Performance | ☐ |
| 11 | Dashboard crashing at 50 concurrent users | Performance | ☐ |
| 12 | A database growing for no clear reason | Database | ☐ |
| 13 | Two users editing the same record — race condition | Database | ☐ |
| 14 | Cascade delete wiping data it shouldn't | Database | ☐ |
| 15 | Search getting slower as the database grows | Database | ☐ |
| 16 | A Mobile Money payment stuck "pending" forever | Payments | ☐ |
| 17 | User charged twice from a double click | Payments | ☐ |
| 18 | Payment confirmed but no order created | Payments | ☐ |
| 19 | Payment webhook failing silently, no alert | Payments | ☐ |
| 20 | A form wiping all data on a single validation error | UX & Forms | ☐ |
| 21 | Submit button clicked 3 times — 3 orders created | UX & Forms | ☐ |
| 22 | App forgets the user after being closed on mobile | UX & Forms | ☐ |
| 23 | Push notification lands on the wrong page | UX & Forms | ☐ |
| 24 | Works locally, breaks in production | Deployment | ☐ |
| 25 | A Friday-night deploy that breaks the whole weekend | Deployment | ☐ |
| 26 | No error logs — impossible to debug in production | Deployment | ☐ |
| 27 | A forgotten env variable exposing API keys publicly | Deployment | ☐ |
| 28 | A monolith that breaks whenever you touch it | Architecture | ☐ |
| 29 | An emergency feature that creates invisible tech debt | Architecture | ☐ |
| 30 | An API with no versioning — one update breaks every client | Architecture | ☐ |

## Repo structure

```
docs/
  WORKFLOW.md        → before / during / after checklist for every challenge
.github/
  ISSUE_TEMPLATE/     → issue template used to open each challenge
  PULL_REQUEST_TEMPLATE.md
challenges/           → created incrementally, one real folder per solved challenge
TRACKING.md           → daily log of work done
```
