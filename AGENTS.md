# AGENTS.md

This file provides guidance to AI agents when working with code in this repository.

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

- The `SOUNDS` array (`{id, label, file}`) is the single source of truth. The grid, audio tracks and saved state are all built from it. Adding a sound means adding one entry and one file in `sounds/`.
- Each sound is a track `{id, file, el, slider, loop, loading, failed, source, gain}`. `sync(t)` is the only place that applies a slider value: it updates the `GainNode` (with a quadratic `v * v` curve), toggles the `on` class, and starts or fades out playback when volume > 0 and not paused. Route any new state changes through `sync`.
- Audio uses the Web Audio API (`AudioBufferSourceNode` + `GainNode`), which gives real per-track volume control on iOS and gapless looping. `load(t)` lazily fetches and decodes a track on first play, and `prepareLoop(buf)` trims near-silent MP3 padding and bakes an equal-power crossfade in place using `loopStart`/`loopEnd`.
- The global `paused` flag is controlled by `setPaused()` (the master button). Moving a slider above 0 while paused resumes playback.
- Volumes (0–100) are stored in `localStorage` under `quiet.volumes`, keyed by sound `id`. Renaming an `id` drops that sound's saved volume.
- A restored mix starts paused on purpose, because browsers block audio until the user interacts with the page. `AudioContext` is created/resumed on the first user gesture, and a missing or undecodable file shows up as a dimmed (`.missing`) tile.

## Scope

Deliberately left out so far: timer, presets, animated mix mode, offline/PWA support, frameworks and a build step. Don't add these unless asked.
