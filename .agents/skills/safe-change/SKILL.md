---
name: safe-change
description: Safely modify an existing codebase, document, configuration, or workspace while preserving user work. Use before meaningful edits, refactors, configuration changes, migrations, or changes with possible side effects.
---

# Safe Change

1. Confirm the requested end state and acceptance criteria.
2. Inspect applicable instructions, repository structure, relevant files, dependencies, version-control status, existing user changes, and actual runtime state.
3. Determine whether the change is read-only, ordinary reversible, or high-risk / production-impacting.
4. For high-risk actions, explain target, scope, effects, cost, backup, rollback, and wait for explicit approval.
5. Make a timestamped backup before changing already-effective configuration or data, after approval.
6. Keep the diff small. Avoid unrelated refactoring and do not overwrite user changes.
7. After each logical change, inspect the diff and run the narrowest meaningful check.
8. Run full relevant validation before completion. Clearly identify tests not run or skipped.
9. Confirm actual behavior, not merely command success.
10. Record rollback details and any remaining risk.

Never delete, reset, migrate, publish, spend money, change credentials, or modify production systems without the required explicit approval.
