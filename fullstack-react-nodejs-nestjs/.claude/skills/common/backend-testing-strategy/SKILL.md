---
name: backend-testing-strategy
description: Plan and implement backend unit, integration, contract, database, and API security tests.
---

# Backend Testing Strategy

- Unit-test business rules independently from HTTP and persistence.
- Integration-test routes, validation, authorization, transactions, migrations, and external adapters.
- Use an isolated database or rollback/rollback-reset test infrastructure.
- Cover happy paths, invalid input, permissions, boundaries, and dependency failures.
- Never use production credentials or personal data in tests.
