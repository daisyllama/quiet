# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A personal ambient-sound mixer modeled on A Soft Murmur. Each sound has its own volume slider, sounds layer freely, and the mix persists across reloads. It has a single user and is meant to stay small.

## Running

```sh
python3 -m http.server   # then open http://localhost:8000
```

There's no build, package manager, linter or test suite. Use a local server instead of `file://` so audio loading behaves the way it does when hosted. To syntax-check the script, extract the `<script>` block from `index.html` and run `node --check` on it.

## Structure

- `index.html` holds everything: markup, CSS and the script. Keep it as one dependency-free file unless there's a real reason to split it.
- `sounds/` contains the looping audio files, which are not committed. `sounds/SOURCES.md` lists where to get each one (Freesound, CC0). Any attribution notes for downloaded clips go there too.

## How the script works

- The `SOUNDS` array (`{id, label, file}`) is the single source of truth. The grid, the `<audio>` elements and the saved state are all built from it. Adding a sound means adding one entry and one file in `sounds/`.
- Each sound is a track `{id, el, audio, slider}`. `sync(t)` is the only place that applies a slider value: it sets `audio.volume`, toggles the `on` class, and plays when volume > 0 and not paused, or pauses otherwise. Route any new state changes through `sync`.
- The global `paused` flag is controlled by `setPaused()` (the master button). Moving a slider above 0 while paused resumes playback.
- Volumes (0–100) are stored in `localStorage` under `quiet.volumes`, keyed by sound `id`. Renaming an `id` drops that sound's saved volume.
- A restored mix starts paused on purpose, because browsers block audio until the user interacts with the page. `play()` rejections are swallowed, and a missing file shows up through the `error` event as a dimmed (`.missing`) tile.
- Known limit: `<audio loop>` can leave a small gap at the loop point. The `shortcut:` comment in the script marks the fix: switch to a Web Audio `AudioBufferSourceNode` with `loop = true`.

## Scope

Deliberately left out so far: timer, presets, animated mix mode, offline/PWA support, frameworks and a build step. Don't add these unless asked.
