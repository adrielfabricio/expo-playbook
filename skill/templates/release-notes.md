# Release Notes

User-facing release notes as published to Google Play ("What's new in this release") and the App Store ("What's New"). Newest version first. Written for the people who use the app, not developers — see [`CHANGELOG.md`](../CHANGELOG.md) for the technical history.

The notes are the product speaking to its users, like an i18n value, so each version has one section per locale the app ships, in that language, the source locale first. Each section opens with one line ("In this update:" / "Nesta versão:", or the first-release line) followed by plain bullets about what a person can do, not how it was built; a fix reads "Fixed: …".

**Hard limit: 500 characters per language**, Google Play's limit for this field; App Store Connect allows 4,000, but one text under the tighter limit goes to both stores unedited. Count with `wc -m` (or the project's store check) before publishing. A version not yet released says so in its heading and gets its date when it is cut. Update this file in the same change that bumps `version` in `app.config.ts`. Never write a note for a version already shipped and closed. The App Store shows no "What's New" for an app's first version, so 1.0.0's notes go to Google Play only.

## X.Y.Z — not yet released

<!-- The heading becomes `## X.Y.Z — YYYY-MM-DD` when the version is cut. One section per locale the app ships. -->

### <Language> (<locale>)

In this update:

- <What a person can now do>
- <What a person can now do>
- Fixed: <what no longer goes wrong>
