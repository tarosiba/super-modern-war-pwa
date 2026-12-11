# SUPER MODERN WAR PWA v0.9

## Contents
- `index.html`: app hub / launch screen
- `game.html`: game based on SUPER MODERN WAR v0.8
- `editor.html`: separate map editor
- `manifest.webmanifest`: install metadata and shortcuts
- `service-worker.js`: offline app-shell cache
- `icons/`: PWA and iPad home-screen icons

## Important: hosting is required
A service worker and installable PWA require a secure HTTPS origin (or localhost).
Opening these files directly from the iPad Files app / HTML Keep using `file://` does not activate PWA installation or offline caching.

## Recommended iPad setup
1. Upload the complete contents of this folder to an HTTPS static host, keeping the folder structure.
2. Open the hosted `index.html` URL in Safari.
3. Open the GAME and MAP EDITOR pages once while online so the service worker can cache them.
4. In Safari, tap Share -> Add to Home Screen.
5. Launch SUPER WAR from the new home-screen icon.

## Notes
- The PWA cache includes the app shell and both HTML screens.
- Existing game save/load uses browser localStorage. Keep using the same installed app/origin to retain that browser storage.
- The map editor exports scenario JSON; import it in the game's LOAD MAP SCENARIO panel.
- This package does not itself publish a public URL. You must host it on an HTTPS static site first.
