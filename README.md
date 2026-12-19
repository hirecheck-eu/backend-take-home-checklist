# Backend Take-Home Pre-Submission Checklist (Java / Spring Boot & Node.js / TypeScript)

Passing the starter tests is the minimum, not the bar. Reviewers of backend take-homes read your code the way they would read a pull request: they look for production habits such as correct money handling, idempotent writes, clear error contracts, safe concurrency, and a project that starts with one command. This repo lists 12 traps that commonly fail review even when every provided test is green, with short before/after examples in Java/Spring Boot and Node.js/TypeScript.

> Want an automated second pass? [hirecheck.eu/check](https://hirecheck.eu/check) runs a free pre-submission check (1/day).

## Contents

- [1. Data integrity & money](#1-data-integrity--money)
- [2. API & error contracts](#2-api--error-contracts)
- [3. Concurrency & reliability](#3-concurrency--reliability)
- [4. Reproducibility & reviewer experience](#4-reproducibility--reviewer-experience-readme--docker--tests)
- [10-minute checklist](CHECKLIST.md)
- [Tools & sample take-homes](#tools--sample-take-homes)

## 1. Data integrity & money

1. **Floating-point money.** `double` / `number` cannot represent 0.1 exactly. Use `BigDecimal` with an explicit scale and `RoundingMode`, or integer minor units (cents) / `bigint`.
2. **No idempotency on writes.** `POST`, webhook and import endpoints get retried. Without an idempotency key (or natural key + unique constraint), retries create duplicates.
3. **`@Transactional` boundary mistakes.** Self-invocation bypasses the proxy; checked exceptions do not roll back by default; holding a DB transaction open during an external HTTP call exhausts the pool and holds locks.

Examples: [Java 01](examples/java-spring/01-idempotency-and-unique-constraints.md) · [Java 02](examples/java-spring/02-transactional-boundaries-and-money.md) · [Node 01](examples/node-typescript/01-webhook-idempotency-and-signature.md)

## 2. API & error contracts

4. **Silent partial failures / 500 on bad input.** Invalid input should return a structured 400/422 (e.g. RFC 9457 `application/problem+json`), not a 500 or a half-applied import.
5. **Leaking internals.** Stack traces, SQL errors and class names in responses. Log them server-side with a correlation id; return a safe message.
6. **Unbounded reads.** `findAll()` / `SELECT *` without pagination or limits. Add `page`/`size` (or cursor) with a max size.

Examples: [Java 03](examples/java-spring/03-validation-and-error-responses.md) · [Node 02](examples/node-typescript/02-input-validation-and-error-handling.md)

## 3. Concurrency & reliability

7. **Check-then-act races.** `if (!exists) insert` is racy under concurrent requests. Enforce with a DB unique constraint, optimistic locking (`@Version`) or `SELECT ... FOR UPDATE`, and handle the conflict.
8. **No timeouts on outbound calls.** Default HTTP clients may wait forever. Set connect/read timeouts; retry only idempotent operations, with backoff.
9. **Leaked resources / no graceful shutdown.** Unclosed streams, pools and servers; `SIGTERM` killing in-flight requests.

Examples: [Java 01](examples/java-spring/01-idempotency-and-unique-constraints.md) · [Java 04](examples/java-spring/04-deterministic-tests-and-timeouts.md) · [Node 03](examples/node-typescript/03-timeouts-and-graceful-shutdown.md)

## 4. Reproducibility & reviewer experience (README / Docker / Tests)

10. **Broken one-command startup.** The reviewer should get green with `docker compose up`, `./mvnw test` / `./gradlew test` or `npm ci && npm test` on a clean machine. Pin runtime versions.
11. **Hardcoded secrets, no `.env.example`.** Commit a `.env.example` with dummy values; never commit real keys or `.env`.
12. **Flaky tests.** Tests depending on `LocalDateTime.now()` / `Date.now()`, random data without a seed, network, or execution order. Inject a `Clock`, use fake timers, isolate state per test.

Examples: [Java 04](examples/java-spring/04-deterministic-tests-and-timeouts.md) · [Node 04](examples/node-typescript/04-deterministic-tests-and-docker.md)

## Tools & sample take-homes

- Free automated pre-submission check: https://hirecheck.eu/check (1 free check/day for Java/Spring Boot & Node.js/TypeScript repos).
- Public sample take-home ZIPs (no signup):
  - Java 21 / Spring Boot: https://hirecheck.eu/sample/hirecheck-sample-securities-import.zip
  - Node 24 / TypeScript: https://hirecheck.eu/sample/hirecheck-sample-node-webhooks.zip

## Contributing

Issues and PRs with additional review-level traps (with a minimal before/after) are welcome.

## License

[MIT](LICENSE)
