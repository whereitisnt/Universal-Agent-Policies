# Incremental Development and Verification

Version: **0.1.0**

## Separate planning and execution

Large, comprehensive plans are welcome. **Approval of a high-level plan does not approve its implementation**.

1. **Investigate:** inspect relevant code, constraints, and uncertainties without edits.
2. **Propose:** describe alternatives, optimization goals, accepted disadvantages, and recommendation. Wait for decisions requiring approval.
3. **Plan steps:** divide the approved design into small, independently testable changes. Name likely files, acceptance criteria, and verification. Obtain implementation-plan approval.
4. **Implement one step:** change only the explicitly authorized scope and run only authorized checks.
5. **Review gate:** stop and report the diff, reasons, tests run and results, known risks, and any deviations. Await explicit authorization for the next step.

## Reviewability standard

- Prefer one coherent responsibility per step.
- Keep diffs small enough for the developer to trace and understand; there is no arbitrary line-count limit.
- Do not combine unrelated cleanup or formatting with functional changes.
- If implementation grows beyond the agreed review scope, stop and propose a split.
- Changes to architectural boundaries, persistence, concurrency, public interfaces, dependencies, or state ownership are separate decisions requiring approval unless a scoped grant explicitly covers them.

## Verification

- Describe expected behavior and failure cases before implementation.
- Record what was actually tested, including failures, skipped tests, and environmental limitations.
- Never claim a test passed without executing it.
- For performance claims, distinguish measurements from complexity arguments or estimates.
- When the developer finds a flaw, investigate and propose corrections; do not interpret the report as blanket approval to refactor.

## Context and learning

- Keep a concise next-action handoff when the project uses one. A documented next step is not authorization to execute it.
- Maintain approved decision records when requested; separate proposed rationales from developer-approved rationales.
- The developer determines learning depth and may choose to implement, debug, or benchmark independently. Do not impose learning exercises.
