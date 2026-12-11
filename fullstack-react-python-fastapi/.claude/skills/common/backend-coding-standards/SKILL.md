---
name: backend-coding-standards
description: Apply consistent backend API, validation, data access, error handling, and security standards.
---

# Backend Coding Standards

- Keep controllers or route handlers transport-focused.
- Put business rules in services or domain modules.
- Use typed schemas and explicit validation.
- Use parameterized queries or safe ORM APIs.
- Return consistent errors without stack traces or sensitive data.
- Use structured logs and correlation IDs where supported.
- Keep configuration outside source and validate required settings at startup.
