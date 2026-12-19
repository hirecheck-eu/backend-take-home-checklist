# 10-Minute Pre-Submission Checklist

Copy this into your take-home PR description or notes and tick it off before you zip/push.

## Data & money
- [ ] Money uses `BigDecimal` (explicit scale + `RoundingMode`) or integer minor units — no `double`/`float`/`number` arithmetic
- [ ] Write endpoints (POST, webhooks, imports) are idempotent (idempotency key or natural key)
- [ ] Uniqueness is enforced by a DB constraint, not only by an `exists` check
- [ ] Transactions are short; no external HTTP calls inside a DB transaction
- [ ] `@Transactional` is on public methods called through the proxy; `rollbackFor` set where checked exceptions matter

## API & errors
- [ ] Invalid input returns 400/422 with a structured body (field + message)
- [ ] No stack traces, SQL or internal class names in responses
- [ ] Not-found returns 404, conflicts return 409
- [ ] List endpoints are paginated with a max page size
- [ ] Batch/import behaviour on partial failure is defined and documented

## Concurrency & reliability
- [ ] Concurrent duplicate requests were considered (test or note)
- [ ] Outbound HTTP clients have connect + read timeouts
- [ ] Retries only on idempotent operations, with backoff and a cap
- [ ] Streams/connections closed (try-with-resources / `finally`)
- [ ] Graceful shutdown on SIGTERM

## Tests
- [ ] Time is injected (`Clock` / fake timers); no raw `now()` in logic under test
- [ ] Tests pass in any order and in isolation
- [ ] At least one test for each edge case in the task spec (empty, duplicate, invalid, boundary)
- [ ] No network calls to real services in tests

## Reviewer experience
- [ ] Fresh clone → one command to run and one to test, both in the README
- [ ] Runtime versions pinned (Java/Node version, wrapper, lockfile committed)
- [ ] `.env.example` present; no real secrets, no `.env` committed
- [ ] `docker compose up` works if Docker is provided
- [ ] README has: assumptions, trade-offs, what you'd do with more time
- [ ] No dead code, commented-out blocks, debug prints or TODOs you don't explain
- [ ] Git history is clean and the repo contains no build output (`target/`, `build/`, `node_modules/`, `dist/`)
