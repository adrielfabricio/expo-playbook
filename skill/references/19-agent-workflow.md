---
title: "Agent workflow: Definition of Done, Speckit, skills"
chapter: 19
tags: [agents, definition-of-done, speckit, skills, plugins, workflow]
applies_to: ["**"]
related: [00-principles.md, 15-tooling-and-config.md, 17-git-and-collaboration.md, 18-documentation-system.md]
last_updated: 2026-12-23
---

# Agent workflow

## Before writing code

1. Check that the project's `CLAUDE.md` references the playbook; add the reference when it does not (chapter 18 § Wiring the playbook into `CLAUDE.md`). Read the project's `AGENTS.md` (stack, domain rules, deviations). In a multi-repo workspace, read the workspace map first, then the repository's guide, and work **from inside that repository**.
2. Load this playbook and read the chapters for the area you will touch (SKILL.md § Lookup).
3. If a stack-specific skill applies (Expo Router, `@expo/ui`, Firebase, Supabase, Drizzle, EAS), load it by name before planning against that library — and read the versioned Expo docs for the SDK in use.
4. Ask the human when a requirement is ambiguous or a rule seems to conflict with the task.

## Definition of Done

Run, in this order, from the repository root:

```bash
npm run check:lint      # expo lint — rewrites package.json, so:
npm run format:write    # always after check:lint
npm run check:types
npm run check:arch      # feature-based apps
npm run test:unit
npm run check:unused    # or npx knip; validate every hit before deleting
```

Then:

- **Docs in sync** — would `AGENTS.md`, the project's docs or the playbook mislead the next agent? Fix the canonical document in the same change ([`rules/keep-docs-in-sync.md`](../rules/keep-docs-in-sync.md)).
- **Dead-code sweep** — change-local first, then repo-wide ([`rules/dead-code-sweep.md`](../rules/dead-code-sweep.md)).
- **CHANGELOG** — a user-facing feature (added, changed or removed) or a fix adds a line under `[Unreleased]`; nothing else does (chapter 16).
- **Playbook feedback** — did the change teach something every app should do? Then improve the playbook in the same session (§ Improving the playbook).
- **Wrap-up note** — what changed, docs touched, what was removed vs intentionally kept, anything untested on a device, and the exact commit commands for the human (one block per repository, the playbook included when it changed), written after rereading chapter 17 § Branches and § What one commit holds: one commit per change, the release commit apart.

A failing check is reported with its output, never hidden. A step that was skipped (offline knip, no device for notifications) is said explicitly.

## Improving the playbook

The playbook improves from the apps that use it. When an implementation or a fix in an app shows something that should hold for every app, the agent edits the playbook in the same session, without waiting to be asked. Examples are a library or platform trap, a convention that worked better, a broken template or config, a check the audit could make, or a rule that misled the agent.

- **What qualifies:** something true for any Expo app that follows the playbook. Something that names the app's domain, its data or its decisions stays in the app (`AGENTS.md`, an ADR, `docs/`). A deliberate difference from the playbook in one app is a deviation in its `AGENTS.md`, not a playbook change.
- **Where:** in the playbook clone that `~/.claude/skills/expo-playbook` links to. Put a trap in chapter 20, a convention in its chapter and in `rules/` when it is always-on, and a mechanical check in `skill-audit/scripts/audit.mjs`. Write it generically: no app names, paths or domain terms.
- **How:** update the chapter's `last_updated`, keep `rules/` and `SKILL.md` consistent with the chapters, add a line under `[Unreleased]` in the playbook's `CHANGELOG.md`, and run `node scripts/check-links.mjs` in the playbook repository.
- **Commit:** the playbook change is its own commit in the playbook repository, separate from the app's, in the shape of chapter 17, usually `docs: <what the playbook now says>` (`feat`/`fix` for the skills' scripts). The agent hands the human the commands in their own block, as for any other repository:

```bash
cd "$(dirname "$(realpath ~/.claude/skills/expo-playbook)")"
git add -A && git commit -m "docs: <what the playbook now says>"
```

## Conformance audit

`/expo-audit` (skill `expo-audit`) checks a whole app against this playbook: a mechanical scan (`~/.claude/skills/expo-audit/scripts/audit.mjs <dir>`, also `--json`, `--ci`, `--write`), then judgment checks by chapter. It writes `docs/audits/expo-audit-YYYY-MM-DD.md` in the app — one checkbox per issue with the fix, the chapter and every `file:line` — and changes nothing else. Run it before a release, after a large refactor, or when adopting the playbook. Declared deviations in `AGENTS.md` are reported as declared, not as drift.

**Resolving a report:** work the items in order, one per change; confirm each evidence line (they are heuristics), fix, run the Definition of Done, tick the box, and re-run the scan. Large items become their own spec. Whether `docs/audits/` is committed is the project's choice.

## Speckit

Spec-driven work uses GitHub Spec Kit (`specify` CLI, skills `speckit-*`).

| Setup | Where |
| --- | --- |
| Multi-repo product (a workspace folder holding several repositories) | `.specify/` and `specs/` at the **workspace root**, outside every repository; spec paths written with the repository prefix (`apps/mobile/src/…`) |
| Single repository | `.specify/` and `specs/` inside the repository, **gitignored** |

Rules (always-on version: [`rules/speckit-policy.md`](../rules/speckit-policy.md)):

- **No git integration.** Speckit never creates or switches branches, never commits. Feature identity is `.specify/feature.json` (`feature_directory`) and `specs/NNN-slug/`. Git hooks in `.specify/extensions.yml` stay `enabled: false` (or the git extension is removed).
- **Order:** `speckit-constitution` → `speckit-specify` → `speckit-clarify` → `speckit-plan` → `speckit-tasks` → `speckit-implement`, with `speckit-analyze` / `speckit-checklist` / `speckit-converge` as checks along the way.
- **Constitution:** the playbook plus the project's `AGENTS.md` and ADRs play that role. The constitution file points to them instead of restating them; the plan's Constitution Check checks against them (§ The constitution).
- **Spec sizing:** one spec per item of the project's build order or backlog. A spec that sprouts sub-features is split, not widened.
- **Implementation** runs the repository's own Definition of Done and always-on rules.
- **Nothing from Speckit leaks** into code, comments, identifiers, config or committed docs.
- Keep the Spec Kit version aligned across workspaces; upgrade it deliberately with the CLI.

### The constitution

`CLAUDE.md` loads the playbook in every session; `.specify/memory/constitution.md` makes the Speckit commands check a plan against it. A project that uses Speckit has both.

- **New project:** copy [`templates/constitution.md`](../templates/constitution.md) and fill the project's name, principles and dates.
- **Existing constitution:** compare it with the template before the first Speckit command of a session. It needs three things: the `expo-playbook` skill as the source of principles, the precedence order, and the Constitution Check items. Add only what is missing, keep the project's own principles, update its version and amendment date, and list the edit in the wrap-up. When nothing is missing, change nothing.
- **A principle that repeats or contradicts the playbook:** do not delete it. Show it to the human, who decides between a pointer to the playbook and a deviation in `AGENTS.md`.

## Skills and plugins inventory

Install each skill **once, at the narrowest scope that covers every project that needs it**. Copies of the same skill in several projects drift and multiply context.

| Scope | What | How |
| --- | --- | --- |
| **User (all projects)** | Expo / EAS skills (`expo-router`, `expo-ui`, `expo-native-ui`, `expo-upgrade`, `eas-app-stores`, `eas-workflows`, `expo-dev-client`, …) | Plugin `expo@claude-plugins-official` (source `expo/skills`), enabled in `~/.claude/settings.json` |
| User | `claude-md-improver` | Plugin `claude-md-management@claude-plugins-official` |
| User | `react-native-best-practices` (Callstack), `git-commit`, `create-agentsmd`, `create-readme` | Skills CLI, global (`npx skills add <owner/repo> -g`) |
| User | **expo-playbook** (this skill) and **expo-audit** | Symlinks `~/.claude/skills/expo-playbook` and `~/.claude/skills/expo-audit` → the playbook clone (`scripts/install.sh`) |
| **Project (by stack)** | Firebase (`firebase-basics`, `firebase-auth-basics`, `firebase-firestore`, `firebase-security-rules-auditor`, …) | Skills CLI in the project (`skills-lock.json`), only in Firebase apps |
| Project | Supabase (`supabase`, `supabase-postgres-best-practices`) | Skills CLI in the project, or plugin `supabase@claude-plugins-official` in the project's `.claude/settings.json` |
| Project | `drizzle` | Skills CLI in the project, only in apps with a local DB |
| **Workspace** | `speckit-*` | Generated by `specify init` with the engine in `.specify/` |
| Workspace | Site/marketing skills (`frontend-design`, `landing-page-design`, `seo-audit`) | At the root of the workspace that holds the site |

A skill that does not apply to the stack (Firebase skills in a Supabase or SQLite app) is removed, not kept "just in case". The project's `CLAUDE.md` lists which stack skills it relies on.

## Conversation

Reply to the human in the language the project's `AGENTS.md` declares (§ Conversation language). Code, commits, identifiers and committed docs stay in English.
