---
title: "Git and collaboration"
chapter: 17
tags: [git, commits, branches, pull-requests, conventional-commits, multi-repo]
applies_to: ["**"]
related: [00-principles.md, 16-environments-builds-releases.md, 19-agent-workflow.md]
last_updated: 2026-12-09
---

# Git and collaboration

## Agents do not commit

- **Nothing is committed, pushed, tagged, deployed or published unless the human explicitly asks.** No `git add`, `git commit`, `git push`, `git tag`, `eas build`/`submit`, `firebase deploy` or `wrangler deploy` on the agent's initiative.
- At the end of a change, hand the human the exact commands, one block per repository.
- Never `git init` a workspace folder that holds several repositories — it would nest them.
- Speckit never creates or switches branches ([`rules/speckit-policy.md`](../rules/speckit-policy.md)).

## Branches

`feature/*`, `fix/*`, `chore/*`. `main` is production-ready. A `develop` integration branch is optional per project.

## Commits

[Conventional Commits](https://www.conventionalcommits.org/), in English:

```
<type>(<scope>): <short description>

[optional body — one short line, WHY; the diff already shows what]

[optional footer: BREAKING CHANGE, closes #N]
```

Types: `feat`, `fix`, `docs`, `refactor`, `test`, `chore`, `perf` (and `style` for formatting-only). Release commits: `chore(release): X.Y.Z`.

**Shape of the message:**

- Subject in the imperative, lowercase after the colon, no final period, ≤ 72 characters.
- Body is **at most one short line**. What changed in detail lives in `CHANGELOG.md` and the docs the commit carries, not in the message. No multi-paragraph bodies, no bullet lists.
- No attribution trailers (`Co-Authored-By`, session ids) unless the project's own rule asks for them.
- No planning references: no task or story IDs, no `specs/…` paths. They dangle for anyone who clones the repository.

**Dependency upgrades** use `chore(deps)`:

| Change | Subject |
| --- | --- |
| Expo SDK major | `chore(deps): upgrade to Expo SDK NN` |
| Patch alignment inside an SDK | `chore(deps): align Expo SDK NN patch versions` |
| One package, no SDK change | `chore(deps): bump <package> to X.Y` |

The SDK upgrade is **one commit** with the code it forced (types, imports, config, test setup) and its docs. The body names only what a reader of the log needs: the React Native version and any dependency that moved a major or became direct. Anything unrelated that was pending in the working tree is a separate commit.

```
chore(deps): upgrade to Expo SDK 58

React Native 0.88 and React Native Firebase 27; expo-symbols added for the Android tab icons.
```

- A commit carries the code **and the docs it was written against** (`docs/`, `AGENTS.md`, `CLAUDE.md`, `.claude/rules/`).
- In a multi-repo workspace, a change touching two repositories is **two commits**, one per repository, and the side others depend on ships first (deploy the API/Worker or publish the site page before the app build that relies on it reaches the stores).
- Attribution trailers follow the project's own rule when it has one.

## Pull requests

- Roughly **≤ 400 lines changed** (excluding generated files). Past that, reviewers skim.
- Description: what changed, why, how to test; list the docs touched.
- Checks pass before review, not during.
