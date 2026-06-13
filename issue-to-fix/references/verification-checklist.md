# Verification Checklist

Use this checklist after patching and before closing the task.

## Minimum Verification

- Run the failing test or the new regression test.
- Run the smallest nearby test scope that could reveal collateral breakage.
- Confirm the original bug no longer reproduces.

## Additional Verification

Use one or more when the change affects shared logic:
- sibling tests in the same module
- the nearest integration or end-to-end test
- typecheck or lint if the repo relies on it for correctness
- one manual smoke test across the affected user flow

## Report the Outcome Clearly

State:
- what failed before
- what passes now
- what did not get tested
- any residual risk or assumptions
