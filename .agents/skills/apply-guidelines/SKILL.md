---
name: apply-guidelines
description: Check completed indevolt-modbus changes against this repository's guidelines and recurring mistakes. Use before handing off or landing work, and after creating a pull request.
---

# Apply guidelines

<!-- workflow: example=apply-guidelines version=2026-12-30 -->

This checks a change against the repository's own rules. It does not replace a
general code review.

## Scope

Review the full change, including staged, unstaged, and new files. Once a pull
request exists, review its whole diff against the base branch.

## Checklist

Check the change against [AGENTS.md](../../../AGENTS.md) and the items below.
Skip items the change does not touch.

- [ ] `enums.py`, `registers.py` and `components.py` match the generator: the
      change is in `docs/registers.json`, and running `script/generate.py` and
      Ruff leaves no diff.
- [ ] New register facts have a source in `docs/sources.json`. Unknown lengths
      or meanings stay catalog-only.
- [ ] Reads do not cross undocumented gaps, and writes check physical bounds
      first, as described in `docs/modeling.md`.
- [ ] The library creates no transport and imports nothing from Home
      Assistant.
- [ ] No release or tag is created unless it was requested.

## Checks

Confirm that the checks relevant to the change passed: the `uv run` commands
in AGENTS.md: format, lint, types and tests.

## Report

Report each issue with its location, observed behavior, and expected behavior.
Report in chat; do not post review comments on the pull request.

When reviewing your own work, fix issues in scope, repeat the affected checks,
and push the fixes to the pull request's branch if there is one. Mention
anything you could not verify.
