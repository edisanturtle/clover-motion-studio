<div align="center">
<img src="public/favicon.svg" alt="Clover Motion Studio" width="84" height="84" />

# Clover Motion Studio

**A browser-native creative studio for design, motion, audio, video and event-screen content**

[![CI](https://github.com/edisanturtle/clover-motion-studio/actions/workflows/ci.yml/badge.svg)](https://github.com/edisanturtle/clover-motion-studio/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-16a34a.svg)](LICENSE)

[Bahasa Indonesia](README.md) · **English** · [GitHub Pages demo](https://edisanturtle.github.io/clover-motion-studio/)
</div>

Clover Motion Studio (`clover.motion`), package version **2.0.0**, uses Next.js 16 App Router, React 19, Tailwind CSS 4, Canvas 2D and Web Audio. Editing happens on the user's device; no hosted account backend or database is required to open the workspace.

## Workspaces & capabilities

| Workspace | Capabilities |
| --- | --- |
| Design & Motion | 28 main templates, 12 poster blueprints, layers, typography, brand kits, custom fonts, keyframes, scenes and motion previews |
| Animos | 32 3D-perspective card showcase templates in 10 catalog categories, custom image slots and camera/perspective animation rendered to Canvas 2D |
| EffectCraft | 8 procedural backgrounds, 10 post-processing effects in the FX rack; additional vector path and effect-stack models in the core domain |
| Audio | 24 synthesized tracks, 8 SFX pads, master DSP, track controls and audio analysis; live microphone FFT requires permission |
| Video | FilmCraft workspace for clips, tracks, overlays and preview review; media decoding depends on the browser |
| Review & publishing | 6 ratios (4:5, 1:1, 9:16, 16:9, 4:3, 3:4), 8 social/event presets, format overrides, safe guides, fullscreen and Clean Stage Output |

![Clover Motion Studio editor — historical Phase 3 documentation](docs/screenshots/fase3-editor-advanced-1440x900.png)

*Historical Phase 3 screenshot, not a guarantee of an identical current interface.*

## Run locally

Requirements: Git, Node.js 22 (CI version), npm and a modern Canvas 2D/Web Audio browser.

```bash
git clone https://github.com/edisanturtle/clover-motion-studio.git
cd clover-motion-studio
npm ci
npm run dev
```

Open <http://localhost:3000/>. No environment variables are required for local development. Start in Template Library, select a template, edit scenes/layers, review the timeline, audio and size, then open Export Studio. Save your work via My Projects and download a JSON backup.

## Output and boundaries

| Output | Status |
| --- | --- |
| PNG | Still at the selected ratio/resolution |
| WebM / MP4 | Canvas recording via MediaRecorder; codecs depend on the browser. Choose a supported MP4 codec and verify the downloaded container; fallback may be WebM |
| PNG Sequence | Renderer generates a sequence, but the current UI handler downloads only the first frame rather than a complete ZIP |
| WAV | Current export handler generates a tempo-based synthesized signal, not a full audio-workspace mix |
| Native JSON | `.clovermotion.json` project serialization; do not assume every external media file is bundled |
| SVG, Lottie, OTIO | Limited interchange exports; metadata/animation/FX can be lost depending on the format |

Preflight checks parameters and compatibility; the video path produces a receipt with SHA-256. Neither guarantees the encoder's actual container matches the requested label. Test the downloaded file in the target viewer or editor. See [current implementation status](docs/CURRENT-STATUS.en.md).

## Repository layout

| Location | Responsibility |
| --- | --- |
| [src/app](src/app/) | Next.js shell, page and global CSS |
| [src/components](src/components/) | Editor orchestrator, layout, dialogs, Audio/Video workspaces |
| [src/constants](src/constants/) | Catalogs for templates, fonts, blueprints, audio, Animos and EffectCraft |
| [src/core/domain](src/core/domain/) | Schema, timebase, project/audio/video, layout, vector/effect models |
| [src/core/services](src/core/services/) | Persistence, asset registry, history, animation, audio/video, preflight, export, interchange |
| [src/engine](src/engine/) | Canvas renderer, perspective, post-FX and Web Audio |
| [src/core/__tests__](src/core/__tests__/) | Domain and service tests |
| [design-system](design-system/clover-motion-studio/) & [conductor](conductor/) | Design system and development specifications |
| [docs](docs/) | Documentation index, ADRs, audits, phase reports and boundaries |

## Verify and build

```bash
node --test src/core/__tests__/*.test.mjs
npm run build
npm run start
```

GitHub CI runs `npm ci` and `npm run build` on Node 22. `npm run lint` is also declared in the manifest, but lint and unit tests are not current CI steps. For GitHub Pages, `GITHUB_PAGES=true npm run build` generates `out/` with base path `/clover-motion-studio`. Pushing to `main` triggers Pages deployment; prepare changes on a branch/PR for review first.

## Data, privacy & license

Browser storage uses `localStorage` and a recovery journal; back up projects before clearing site data. Google Fonts in CSS may require network access. A permission gate and web-crypto vault exist as internal services, not evidence of active cloud sync or a native OS Keychain connection. Use non-production test media and credentials; never commit secrets. Code is [MIT-licensed](LICENSE); consult the [asset register](docs/license-asset-register.md) for legal audit history and do not use restricted/hold assets.

## Documentation

[Bilingual index](docs/README.md) · [Current status and architecture](docs/CURRENT-STATUS.en.md) · [Contribution guide](CONTRIBUTING.md) · [Changelog](CHANGELOG.md)
