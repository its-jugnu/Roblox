# Roblox Shorts Studio

A browser-based 3D story-to-video tool. This is a fan-made creative tool, not
Roblox Studio or a Roblox game engine. It does not execute Luau, edit `.rbxl`
files, or publish Roblox games. The original source attribution and notices
remain in `roblox-studio.html`.

## Run it

Serve the repository over HTTP or HTTPS; opening the HTML directly as a `file:`
URL will not enable service workers or reliable local project storage.

```sh
python3 -m http.server 8000
```

Open `http://localhost:8000/`. The root page links to the studio. Installable
PWA behavior requires a secure context (HTTPS or localhost). GitHub Pages can
serve the repository root directly.

## Existing studio capabilities

`roblox-studio.html` remains the original single-file application and keeps its
story format and rendering pipeline:

- Story code is edited between the `SHOT START` and `SHOT END` markers. It
  defines `LINES`, `SECONDS`, `CAST`, `MAKE`, and `SHOTS`; the existing builder
  validates these declarations and reports scene/story checks.
- The Three.js engine builds characters, animals, props, environments, camera
  motion, lighting, captions, and visual effects. The rendered vertical
  composition remains 1080 × 1920.
- Voiceover files are decoded locally in the browser, synchronized with the
  story, and mixed with generated sound effects for preview/export.
- MP4 export uses MediaBunny, WebCodecs when available, and the original
  H.264/WASM fallback. Keep the tab open while rendering.
- The renderer composites a Three.js scene through the existing render passes
  into the fixed-resolution canvas. Preview playback may lower render quality
  to keep up; export explicitly restores full quality.
- The mobile layout adds touch-sized controls, a fullscreen viewport, and
  two-finger pinch-to-zoom without changing exported dimensions.
- Projects can be created, saved, restored, renamed, duplicated, and deleted.
  Story code and the selected voiceover file are stored in IndexedDB on the
  current device. Project names and the active project identifier use
  localStorage. Browser storage can be cleared or limited by the device.
- A service worker caches the local application shell and offers user-approved
  updates. It does not cache the remote rendering dependencies or promise
  offline 3D rendering/video export.

### Original control and event audit

| Existing control/event | Existing behavior |
| --- | --- |
| Paste story | Opens the story-code dialog. |
| Build it | Removes optional Markdown fences, checks for `LINES`, `SECONDS`, `CAST`, and `SHOTS`, syntax-checks the code, then replaces the marked story section and opens the generated app document. `MAKE` remains optional. |
| Cancel | Closes the story dialog without changing the app. |
| Add voiceover (`file` change) | Decodes the selected audio locally and rebuilds timing/captions. |
| Play preview | Stops an active preview, or mixes voiceover and generated sound effects and renders the timeline. |
| Timeline (`seek` input) | Stops preview and renders the selected time. |
| Download video | Guards against duplicate exports, runs the MP4 pipeline, downloads the resulting Blob, and reports success or failure. |
| Copy checklist | Copies the story validation notes to the clipboard. |
| Global `error` / `unhandledrejection` | Shows story/error details in the existing status area. |

The original engine is organized around reusable geometry/material helpers,
scene baking and resource sharing, character/animal construction and pose
animation, reusable props and environment builders, `buildShots`/`timeShots`,
camera framing and validation, `drawWorld`/`frame`, audio synchronization and
mixing, then `exportMp4` and `ready`. Story scene generation reads `LINES`,
`SECONDS`, `CAST`, optional custom builders in `MAKE`, and the ordered `SHOTS`
array; shot data includes the place/time, actors and motion, props, camera,
captions, effects, and sound cues. These integration points and the original
markers are retained.

## Runtime dependencies

The original import map pins Three.js `0.169.0`, its addons, MediaBunny
`1.66.8`, and the matching AAC encoder. Video export can additionally load
`h264-mp4-encoder` `1.0.12` as its fallback. Montserrat is loaded from Google
Fonts and material textures from Poly Haven. These assets are remote; the 3D
engine, textures, and video export require network access.

## Project files

- `roblox-studio.html` — original app, plus the mobile layout and local project
  manager. Keep story markers and existing engine code intact.
- `index.html` — root entry point.
- `manifest.json`, `service-worker.js`, `assets/icons/icon.svg` — PWA shell.

The project manager saves the story section and optional voiceover; generated
MP4 files and transient renderer/audio buffers are not stored as project data.
The existing story builder still opens its generated document through a Blob
URL; PWA installation and offline-shell caching apply to the hosted app URL.
