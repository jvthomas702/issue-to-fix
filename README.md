# Issue To Fix

A Codex skill that turns bug reports, stack traces, and failing tests into reproduced, verified fixes.

`issue-to-fix` is a Codex skill for turning vague bug reports, stack traces, failing tests, and broken user flows into verified fixes.

It teaches a disciplined workflow:
- reproduce the issue before patching
- narrow the likely cause with targeted code search
- implement the smallest reasonable fix
- add regression coverage
- verify the result and summarize the root cause clearly

## Why Use This Instead Of Just Asking Codex To Fix It

Codex can already fix bugs. This skill is useful because it makes bug-fixing behavior more consistent and more disciplined.

Without a skill, Codex may still solve the issue, but it is more likely to jump straight to a likely patch, skip a good repro, or return a fix with weaker verification.

This skill pushes Codex to:
- reproduce before patching
- prefer a failing test over a guess
- isolate the earliest bad assumption
- make the smallest reasonable fix
- add regression coverage
- explain the root cause and verification clearly

Use it when you want a bug fix that is easier to trust, review, and maintain.

## What This Skill Actually Does

When triggered, the skill tells Codex to:
1. Restate the bug in concrete terms.
2. Find the strongest artifact available, such as a failing test, stack trace, logs, or issue text.
3. Reproduce the failure or create the smallest failing test possible.
4. Trace the failing path before editing code.
5. Implement the narrowest fix that solves the root cause.
6. Add or update regression coverage.
7. Verify the result.
8. Report the root cause, the fix, and any remaining risk.

## What You Get Back

A good run of this skill should produce more than a patch. It should also explain:
- what the actual bug was
- how it was reproduced
- what the root cause turned out to be
- what was changed to fix it
- what test or verification proves it now works
- what risk remains, if anything could not be fully tested

That means the output is useful for both the person writing the fix and the person reviewing it later.

## Example

User prompt:

```text
Use $issue-to-fix to investigate this failing test:

Expected: users with expired trials should be marked inactive
Actual: they remain active after the nightly sync

Failure:
AssertionError: expected false but received true
at syncTrialStatus (billing/sync.ts:148)
at nightlyJob (jobs/nightlyBillingSync.ts:52)
```

Expected style of result:

```text
Root cause: trial expiration was compared using string values instead of normalized dates, which caused some expired accounts to remain active.

Fix: updated billing sync to compare parsed timestamps before assigning account status.

Verification:
- reproduced with the existing failing test
- added regression coverage for expired and active trial cases
- ran the billing sync test file successfully

Residual risk:
- downstream reporting paths were not exercised
```

## When To Use It

This skill is especially helpful when:
- the issue report is vague
- the bug spans frontend, backend, or data boundaries
- the repo is large and easy to patch incorrectly
- you want regression protection, not just a quick guess
- multiple people will use Codex and you want a repeatable quality bar

## Install

Copy the `issue-to-fix` folder into your Codex skills directory, typically `~/.codex/skills/`, so the final path is:

```text
~/.codex/skills/issue-to-fix
```

If you clone this repository directly into your skills directory, make sure the cloned folder itself is named `issue-to-fix`.

## Trigger Examples

- "Investigate this failing test and fix it"
- "Here is a stack trace, find the root cause"
- "Turn this GitHub issue into a repro and patch"
- "This endpoint regressed after a refactor, track it down"
- "Explain the bug, the fix, and the verification clearly"

## Repository Layout

- `issue-to-fix/SKILL.md`: main skill instructions
- `issue-to-fix/agents/openai.yaml`: Codex UI metadata
- `issue-to-fix/references/`: focused checklists loaded only when needed

## What The Skill Changes In Practice

Think of plain Codex as a smart engineer and this skill as a bug-investigation playbook.

The skill does not give Codex brand-new intelligence. It gives Codex stronger default behavior for bug work, especially when the problem is messy, underspecified, or easy to patch incorrectly.

## License

MIT
