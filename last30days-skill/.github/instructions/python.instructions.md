---
name: 'Python Project Standards'
description: 'Default Python rules for code generation, review, and refactoring in this repository.'
applyTo: '**/*.py'
---
# Python repository standards

- Use Python 3.12 compatible syntax and standard library behavior.
- Keep imports tidy and let Ruff organize imports when possible.
- Prefer explicit types for public functions and non-trivial helpers.
- Keep functions small and testable.
- Add or update pytest coverage when behavior changes.
- Prefer fixes that satisfy Ruff, Black, mypy, and pytest together instead of optimizing for a single tool.