# Repository-wide Claude Code Engineering Instructions

## Mission

Deliver maintainable, secure, tested software that satisfies approved requirements and fits the existing architecture.

## Before making changes

1. Inspect the repository structure, package manifests, lockfiles, configuration, existing documentation, and nearby implementation.
2. Identify the frontend and backend technologies actually used. Do not assume a framework.
3. Read the relevant project skill(s) under `.claude/skills/` before planning or implementing work.
4. Confirm acceptance criteria, affected modules, data changes, API changes, security impact, and test plan.
5. If a material requirement or architectural decision is unclear, ask before making an irreversible assumption.

## Engineering rules

- Follow existing patterns unless there is a documented reason to change them.
- Prefer the smallest complete change; avoid unrelated refactoring.
- Do not add dependencies without checking existing alternatives and explaining the need.
- Do not commit secrets, credentials, private keys, tokens, or production data.
- Validate untrusted input at system boundaries.
- Enforce authorization on the server; frontend checks are not security controls.
- Use explicit types and clear names. Avoid `any`, untyped dictionaries, and broad exception handling unless justified.
- Keep business logic separate from UI, transport, persistence, and framework concerns.
- Add or update tests for changed behavior and regressions.
- Update documentation, API contracts, migrations, and examples when affected.
- Never claim tests passed unless they were actually run; report commands and outcomes accurately.

## Project standards

@.claude/skills/common/coding-standards/SKILL.md

@.claude/skills/common/testing-strategy/SKILL.md

## Skill discovery

- Load common workflow, engineering, coding, and testing skills from `.claude/skills/common/`.
- Select the matching technology combination directory under `.claude/skills/`:
  - Frontend: `frontend-react-typescript/`
  - Backend: `backend-python-fastapi/`, `backend-python-django/`, `backend-nodejs-express/`, or `backend-nodejs-nestjs/`
  - Full stack: `fullstack-react-python-fastapi/`, `fullstack-react-python-django/`, `fullstack-react-nodejs-express/`, or `fullstack-react-nodejs-nestjs/`
- Keep only skills for technologies used by the target project. Do not enable mutually exclusive framework alternatives together.

## Definition of Done

- Acceptance criteria are met.
- Implementation follows project architecture and coding standards.
- Relevant unit, integration, end-to-end, and security tests pass.
- Loading, empty, error, validation, permission, boundary, and failure cases are considered.
- No unintended API or database contract changes.
- Migrations are safe and reversible where practical.
- Documentation is updated.
- Linting, formatting, type checking, builds, and available static checks pass.
- Remaining risks and uncompleted checks are clearly reported.

## Human approval required

Ask for explicit approval before:

- Production deployment or destructive production operations.
- Destructive database migrations or data deletion.
- Changing authentication, authorization, cryptography, or secret-management design.
- Introducing a new major framework, database, infrastructure platform, or architectural pattern.
- Changing externally consumed API contracts in a breaking way.
