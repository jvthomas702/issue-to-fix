# Reproduction Checklist

Use this checklist when the issue is underspecified or when reproduction is taking too long.

## Extract the Minimal Bug Statement

Capture these fields before changing code:
- input or triggering action
- expected behavior
- actual behavior
- first observable failure point
- environment constraints

## Choose the Strongest Repro Artifact

Prefer artifacts in this order:
1. existing failing automated test
2. new minimal failing automated test
3. deterministic CLI or API command
4. manual UI path with exact steps
5. log or stack-trace guided reasoning when execution is blocked

## Shrink the Scope

- Reduce the input to the smallest failing example.
- Remove unrelated setup until the failure disappears.
- Identify whether the issue depends on ordering, timing, nullability, parsing, persistence, or stale state.
- Check whether the failure reproduces in only one code path or across multiple entrypoints.

## Repro Exit Criteria

A reproduction is good enough when at least one of these is true:
- a test fails for the right reason
- a command or request fails deterministically
- a manual flow reproduces reliably with exact steps
- the environment prevents execution, but the failing contract is encoded in a regression test or precise verification note
