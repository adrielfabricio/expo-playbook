---
title: "Git and collaboration"
chapter: 17
tags: [git, commits, branches, releases, pull-requests, conventional-commits, multi-repo]
applies_to: ["**"]
related: [00-principles.md, 16-environments-builds-releases.md, 19-agent-workflow.md]
last_updated: 2026-12-23
---

# Git and collaboration

## Agents do not commit

- **Nothing is committed, pushed, tagged, deployed or published unless the human explicitly asks.** No `git add`, `git commit`, `git push`, `git tag`, `eas build`/`submit`, `firebase deploy` or `wrangler deploy` on the agent's initiative.
- At the end of a change, hand the human the exact commands, one block per repository.
- Never `git init` a workspace folder that holds several repositories — it would nest them.
- Speckit never creates or switches branches ([`rules/speckit-policy.md`](../rules/speckit-policy.md)).

## Branches

`feature/*`, `fix/*`, `chore/*`, `docs/*` for work, `release/vX.Y.Z` for a version. Names are kebab-case after the slash (`feature/deck-sharing`). `main` is production-ready; there is no `develop` branch, the release branch plays that role for one version.

### Where a new branch starts

**One branch per delivery, not per change.** Work that ships together, or that was done in sequence in one session, goes on **one** branch with one commit per change (§ What one commit holds); do not open a branch for each fix or feature inside it. A separate branch is for work that may ship in a different release or be reviewed on its own.

Start from the branch you are on when nothing on it is missing from `main`, or when the new work depends on it or ships in the same release. Do not go back to `main` first just to branch. Otherwise start from `main`, so the new branch does not carry unrelated work into another release.

```bash
git fetch origin
git log --oneline origin/main..HEAD        # empty → nothing here that main lacks
git switch -c feature/yyy                  # from the current branch
git switch -c feature/yyy origin/main      # when the current branch carries other work
```

A branch made from another one carries its commits: merge both into the same release, or rebase the new one onto `main` before it goes into a different release.

### Release branches

A version ships through one `release/vX.Y.Z` branch and one pull request into `main`:

1. Create `release/vX.Y.Z` from an up-to-date `main`.
2. Merge every branch that goes into the version into it with a merge commit (`git merge --no-ff feature/xxx`), so the release keeps each change's history. Resolve conflicts there, not on `main`.
3. Add the `chore(release): X.Y.Z` commit on the release branch (version bump, `CHANGELOG.md`, release notes, chapter 16).
4. Open the pull request `release/vX.Y.Z` → `main` and **squash** it, with `chore(release): X.Y.Z` as the subject: `main` gets one commit per version.
5. Build from that commit on `main` and tag it `vX.Y.Z` after the upload (chapter 16).
6. Delete the release branch and every branch merged into it, locally and on the remote. A squash merge leaves them looking unmerged, so `git branch -d` refuses: check each one is in the release pull request, then force it.

```bash
git switch main && git pull
git branch -D release/vX.Y.Z feature/xxx fix/zzz
git push origin --delete release/vX.Y.Z feature/xxx fix/zzz
git fetch --prune
```

A branch that was not merged into the release stays, and is rebased onto the new `main` before it goes into the next one.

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
- **Short and direct.** The subject alone is the default. Add a body only when the reason is not obvious from the subject, and then **one short line**. What changed in detail lives in `CHANGELOG.md` and the docs the commit carries, not in the message. No multi-paragraph bodies, no bullet lists.
- The scope is optional and short (`feat(decks): …`, `fix(auth): …`); leave it out rather than invent one.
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

### What one commit holds

**One change is one commit.** A change is one unit of work as it was asked and planned: a feature (one spec, one backlog item), one fix, one dependency upgrade. Its commit carries everything that unit needed: code, tests, config, CI, i18n and **the docs it was written against** (`docs/`, ADRs, `AGENTS.md`, `CLAUDE.md`, `.claude/rules/`).

- **Never split a change by kind.** A feature that also fixes a bug it uncovered, adds a CI job and writes an ADR is still one `feat:` commit, not `feat` + `fix` + `ci` + `docs`. Its subject names what the user or contributor gets; a one-line body may name the rest.
- **Docs never travel apart from their code.** A `docs:` commit is for a documentation-only change, never for the docs of a feature committed beside it.
- **The version is not part of the change.** The version bump, `CHANGELOG.md` move to `## [X.Y.Z]` and release notes are the `chore(release): X.Y.Z` commit on the release branch (§ Release branches). A file that carries both (the new scripts and the `version` in `package.json`) is split with `git add -p`.
- **Several commits on one branch** only when the delivery holds several changes that were asked or planned apart (two backlog items, a fix requested separately in the same session).
- Before handing the commands, reread this section; do not reuse a commit plan written earlier (in a task list or a plan).

- In a multi-repo workspace, a change touching two repositories is **two commits**, one per repository, and the side others depend on ships first (deploy the API/Worker or publish the site page before the app build that relies on it reaches the stores).
- **The version belongs to the app.** `release/vX.Y.Z`, `chore(release): X.Y.Z` and the tag exist only in the app's repository. The API, the site and other companions do not follow its number: their branch, pull request and squash subject name what changed there, unless that repository versions itself, and then with its own number.
- Attribution trailers follow the project's own rule when it has one.

## Pull requests

- Roughly **≤ 400 lines changed** (excluding generated files). Past that, reviewers skim. A release pull request is the exception: it lists the branches it merges, and each of them was the size to review.
- Description: what changed, why, how to test; list the docs touched.
- Checks pass before review, not during.
