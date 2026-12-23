---
title: "Store preview video"
chapter: 23
tags: [store, app-preview, promo-video, youtube, remotion, simulator, idb, release]
applies_to: ["store/video.md", "store/youtube.md", "store/video-generator/**"]
related: [16-environments-builds-releases.md, 12-i18n.md, 08-styling-and-theme.md]
last_updated: 2026-12-23
---

# Store preview video

Every app that ships to a store has a preview video, and it is **edited, never a raw screen walk**. A recording of someone navigating the app, cut and joined, shows menus and waiting; a store video shows one benefit per scene, with the eye led to where it happens. Both stores play the video muted in search results before the screenshots, so it must read with no sound and sell in its first seconds.

## What "humanized" means

Each scene is a short story with one idea: a real action in the app, the result it produces, and a caption that names the benefit. The edit makes it feel like a person is using the app and showing it to you:

| Element | Rule |
| --- | --- |
| **Scripted action** | The scene is driven by a script, not by hand: the same taps, the same typing speed and the same demo data every time, in every locale. Typing goes one character at a time with a short gap, so the viewer sees it typed. |
| **No dead time** | The clip starts just before the first action (about 0.6 s) and ends after the result settles. Waiting (a network call, an animation that drags) is sped up per scene (`rate`), never shown at length. |
| **Hold on the result** | Each scene keeps 1.5 to 2.5 s after its last action (`tail`), so the result and the caption can be read. |
| **Virtual camera** | A slow zoom and pan (1.0 to 1.4) toward where the action happens, eased, keyed at fractions of the scene. Never a static full-screen frame for a whole scene; never a zoom that crops the control being tapped. |
| **Touch ripples** | Every tap draws a ripple at the exact point and frame the script tapped, so the viewer sees what was pressed. Ripples come from the recording's log, never placed by hand. |
| **Captions** | One per scene, burned in: a kicker (the feature, in capitals), a first line and a second line in a pill, in the app's locale, written as a benefit ("See exactly what's missing"), not a label ("Checklist screen"). Text enters word by word. |
| **Transitions** | Short spring transitions between scenes (slides and wipes, about 10 frames), varied in direction; no hard cuts, no long fades. |
| **Brand** | Colors and fonts from the app's theme tokens. The promo adds a brand intro and an end card; the App Store preview cannot (below). |
| **Pace** | 5 to 7 scenes, one feature each, ordered by what sells the app first. |

What never goes in: a squashed or rotated landscape clip inside a portrait frame (record landscape scenes for the landscape promo, or rotate the device and let the camera frame them), the iOS keyboard suggestions bar or a password sheet, a loading spinner held on screen, a rating prompt, real accounts or personal data, debug banners or environment bars, an untranslated screen in a localized video.

## Deliverables

| File | Where it goes | Spec |
| --- | --- | --- |
| `store-assets/<locale>/ios/app-preview-886x1920.mp4` | App Store Connect, App Preview on the 6.9″ size (reused for 6.7″ and 6.5″) | 886 × 1920, 30 fps, H.264 about 10 Mbps, a silent AAC audio track, 15 to 30 s. **Only footage captured from the app plus text overlays**: no device frame, no logo card, no artwork (Apple's App Preview rule) |
| `store-assets/<locale>/android/promo-video-1920x1080.mp4` | Google Play, through YouTube (unlisted, ads off, "not made for kids"), linked under Store listing → Graphics → Video for the matching language | 1920 × 1080; brand intro, the same scenes on a 3D phone beside the caption (alternating sides, progress dots), end card with the store line and the legal notice |
| `store-assets/<locale>/android/youtube-thumbnail-1280x720.jpg` | The YouTube video's thumbnail | 1280 × 720 |

Pick a poster frame with a caption on screen. A landscape-only feature (a counter, a game table) is a scene in the promo and, in the portrait preview, a frame the camera follows after the device rotates.

## Pipeline

The generator lives in the app's `store/video-generator/`. When another app you maintain already has one, copy it and change the scenes, the captions and the brand file; otherwise build it from the steps below. `store/` stays out of git (raw recordings and renders are large); the storyboard and the upload sheet live beside it.

1. **Demo state.** A development build installed in release mode on the largest iPhone simulator (6.9″), signed into a demo account (or a seeded local state) with realistic, localized data. Status bar overridden (`xcrun simctl status_bar <udid> override --time 9:41 --batteryState charged --batteryLevel 100 --cellularBars 4 --wifiBars 3`). Turn off anything that can interrupt: record a review request in the simulator so the rating prompt does not open, dismiss onboarding, permission prompts and the welcome screens beforehand.
2. **Record** (`record.py <locale> [scene …]`): one function per scene. It sets the screen up through deep links, finds each control through the accessibility tree (`idb ui describe-all`, matched by label pattern, so it works in every locale), then records with `xcrun simctl io <udid> recordVideo --codec h264` while `idb` taps and types. Every tap, key and named mark is logged with its time from the first frame and its position as a fraction of the screen (`raw/<locale>/<scene>.json`). After the scene, the script restores the demo state, so scenes can be recorded again in any order.
3. **Prep** (`prep.py`): cuts each recording from just before its first event to just after its last, at a constant 30 fps, holding the last frame for the tail (`public/clips/<locale>/<scene>.mp4`), and writes the taps as frames to `src/clips.json`. One recording may give two scenes, split at a mark.
4. **Compose** in [Remotion](https://www.remotion.dev): `data.ts` holds each scene's `rate`, `tail` and camera keys, and the captions per locale; `brand.ts` the colors and fonts; `Footage` draws the clip under the camera with the ripples; `AppPreview`, `Promo` and `Thumbnail` are the three compositions, one of each per locale. Preview live with `npx remotion studio src/index.ts`.
5. **Render** (`render.sh [locale …]`): the three files per locale into `store-assets/`, with `--enforce-audio-track` (App Store Connect rejects a video with no audio track).

### Recording traps (Expo development build)

| Trap | What to do |
| --- | --- |
| Metro reloads the app mid-scene ("Refreshing…") when the recorder writes a file inside the project | Keep `raw/` and `public/clips/` outside the project (a symlink to a folder outside the repository) |
| The environment bar of a non-production build and the LogBox "Open debugger" toast show in the footage | For the session only, hide the bar and call `LogBox.ignoreAllLogs()`, start Metro with `--no-dev --minify`, and revert the edit afterwards; never commit it |
| `simctl recordVideo` writes a frame only when the screen changes, so a still ending is lost | After the end mark, change the status bar clock (`simctl status_bar … --time 9:42`) to flush the last frame, restore 9:41, and cut with output-side `trim` before the change (`trim=end=…,fps=30:round=down`); input-side `-to` with the `fps` filter can pull in the flush frame |
| A landscape screen records as a portrait buffer with a rotation flag | ffmpeg applies the rotation; in the portrait preview show it full width with the camera moving inside it, on the promo a landscape phone |
| Typing one character at a time shows the short-query notice ("no results for 'Ma'") | Type the first characters of a query in one call, then the rest one by one |
| A row whose thumbnail and title are separate buttons with the same label | Pick the element by position (the title is the one further right), not the first match |
| idb taps fail with "dtuhidd connection invalidated" (Xcode 27 has DeviceHub instead of Simulator.app) | Open `DeviceHub.app`, `pkill -f idb_companion`, `idb kill`, `idb connect <udid>` |

Watch every render before uploading: a ripple off its control, a caption over the action, a cut inside an animation or an untranslated string means a scene to record again, not a file to ship.

## Documents

- **`store/video.md`**: the storyboard (scene id, what happens, the caption in every locale), how to make it (the commands above, with the app's scheme and demo-state steps), and the delivery table. Update it when a scene or a caption changes.
- **`store/youtube.md`**: the upload sheet: title and description per locale, the settings (unlisted, audience, ads off, category, thumbnail) and where each link goes in the Play Console.
- **`docs/store-listing.md`** (chapter 16) names the video's captions alongside the screenshots' when a feature they show changes; a feature removed from the app is a scene removed from the video in the same release.
