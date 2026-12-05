# Photo Studio

The ALDA TEX 1 owner's own phone app for Instagram product photos: brightens photos ("looks"), straighten/zoom/frame, adds an elegant hang-tag price label (Cinzel font), saves full-quality JPEGs through the iPhone share menu.

- Static web app (no build, no server): `index.html` holds all HTML, CSS and JS. `manifest.webmanifest` + icons + `sw.js` make it installable ("Add to Home Screen") and work offline.
- Hosted on GitHub Pages from the `main` branch root.
- Photos never leave the phone. Settings (looks, tag style, recent names) live in the browser's localStorage. The page also still runs as a claude.ai artifact (https://claude.ai/artifact/W1TB5EAFPftmweAKVD9nCq), where it uses the `claude.use('db'|'downloads')` capabilities when present; keep those guarded by `typeof claude`.
- When changing files, bump `VERSION` in `sw.js` so phones pick up the update.
- The owner is not a programmer: explain changes in plain words.
