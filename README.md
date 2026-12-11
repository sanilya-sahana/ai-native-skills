# Claude Code Full-Stack Engineering Skills

A reusable Claude Code skills and instructions starter library for React frontend and Node.js/Python backend projects.

Each top-level package directory is a standalone project example. Copy the selected directory into or use it directly as the target repository root.

## Structure

```text
common/
├── CLAUDE.md
└── .claude/skills/
    ├── coding-standards/SKILL.md
    ├── testing-strategy/SKILL.md
    └── ...

frontend-react-typescript/
├── CLAUDE.md
└── .claude/skills/
    ├── common/
    ├── react/
    ├── typescript/
    ├── vitest/
    └── playwright/

backend-python-fastapi/
├── CLAUDE.md
└── .claude/skills/
    ├── common/
    ├── python/
    ├── fastapi/
    └── pytest/

fullstack-react-python-fastapi/
├── CLAUDE.md
└── .claude/skills/
    ├── common/
    ├── react/
    ├── typescript/
    ├── python/
    ├── fastapi/
    ├── pytest/
    ├── vitest/
    └── playwright/
```

## How to use

1. Choose the root-level directory that matches the target project.
2. Use it directly or copy its `CLAUDE.md` and `.claude/` directory into the target repository.
3. Update project-specific choices in `CLAUDE.md` and the included common coding/testing skills.
4. Treat the files as instructions and checklists, not as a replacement for tests, CI, security review, or human approval.

## Important

- The templates deliberately avoid assuming Express vs NestJS or FastAPI vs Django.
- Do not keep both alternatives active unless the project really uses both.
- Use the package manager and commands already selected by the repository.
- Never invent commands, environment variables, endpoints, or architecture details. Inspect the repository first.
- This repository uses Claude Code's project instruction and skill conventions. Do not keep obsolete `.agents/` copies unless another tool in the workspace explicitly requires them.
