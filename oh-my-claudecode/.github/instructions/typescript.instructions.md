---
name: 'TypeScript Repository Standards'
description: 'Default TypeScript rules for code generation, refactoring, and review in this repository.'
applyTo: '**/*.ts'
---
# TypeScript repository standards

- Preserve or improve type safety; avoid broad ny-based escapes unless there is no safer alternative.
- Keep runtime code, types, and build configuration aligned.
- Reuse existing lint, formatter, and test scripts instead of inventing parallel workflows.
- Update docs or generated outputs when public APIs or commands change.