---
name: problem-triage
description: Evidence-driven troubleshooting for software, hardware, network, data, and workflow failures. Use when the user reports a bug, error, intermittent issue, malfunction, regression, or unexplained behavior. Do not use as a substitute for emergency or safety procedures.
---

# Problem Triage

1. Restate the exact object, expected behavior, actual behavior, trigger, frequency, impact, and reproduction conditions.
2. Inspect the current state before changing anything: relevant files, versions, logs, configuration, dependencies, recent changes, and uncommitted work.
3. Protect evidence. Do not clear logs, restart, overwrite, or reset before understanding the impact and authorization.
4. Build the smallest useful dependency / data-flow model.
5. List candidate causes with supporting evidence, contradicting evidence, symptoms explained, test, and risk. Rank by evidence and test cost, not intuition alone.
6. Design tests that distinguish the candidates. Change one variable or one tightly related group at a time.
7. Prefer read-only, offline, simulated, or isolated tests. Obtain approval before affecting production, another person's system, or physical equipment.
8. Fix the best-supported root cause with the smallest change.
9. Run targeted tests and regression tests. For intermittent issues, observe multiple representative failure intervals.
10. Report confidence: confirmed, high confidence, needs validation, or unresolved. Include evidence and limitations.
11. If a similar failure has happened before, propose a test, checklist, script, hook, or monitoring rule to prevent recurrence.

Never claim a root cause based on one correlation or a single passing run. Never reintroduce a fault into production merely to prove causation.
