> **Always applies.** The non-negotiables of every Expo app, and the Definition of Done.

# expo-playbook core

## Before you write code

1. Read the project's `AGENTS.md`: stack, domain rules, and its **Deviations** section (the only places it is allowed to differ from the playbook).
2. Load the **`expo-playbook` skill** and read the chapter for the area you touch (its `SKILL.md` has the lookup table). Do this before planning, not after.
3. Before creating a component, whether in a plan or in code, look for an existing one that does the job. Look in `shared/ui/` and the features' `components/` in a feature-based app, and in the whole flat `components/` folder in a layered one, not only its barrel. Extend it when the change is small and generic (a variant, a prop, multiple selection). Create a new one when the change would bring business rules into it. Details: ch. 07 § Reuse before you create.
4. Compose screens from shared components that own their layout: a pattern written inline a second time becomes a `shared/ui` component and the first caller is migrated with it; spacing and alignment of a row's parts live in the component, never in the caller; sections are spaced once, by the screen's container. Compare the finished screen with a neighbouring one before calling it done. Details: ch. 07 § Compose screens from shared pieces.
5. Ask the human when a requirement is ambiguous or a rule conflicts with the task.

Precedence: cross-project ADRs → project ADRs → expo-playbook → project `AGENTS.md` → project `docs/` → code. An undeclared difference from the playbook is drift: fix the code, not the rule.

## Non-negotiables

- `src/app/` holds routes and `_layout` files only. Dependencies flow downward; nothing imports `app/`. Feature-based apps: another feature only through its `index.ts` (never `export *`), and `npm run check:arch` stays green.
- Data access has one door (repositories / `data/` modules). Screens and components never import a backend SDK, AsyncStorage or a repository.
- One alias: `@/` (+ `@/assets/*`). kebab-case files and folders. Hooks `use-x.ts` with a named export. Utils are default-namespace objects re-exported as `xUtils`.
- TypeScript `strict`; no `any`, no `!`, no `enum`; `function` declarations for named functions; arrows only for inline callbacks and object attributes.
- All text through `Typography` + i18n keys (in every locale file); no hex, font size or spacing literal outside the theme; `styles.ts` default-exports `StyleSheet.create` (or `createStyles(theme)` for dynamic themes); no style objects created during render.
- Never `Alert.alert` — `useDialogStore` + `DialogHost`. One-off feedback is a toast.
- Interactive elements: `accessibilityRole` + translated `accessibilityLabel`; status never by color alone; touch targets ≥ `MIN_TOUCH_TARGET`.
- Conditional JSX is `{cond && <X />}`, never `cond ? <X /> : null` (a ternary only for two real branches). The left side must be boolean: guard strings, numbers and `ReactNode` with a comparison or `!!` (`count > 0 &&`, `!!error &&`).
- Every data surface handles loading, error and empty; never surface a raw backend message.
- Server state with a cache is never mirrored into Zustand. `create<T>()((set) => …)`.
- react-hook-form only with `Controller`; Zod at trust boundaries only; validation messages are i18n keys.
- Long lists use FlashList v2 (no size-estimation props) with memoised rows. Images use `expo-image`.
- Sentry is imported only by the monitoring module; `sendDefaultPii: false`.
- Comments: none by default. The only comment allowed is a JSDoc docstring in English directly above a **function, component, hook or class**, and only when the code cannot say it (a non-obvious constraint, a complex business rule). Never on types, interfaces, fields, constants, object members or barrel exports, and never inside a body (no inline or trailing `//`): move what matters into the docstring of the function that applies it. Exceptions: tool pragmas (`@jest-environment`, `@ts-expect-error` with its reason) and generated-file banners. Never an inline `eslint-disable`: a lint exception goes in the ESLint config, scoped by `files`. Never cite Speckit artifacts.
- Markdown: never hard-wrap prose — one line per paragraph, list item or blockquote.
- Do not commit, push, tag, build for stores or deploy unless asked — hand over the commands.
- Branches: one branch per delivery (changes that ship together or were made in sequence share it); one change is one commit — a feature or spec is one commit with its code, tests, CI and docs, never split by kind (`feat` + `fix` + `ci` + `docs`), and the version bump is the separate `chore(release)` on the release branch; start it from the current branch when nothing on it is missing from `main`, else from `main`; a version ships through `release/vX.Y.Z`, squashed into `main`, and its merged branches are deleted (chapter 17).
- Commit messages: Conventional Commits, short and direct (subject ≤ 72 characters, usually no body, at most one short line), no attribution trailers or planning IDs; an Expo SDK upgrade is `chore(deps): upgrade to Expo SDK NN` (chapter 17).
- Do not bump a dependency as a side effect; `npx expo install` for Expo packages.

## Definition of Done

```bash
npm run check:lint      # then always:
npm run format:write    # expo lint rewrites package.json with spaces
npm run check:types
npm run check:arch      # feature-based apps
npm run test:unit
npm run check:unused    # knip; validate each hit
```

Then keep the docs in sync, run the dead-code sweep, add an `[Unreleased]` line to `CHANGELOG.md` for a user-facing feature (added, changed or removed) or a fix, and for nothing else, improve the playbook when the change taught something every app should do (chapter 19, with its own commit), and end with a short wrap-up: what changed, docs touched, what was removed vs kept, what is untested on a device, and the commit commands.

Reply to the human in the language `AGENTS.md` declares; code, commits and committed docs stay in English.
