---
name: testing-strategy
description: Design and execute full-stack test coverage across static checks, unit, integration, contract, browser, and non-functional testing.
---

# Full-Stack Testing Strategy

## Goals

Prove that user-visible behaviour, business rules, API contracts, data integrity, security controls, and critical workflows work as intended.

## Test layers

1. **Static checks:** formatter, linter, type checker, dependency/security checks.
2. **Unit tests:** isolated functions, components, services, domain rules, validators.
3. **Integration tests:** API + database, repositories, queues, cache, and external-service adapters.
4. **Contract tests:** request/response schemas, status codes, compatibility, generated OpenAPI where applicable.
5. **End-to-end tests:** critical user journeys across browser, API, and backend.
6. **Non-functional checks:** performance, accessibility, security, resilience, and migration safety where relevant.

## Frontend test strategy

- Unit/component: Vitest (or existing Jest) + React Testing Library.
- Browser E2E: Playwright.
- Test user interactions and accessible roles/names rather than component internals.
- Cover loading, success, empty, error, validation, disabled, and permission-dependent states.
- Mock at network boundaries; do not mock the component's own logic.
- Add regression tests for fixed defects.

## Backend test strategy

- Python: Pytest; use the framework's test client and isolated test database.
- Node.js: existing Jest/Vitest test runner; use Supertest or framework-native HTTP testing where applicable.
- Unit-test domain/business logic independently from HTTP and persistence.
- Integration-test routes, validation, authentication/authorization, database transactions, migrations, and external adapters.
- Use disposable databases/containers or isolated schemas. Never point tests at production.
- Test error mapping, pagination, filtering, idempotency, concurrency-sensitive behaviour, and rate limits where relevant.

## Test data and isolation

- Use factories/builders and minimal fixtures.
- Reset or roll back database state between tests.
- Use deterministic clocks, IDs, and random seeds when practical.
- Stub external systems at adapter boundaries; include a small number of sandbox contract tests if available.
- Do not put secrets or real personal data in fixtures or snapshots.

## Minimum coverage for each feature

- Happy path.
- Invalid/missing input.
- Authentication and authorization cases.
- Boundary and empty cases.
- Failure/timeout behaviour for dependencies.
- Regression case for the reported defect.
- Data persistence and side effects, if applicable.

## Quality gates

Configure numeric coverage thresholds based on the repository's baseline and risk. Do not invent a threshold during a task. Prefer changed-line coverage and critical-module thresholds over chasing a single global percentage.
A change is not complete merely because coverage increased. Review test quality and meaningful assertions.

## Pull request / completion report

Report:

- Tests added or updated.
- Exact commands executed.
- Pass/fail/skip counts where available.
- Coverage result if collected.
- Checks not run and why.
- Known risks or manual verification still required.
