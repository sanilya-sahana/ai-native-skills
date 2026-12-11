---
name: coding-standards
description: Apply project coding standards for general, frontend, and backend implementation.
---

# Project Coding Standards

These are baseline standards. Existing repository conventions and approved architecture take precedence where they do not conflict with security or correctness.

## General

- Use descriptive names and small, cohesive functions/modules.
- Keep functions focused; separate orchestration from business rules.
- Avoid duplication, hidden side effects, unnecessary abstractions, and premature optimization.
- Prefer composition and dependency injection where appropriate.
- Make errors explicit and actionable; do not swallow exceptions.
- Validate data at boundaries and preserve invariants internally.
- Keep configuration outside source code; validate required configuration at startup.
- Add comments for intent, constraints, and non-obvious decisions—not line-by-line narration.
- Keep public interfaces backward compatible unless a breaking change is approved.

## Formatting and static analysis

- Use the repository's formatter, linter, and type checker.
- Do not introduce new formatting or linting tools without agreement.
- Run formatting, lint, type-check, and build commands before completion when available.

## Frontend

- Use TypeScript for application code when the project supports it.
- Use functional React components and hooks.
- Keep UI components focused; extract reusable behaviour only when it improves clarity.
- Separate server state from local UI state.
- Model loading, success, empty, error, and disabled states.
- Use semantic HTML, keyboard support, accessible labels, and visible focus.
- Do not put secrets or authorization decisions in browser code.
- Avoid unsafe HTML injection; sanitize only when rich HTML is an approved requirement.
- Validate forms on the client for usability and again on the server for security.

## Backend

- Keep transport handlers/controllers thin.
- Put business rules in services/domain modules, not route handlers or ORM models by default.
- Use request/response schemas and explicit validation.
- Enforce authentication, authorization, tenant boundaries, and ownership checks server-side.
- Use parameterized queries or safe ORM APIs.
- Define transaction boundaries explicitly.
- Use pagination and bounded query sizes for collection endpoints.
- Avoid leaking stack traces, secrets, internal identifiers, or sensitive data in responses/logs.
- Use structured logs and correlation/request IDs where supported.

## Testing

- Test observable behaviour, not private implementation details.
- Include happy paths, validation failures, permission failures, boundary cases, and regressions.
- Keep tests deterministic; isolate network, clock, randomness, and external services.
- Never use real production credentials or personal data in tests.
- Fix flaky tests rather than retrying them indefinitely.
