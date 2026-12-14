# Changelog

All notable changes to the expo-playbook. Format based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Added

- Text contrast (chapter 08): a color used as text reaches 4.5:1 on the canvas and the card surface, 3:1 for icons and fills; an accent that fails as text gets its own text tone, which the text primitive reads, with a unit test of the ratio for every palette.
- Local iOS builds need fastlane on the machine (chapter 20): `eas build --local` fails with `spawn fastlane ENOENT` without it.
- One branch per delivery (chapter 17): changes that ship together or were made in sequence share one branch, one commit per change; a separate branch only for work that may ship apart or be reviewed on its own.
- Chapter 24, performance: measure before and after with a development-only frame meter (UI frames from Reanimated `useFrameCallback`, JS frames from `requestAnimationFrame`, a corner badge and a `[perf]` Metro line behind `EXPO_PUBLIC_PERF_MONITOR=1`); continuous animations run only while their screen is focused and the app is active; FlashList grid cells keep one height (one-line names, state borders on an overlay).
- Branching and releases (chapter 17, `rules/core.md`): a new branch starts from the current one when nothing on it is missing from `main`, else from `main`; a version ships through `release/vX.Y.Z`, with its branches merged in with merge commits, squashed into `main` and then deleted with every branch it merged. Chapter 16 points the release commit to that flow.
- Wiring the playbook into `CLAUDE.md` (chapter 18, `SKILL.md`, `rules/core.md`): an agent adds the playbook section to a project's `CLAUDE.md` when it is missing; a workspace of several repositories gets a section that says where the playbook lives and which chapters bind each repository.
- Improving the playbook from an app (chapter 19, `SKILL.md`, `rules/core.md`, `CLAUDE.template.md`): a generic lesson found while working in an app is written into the playbook in the same session, generically, and handed over as its own commit.

- Commit messages are short and direct (chapter 17): the subject alone by default, an optional short scope, a one-line body only when the reason is not obvious.
- Release notes and changelog shape (chapter 16, `templates/release-notes.md`, `templates/CHANGELOG.md`): `## X.Y.Z — YYYY-MM-DD` per version (`— not yet released` before the cut), `### <Language> (<locale>)` per locale with the source locale first, one opening line and plain bullets, no App Store notes for a first version; changelog groups without blank lines and link references from `commits/main` before the first tag.
- `expo-playbook` skill: 23 chapters (`skill/references/00`–`22`), always-on rules (`skill/rules/`) and templates for `CLAUDE.md`, `AGENTS.md` and the canonical config files.
- `expo-audit` skill (`/expo-audit`): a conformance scan (`skill-audit/scripts/audit.mjs`, markdown / `--json` / `--ci` / `--write`) plus judgment checks, writing an actionable report to the app's `docs/audits/`.
- MIT license.
- Chapter 22, security and app hardening: the client is public and the server is the boundary; a Tier 1 every app meets (secure storage, backup rules, R8 on with the Gradle heap it needs, verified links for anything carrying a secret, least permissions, Sentry without PII, restricted Google keys) and a Tier 2 for apps with money or health data (app integrity, RASP, when not to pin certificates, release hygiene), with the Supabase checks the client depends on and how to verify a release.
- Markdown convention: never hard-wrap prose (chapter 18, `rules/core.md`), checked by `scripts/check-links.mjs` in this repository and by `/expo-audit` in apps; every playbook document follows it.
- Reuse before you create (chapter 07, `rules/core.md`, `rules/speckit-policy.md`): before a plan or a change adds a component, look for an existing one by what it does. Feature-based apps search `shared/ui/` and the features' `components/`; layered apps search the whole flat `components/` folder, not only its barrel. Extend the existing component when the adaptation is small and generic, and create a new one when the adaptation would bring business rules into it. A plan names what it reuses and justifies each new component.
- Conditional JSX (chapter 07, `rules/core.md`, `SKILL.md`): render-or-nothing is always `{cond && <X />}`, never `cond ? <X /> : null`, and a component's own `return` keeps `null`. The left side must be a boolean: guard strings, numbers and `ReactNode` with a comparison when the absent value is specific (`count > 0 &&`), or with `!!` when empty also means absent (`!!error &&`).
- `scripts/install.sh` (links both skills) and `scripts/check-links.mjs` (link, anchor, import and frontmatter checks).
- Positions taken: single `@/` alias; a public UI barrel for screens and hooks with direct paths inside the UI folder; utils as default namespace objects re-exported as `xUtils`; file layout with helpers above their callers and effects before `return`; a relaxed component triad; `styles.ts` default-exporting `StyleSheet.create` or a `createStyles(theme)` factory; strict TypeScript plus four extra flags on new projects; one design-system vocabulary and token naming; English in the repository, with app locales and conversation language declared per project.
