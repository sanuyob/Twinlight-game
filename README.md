# Twinlight: Echoes of the Emerald Vale — Web Build

The public browser-playable Godot 4.8 build of Twinlight. The editable Godot project source remains in the private [Twinlight-Godot repository](https://github.com/sanuyob/Twinlight-Godot).

## Play

https://sanuyob.github.io/Twinlight-game/

The game is designed for landscape (16:9) play. On mobile, rotate the device to landscape and allow the game to finish loading.

## Loading and performance update

This release replaces the default splash with a custom Figma-designed icy town loading screen featuring the Sun-Riven Wayfinder and Aether Crescent. The artwork is served as a 1536×864 WebP (about 214 KB), with a progress bar tied to Godot's Web loader.

The browser package uses Godot 4.8's standard no-thread WebAssembly template and omits the optional Photon Fusion native Web module. Editor-only files, Blender workbench assets, tests, documentation and WAV masters are excluded. Runtime sound cues use compressed OGG files. A versioned service worker caches the engine, game data, scripts and art as they are downloaded, helping repeat visits load faster and enabling reuse of cached assets offline.

The current core asset payload is approximately 14 MB after gzip compression. First-load time still depends on the user's connection and browser; no fixed 10-second first-load can be guaranteed on a slow mobile network. The repeat-visit cache helps once the first download has completed.

## Gameplay included

- Solo campaign and local co-op.
- Aether Crescent magical polearm with animated celestial details.
- Four-hit weapon chain, chained attacks, airborne strikes and aerial finisher.
- Solar fire, Lunar energy and Storm lightning forms/effects.
- Cinematic Guardian clashes, hit reactions and stagger responses.
- Shrine exploration, vaulting, climbing, wall-running, wall-jumping and slide movement.
- Mobile joystick, camera swipe, WEAPON, PUNCH, FLOW, FORM and elemental ability controls.

The public Web build omits Photon Fusion networking; the Photon GDExtension remains in the private desktop source project. Local co-op is retained in this Web build.

## Source and design

- Godot source: https://github.com/sanuyob/Twinlight-Godot
- Source commit: `29389b0c6afe6ba9d9d78b161f005dc744b5b412`
- Figma loading-screen design: https://www.figma.com/design/wTFJzbBZcQ6NwPlqZ00YOG

GitHub Pages serves this repository's `main` branch root.
