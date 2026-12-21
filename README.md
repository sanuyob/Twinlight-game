# Twinlight: Echoes of the Emerald Vale — Web Build

This public repository contains the browser-playable Godot 4.8 export of Twinlight. The editable Godot project source remains in the separate private [Twinlight-Godot repository](https://github.com/sanuyob/Twinlight-Godot).

## Play

https://sanuyob.github.io/Twinlight-game/

The game is designed for landscape (16:9) play. On mobile, rotate the device to landscape and allow the WebAssembly game to finish loading.

## Latest controls and character fix

This release fixes the joystick's four directional inputs by using Godot's local touch coordinates, aligns the visible hero with the movement direction, and repairs the walk/run animation tracks so they preserve the imported leg-bone pose. It also includes separate original Solar, Lunar and Storm form/ability/flight sound effects.

## Deployment

GitHub Pages publishes the export files at the root of the `main` branch. This repository contains only the exported browser client; the Godot source remains private.

Source commit deployed: 2d07a90587b63fc76c7ff54c2f9ef99227d88e6b.
