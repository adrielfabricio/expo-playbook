---
title: "Environments, builds and releases"
chapter: 16
tags: [eas, environments, app-config, env-vars, secrets, builds, versioning, changelog, release-notes, stores]
applies_to: ["app.config.ts", "eas.json", ".env.example", "CHANGELOG.md", "docs/release-notes.md", "docs/store-listing.md", "package.json"]
related: [13-errors-and-observability.md, 15-tooling-and-config.md, 17-git-and-collaboration.md, 18-documentation-system.md, 23-store-preview-video.md]
last_updated: 2026-12-23
---

# Environments, builds and releases

## App config

- **`app.config.ts`** (TypeScript, dynamic) — an invalid key is a type error instead of a silently ignored line, and identity can branch on the environment. A static `app.json` is legacy.
- The environment comes from **`APP_ENV`** (set per EAS profile in `eas.json`, falling back to `EAS_BUILD_PROFILE`, then `development`). `app.config.ts`:
  - sets the identity per environment when internal builds must install beside the store app (`name`, `scheme`, `ios.bundleIdentifier`, `android.package` with a `.dev` suffix);
  - writes `extra.appEnv`;
  - **fails closed** for production when a required production value is missing or points at the dev backend (throw with a message naming the EAS environment to fill).
- The app reads the environment through **`expo-constants`** (`Constants.expoConfig?.extra?.appEnv`) in one helper (`getAppEnv()`), never `process.env.APP_ENV` — only `EXPO_PUBLIC_*` vars are inlined into the bundle.
- `owner` and `extra.eas.projectId` are written in the config, not read from env: EAS CLI does not read `.env`.
- `ios.config.usesNonExemptEncryption: false` (or `ITSAppUsesNonExemptEncryption`) when the app only uses HTTPS, so builds are not held at export compliance.
- Permissions: declare what is used; list in `android.blockedPermissions` what dependencies would merge in but the app must not request (check the generated manifest for `tools:node="remove"`).
- Values that cannot import tokens (splash/background colors) repeat the token; the config function's docstring names it.

Template: [`templates/app.config.ts`](../templates/app.config.ts).

## Env vars and secrets

- Client-exposed vars need the **`EXPO_PUBLIC_`** prefix. Anything without it is build-time only and must never reach the bundle.
- `.env` is gitignored; **`.env.example`** is the template listing every variable with a comment. An app with no secrets has no `.env` at all — do not introduce one without need.
- EAS Environment variables per profile (`development`, `preview`, `production`). Production secrets never go to non-production environments.
- Visibility: a value a **local** build needs (e.g. `SENTRY_AUTH_TOKEN` for source maps) is `sensitive`, not `secret` — `secret` never reaches `eas build --local`.
- Never commit signing material (keystores, `.p8`, Play service accounts, export options). Firebase config files (`google-services.json`, `GoogleService-Info.plist`) are **not** secrets and may be committed at the project root when native Firebase needs them at config evaluation; override their path per environment with a non-public env var.

## EAS profiles

```json
{
	"cli": { "version": ">= 21.0.0", "appVersionSource": "remote" },
	"build": {
		"development": { "distribution": "internal", "environment": "development", "android": { "buildType": "apk" }, "env": { "APP_ENV": "development", "SENTRY_ENVIRONMENT": "development" } },
		"production": { "autoIncrement": true, "environment": "production", "android": { "buildType": "app-bundle" }, "env": { "APP_ENV": "production", "SENTRY_ENVIRONMENT": "production" } },
		"production-apk": { "extends": "production", "android": { "buildType": "apk" } }
	},
	"submit": { "production": { "ios": { "ascAppId": "<id>" }, "android": { "track": "internal", "releaseStatus": "draft" } } }
}
```

- `development` is an internal **release** build installable from a link (add `developmentClient` only when you want a dev client). `production` is the store build; `production-apk` is for sideloading only — an APK is never a store artifact.
- Add `preview` only when there is a distinct QA backend.
- `appVersionSource: "remote"` + `autoIncrement`: **build numbers are EAS's**; never hand-edit them.
- In a development profile meant for devices, `SENTRY_DISABLE_AUTO_UPLOAD=true` so a rejected source-map upload never kills the build.

Template: [`templates/eas.json`](../templates/eas.json).

## Local builds (no build quota)

```bash
npm run build:local:ios       # IPA → build/artifacts/<app>-ios.ipa (macOS)
npm run build:local:android   # AAB → build/artifacts/<app>-android.aab
npm run build:local:apk       # APK → sideload only
npm run upload:ios            # eas submit --path … → App Store Connect / TestFlight
npm run upload:android        # eas submit --path … → Play internal track, draft
```

`eas build --local` cannot `--auto-submit` (the CLI refuses it); chain the build and the upload script instead (`npm run build:local:ios && npm run upload:ios`). A hosted build can (`eas build --profile production --platform all --auto-submit`), at the cost of build quota. `build/` is gitignored and overwritten every run. Both paths need `eas login`. When the local `.env` points at dev, wrap production `eas` commands so the production EAS environment is authoritative (e.g. a `scripts/eas-prod.mjs` behind `npm run eas:prod -- <args>`). A native module change needs a new build, never an OTA update.

## Versioning and release

- `version` in `app.config.ts` follows **SemVer**: a fix bumps the patch, a new capability the minor. It is the version people see; one version may carry several builds.
- **`CHANGELOG.md`** follows [Keep a Changelog 1.1.0](https://keepachangelog.com/en/1.1.0/), in **English**, for developers: entries under `## [Unreleased]`, groups in the order `Added`, `Changed`, `Deprecated`, `Removed`, `Fixed`, `Security`; each entry says in one or two sentences what changed and its effect. Only user-facing features (added, changed or removed) and fixes go in, a performance problem users noticed included. UI and copy polish, refactors, tooling, CI, docs and dependency bumps stay out. Until a version has reached a store, changes edit that version's `Added` entries. Sub-bullets group the entries of one large change; a group's list has no blank lines inside it. Link references sit at the end: `[unreleased]` points at `compare/vX.Y.Z...HEAD`, or at `commits/main` before the first tag, and each cut version gets its own (`compare/` from the previous tag, `releases/tag/v1.0.0` for the first).
- **`docs/release-notes.md`** holds the stores' "What's new" text: user-facing, in the app's locales (every locale the app ships), **≤ 500 characters per language** (Play Console's limit), counted with `wc -m`. Never write a note for a version already shipped and closed. Its shape is fixed so people and scripts read it the same way ([template](../templates/release-notes.md)):
  - `## X.Y.Z — YYYY-MM-DD` per version, newest first; a version not yet cut reads `## X.Y.Z — not yet released`.
  - `### <Language> (<locale>)` per locale (`### Português (pt-BR)`), the source locale first; a script that sends the notes to a store (EAS Metadata, a store check) takes the locale from the parentheses.
  - One opening line ("In this update:", or the first-release line), then plain bullets about what a person can do; a fix reads "Fixed: …". No code blocks, no internal names.
  - The App Store has no "What's New" for an app's first version: 1.0.0's notes go to Google Play only.
- **Cutting a version is one commit**, `chore(release): X.Y.Z`, that renames `[Unreleased]` to `[X.Y.Z] - YYYY-MM-DD`, opens a fresh `[Unreleased]`, updates compare links, bumps `version` (and any README badge), and adds the release notes. It is made on the `release/vX.Y.Z` branch, which is squashed into `main` and then deleted with the branches it merged (chapter 17 § Release branches), so build from the commit that lands on `main` and tag that commit `vX.Y.Z` after the upload, then push the tag: a tag made on the branch is orphaned by the squash merge. A problem found before the upload is fixed on `main` and rebuilt under the same version. A tag is never moved; once a version has shipped, a change to the code is a new patch version.
- Store review prompts (`expo-store-review`) are asked only after a positive moment, through one service with explicit rules (minimum opens, days, spacing, yearly cap) — never on launch or from a screen directly.

## Store listing

Every app that ships to a store keeps **`docs/store-listing.md`** ([template](../templates/store-listing.md)): the text pasted into App Store Connect and the Play Console, versioned with the code that it describes. It holds, per locale the app ships:

- **App Store:** name (30), subtitle (30), keywords (100, comma-separated, no spaces, no word repeated from name or subtitle), promotional text (170), in-app purchase name and description; **Google Play:** title (30) and short description (80); the **full description** (4,000, one text for both stores). Each field carries its count against the store's limit (`n/limit`).
- The **brand and ASO rules** the texts follow (third-party trademarks used only nominatively, what each store indexes, which fields need a new version to change: name, subtitle and keywords do; promotional text does not).
- The answers to the **store forms** with the reason for each: App Store age rating and App Privacy, Google Play Data safety and content rating, and the target audience.
- The **review notes** block for App Review Information (4,000) and the Play access instructions: what is new, demo accounts, how to reach each gated feature, permissions and why, external services, in-app purchases.

It changes **in the same change** as the code whenever what a user can do or see, a permission, the data collected or a third-party service changes (the always-on keep-docs-in-sync rule), so the stores never describe an app that no longer exists. Store copy describes only what the app does. Images, videos and generated upload files (screenshots, a Play listing CSV) are derived from it and may stay out of git; regenerate them when the text changes. Before an upload, compare the version's entries in `CHANGELOG.md` with the release notes and the listing. The preview video follows [chapter 23](23-store-preview-video.md): an edited video with scripted scenes, camera, touch ripples and captions, never a raw screen recording.

## Legal pages

Privacy policy, terms and support are published outside the app (a site repository or Markdown rendered to Cloudflare Pages), linked from the app's profile/settings and sign-up screens and from the store listings. Their URLs are constants (or `EXPO_PUBLIC_*`) that must match the stores' listings. They describe exactly what the app does and what monitoring receives (chapter 13).
