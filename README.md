# Issue To Fix

A Codex skill that turns bug reports, stack traces, and failing tests into reproduced, verified fixes.

`issue-to-fix` is a Codex skill for turning vague bug reports, stack traces, failing tests, and broken user flows into verified fixes.

It teaches a disciplined workflow:
- reproduce the issue before patching
- narrow the likely cause with targeted code search
- implement the smallest reasonable fix
- add regression coverage
- verify the result and summarize the root cause clearly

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

## Repository Layout

- `issue-to-fix/SKILL.md`: main skill instructions
- `issue-to-fix/agents/openai.yaml`: Codex UI metadata
- `issue-to-fix/references/`: focused checklists loaded only when needed

## License

MIT
