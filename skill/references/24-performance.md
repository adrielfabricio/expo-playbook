---
title: "Performance: measuring frames and keeping screens smooth"
chapter: 24
tags: [performance, fps, reanimated, flashlist, animation, profiling, background]
applies_to: ["src/**"]
related: [07-components-and-design-system.md, 08-styling-and-theme.md, 14-testing.md, 20-gotchas.md]
last_updated: 2026-12-21
---

# Performance: measuring frames and keeping screens smooth

A performance change starts and ends with a number. "It feels faster" is not a result: measure the frame rate on the screen that stutters, change one thing, measure again on the same screen, the same device and the same build, and write both numbers in the change's wrap-up.

## Measure

React Native draws on two threads, and each drops frames for its own reasons:

| Thread | What drops its frames | How to count them |
| --- | --- | --- |
| **UI** (native) | Too many animated views or styles per frame, large shadows and blurs, overdraw, SVG redrawn every frame | Reanimated `useFrameCallback`: one call per drawn frame, `timeSincePreviousFrame` is the frame's length |
| **JS** | Renders, effects and work in event handlers; list cells rendering on scroll | `requestAnimationFrame` loop on the JS thread |

Every app ships a **development-only frame meter** in the shell, off unless `EXPO_PUBLIC_PERF_MONITOR=1`:

- Counts UI frames with `useFrameCallback` and JS frames with a `requestAnimationFrame` loop, in one-second windows.
- Shows `UI nn · JS nn` in a small corner badge (`pointerEvents="none"`, hidden from assistive technology) and logs one line to Metro every five seconds: `[perf] ui avg 59.8 min 58 worst 21ms | js avg 60.0 min 59 worst 18ms`. The Metro line is the number to compare; the badge is for watching while interacting.
- Mounted in the root layout behind `__DEV__ && process.env.EXPO_PUBLIC_PERF_MONITOR === "1"`, so it never ships and never costs a frame when off.
- Its formatting (badge text, report line) lives in a pure utils module with a unit test.

How to read the numbers:

- Measure on the **screen at rest** first (nothing touched for ten seconds), then during the interaction that stutters (a scroll, a tab switch). A screen that loses frames at rest has continuous work that should not be there.
- The simulator is fine for **before / after** on the same machine; absolute numbers come from a release build on a low-end Android device. A development build is slower than release on the JS thread, never faster, so a fix that helps in development helps in release.
- Compare the **min** and **worst** columns, not only the average: a stutter is one long frame.
- For a deeper look, use the React Native DevTools profiler (JS) and Xcode Instruments / Android GPU rendering profile (UI). The frame meter says *whether*; the profilers say *where*.

## Rules that keep frames

- **Continuous animations run only while their screen is visible.** Tabs and stacks keep earlier screens mounted; an infinite animation on each of them keeps running unseen and steals frames from the visible one. Gate it with a hook that combines the navigator's focus (`NavigationContext` `focus` / `blur` listeners, treating "no navigator" as focused so tests need no mock) and `AppState` being active, and `cancelAnimation` the driving shared value when it turns false. Resume from where it stopped.
- **Count the animated nodes of a decoration.** Each `useAnimatedStyle` is evaluated on every frame its dependencies change; fifty decorative cells with three styles each are 150 style updates per frame per mounted screen. Prefer one canvas (Skia) or few nodes for ambient effects, and respect `useReducedMotion` by drawing them still.
- **Static backgrounds are drawn once.** A full-screen SVG pattern is fine if nothing re-renders it; never animate it or put it inside a component that re-renders on scroll.
- **Lists keep one cell height per row.** FlashList v2 grids normalise a row to its tallest cell; a cell whose height changes after it was measured (text wrapping, a border that changes width with state, a conditional line) is laid out with stale heights and overlaps its neighbours. Keep names on one line (`numberOfLines={1}`), give conditional lines a fixed slot, and draw state borders on an absolutely positioned overlay so the border width never changes the content box.
- **A drag that follows the finger runs on the UI thread.** A gesture built with `runOnJS: true` sends every update through the JS thread, so the render the drag itself triggers (a new month, a new page) freezes it mid-gesture. Write the callbacks as worklets that `set` shared values, and report the outcome with `scheduleOnRN`.
- **A grid that changes every cell at once keeps its cells cheap.** A month, a week or a board redraws all its cells on each change: key them by position so they update instead of remounting, compare their fields in `memo`, leave the per-cell animated press (`Touchable`) for a plain `Pressable` with a pressed style, and wrap the change in `startTransition` so the render is sliced instead of blocking the thread.
- Memoised rows, stable `renderItem` and `keyExtractor`, no inline style objects (chapter 07); `expo-image` with a `recyclingKey` for list pictures.

## Recording a result

A change made for performance states, in its wrap-up and in the project's changelog line when users notice it, the screen, the condition (at rest / scrolling) and the before → after numbers from the `[perf]` line. A project that keeps a frame budget for a screen documents it in its `AGENTS.md` gotchas, not here.
