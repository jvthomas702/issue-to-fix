---
name: issue-to-fix
description: Investigate bugs from issue text, stack traces, logs, screenshots, failing tests, or broken user flows. Use when Codex needs to reproduce a problem, isolate the cause, implement a minimal fix, add regression coverage, and verify the result.
---

# Issue To Fix

## Overview

Turn ambiguous bug reports into disciplined engineering work. Prefer evidence over hunches, reproduce before patching, and leave behind a regression barrier when possible.

## Core Workflow

1. Restate the failure in concrete terms.
2. Identify the strongest artifact available: failing test, stack trace, logs, screenshot, issue text, or repro steps.
3. Reproduce the problem locally or create the smallest failing test that captures it.
4. Narrow the search space before editing by tracing the failing code path and inspecting nearby tests and recent changes.
5. Implement the smallest fix that resolves the root cause rather than masking symptoms.
6. Add or update regression coverage close to the failure surface.
7. Run targeted verification.
8. Summarize the root cause, the fix, and the evidence that the fix works.

## Working Rules

- Reproduce first unless the environment makes that impossible.
- Prefer adding a failing test over speculative patching.
- Keep the fix narrow. Avoid opportunistic refactors during bug work unless they are required for correctness.
- Read nearby tests before editing production code. They often encode expected behavior more reliably than issue text.
- Search for the earliest bad assumption, not only the final crash site.
- If the bug spans multiple layers, confirm each handoff with concrete evidence instead of jumping across the stack.
- Preserve unrelated user changes in the worktree.

## Reproduction Strategy

- If a failing test already exists, start there.
- If the issue includes a stack trace, map the top application frames to likely entrypoints and inspect the nearest tests.
- If the issue is only prose, extract exact inputs, expected behavior, actual behavior, and the smallest environment needed to trigger it.
- If the issue is UI-only, use the most deterministic repro available and reduce it to a code-level assertion when practical.
- If reproduction is blocked, state what is missing and create the strongest possible regression artifact from the available evidence.

For a tighter reproduction workflow, read [references/repro-checklist.md](references/repro-checklist.md).

## Root Cause Analysis

- Start from the failing boundary and walk backward to the earliest incorrect state.
- Distinguish trigger, propagation, and impact.
- Treat the trigger as the input or event that activates the bug.
- Treat the propagation as the incorrect assumption, state transition, or transformation.
- Treat the impact as the visible failure.
- Compare the failing path against the nearest known-good path, test, or historical behavior.
- Prefer root causes phrased as violated invariants, not vague statements like "logic bug."
- When recent changes are relevant, inspect them for behavioral drift before rewriting larger areas.

## Fix Strategy

- Patch the narrowest layer that can correctly enforce the intended invariant.
- Avoid fixing the same bug in multiple layers unless defense in depth is explicitly warranted.
- Preserve existing interfaces and behavior outside the bug surface when possible.
- Add comments only when the corrected behavior would otherwise be non-obvious.

## Regression Coverage

- Add the test closest to the broken contract.
- Prefer deterministic assertions over snapshotting broad output.
- Cover the exact edge case that failed, plus one nearby case if it protects the same invariant with little extra cost.
- If no automated test harness is available, capture a clear manual verification recipe.

For verification expectations, read [references/verification-checklist.md](references/verification-checklist.md).

## Output Expectations

When reporting results, include:
- the repro artifact you used
- the root cause in one or two precise sentences
- the minimal fix that was applied
- a plain-language explanation of why that fix addresses the bug
- what verification ran
- any remaining risk, especially if reproduction or full testing was not possible
