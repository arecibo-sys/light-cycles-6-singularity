# 💠 Light Cycles 6 — Singularity

A neon Tron-inspired light-cycle arena battle, fully playable in the browser. Ride your bike across a glowing grid, leave an unbreakable light trail, and box in rival AI riders until they crash — no downloads, runs entirely locally in a single file.

**Play it live: [https://arecibo-sys.github.io/light-cycles-6-singularity/](https://arecibo-sys.github.io/light-cycles-6-singularity/)**

## Features

- Six games in one hub — cycles arena plus bonus modes (escape, tank, hunt, discs), selectable from the main menu
- Singularity-themed arena: toxic neon palettes, bloom trails, wireframe grid floor
- Rival AI riders with escalating difficulty tiers
- Touch controls (auto-detected) plus full keyboard controls for desktop
- Quality auto-scaling based on device memory and core count — runs smoothly on phones, tablets and desktops
- Built-in speech-free audio via Web Audio API with a mute-friendly default (speech only on devices that support it)
- Preferences saved locally (look, bike, size, palette, difficulty) with in-memory fallback

## Tech

- Single-file HTML: Three.js (WebGL) rendering + Web Audio API, zero network calls
- Responsive layout with touch and keyboard input paths
- Companion iOS/iPadOS app wraps the same game in a WKWebView via a custom URL scheme (not in this repo)

## Design

Neon-on-black sci-fi aesthetic — cyan/magenta trails, bloom glow, wireframe floor — with smooth animations and a clean, modern HUD.
