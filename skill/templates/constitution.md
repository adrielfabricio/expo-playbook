# <Project Name> Constitution

## Source of principles

This project follows the `expo-playbook` skill (`~/.claude/skills/expo-playbook`), plus the affected repository's `AGENTS.md` and ADRs. Load the skill before specifying, planning or implementing, and read only the chapters its lookup table names for the task. This file points to those sources and does not restate them.

Precedence: cross-project ADRs → project ADRs → expo-playbook → `AGENTS.md` → `docs/` → code.

## Project principles

<Only principles specific to this product that the playbook, `AGENTS.md` and the ADRs do not hold. Delete the section when there are none.>

## Constitution Check

A plan passes when it:

- names the playbook chapters it followed;
- lists the components it reuses or extends, and justifies each new one (chapter 07 § Reuse before you create);
- respects the app's architecture and its one door to data (chapter 02 or 03, and chapter 10);
- records every difference from the playbook in `AGENTS.md` § Deviations, with an ADR when it is an architectural decision;
- plans one commit per spec, and no branch created by Speckit (chapters 17 and 19).

A plan for a repository that is not the app is checked only against the chapters that bind it: 16 for releases and store texts, 17 for git, 18 for docs.

## Governance

A generic rule changes in the playbook, a project rule in `AGENTS.md` or an ADR. This file changes only when the sources or the check above change.

**Version**: 1.0.0 | **Ratified**: YYYY-MM-DD | **Last Amended**: YYYY-MM-DD
