# Current implementation and architecture

[Bahasa Indonesia](CURRENT-STATUS.md) · **English** · [Index](README.md)

Code baseline: commit `1d3c14a` before this documentation refresh. Package version 2.0.0, project schema v1. Research, screenshots, test counts and sign-offs in older phase reports are records of their original work, not a new verification of every feature.

## Architecture

```text
src/app → CloverMotionStudio.jsx → workspace / modal / inspector
                         ↓
               core/domain + core/services
                         ↓
              Canvas 2D renderers ↔ Web Audio
                         ↓
            preview / browser media export / JSON
```

- Domain models: stable IDs, scenes, layers, assets, timeline, per-format layouts, effects and vector paths; `projectSchema.js` normalizes serialization; `timebase.js` handles time.
- Services: history, project service, templates and asset registry; staged `localStorage` writes and recovery journal. This is not a server database.
- Renderers: `canvasRenderer.js` unifies graphics, media and motion; `animosRenderer.js` handles perspective projection; `effectCraftRenderer.js` handles procedural backgrounds/FX; `audioEngine.js` handles synthesis and Web Audio DSP.
- UI: `CloverMotionStudio.jsx` wires state and interactions. `AudioWorkspaceView.jsx` and `VideoWorkspaceView.jsx` provide specialized workflows, not native DAW/NLE applications.
- Export: preflight, render/encode services, queue model, manifests and interchange reside in `core/services`; actual handlers are in `CloverMotionStudio.jsx`.

## Export checks before use

| Scenario | What to know |
| --- | --- |
| MP4 and WebM | Default UI codec is VP9 WebM. Handler chooses a browser-supported MIME, may fall back to WebM, but filename/receipt follows the requested format. Check the actual codec and container of the downloaded file. |
| PNG sequence | `renderPngSequence` creates frames, but `handleExportPNG` currently only downloads the first frame when ZIP is selected. Do not rely on it as a complete sequence ZIP. |
| WAV audio | `handleExportAudio` synthesizes a 220 Hz signal with a BPM envelope. It is not a full mix of clips, DSP and imported media. |
| SVG / Lottie / OTIO | `interchangeService.js` exports subsets of the project; not all shaders, DSP, effects and motion are translated. Review the capability map and verify in the target application. |
| Native project | Download JSON and retain original video/audio/image/font files separately where needed for reopening. |
| Video import | `videoDecoderPreflight.js` rejects files >500 MiB and warns above 100 MiB; support depends on browser decoder capabilities. |

## Privacy and deployment

The app implements local editing, a consent gate, an in-memory WebCrypto vault helper and a sandbox/plugin service. The vault has no native OS Keychain integration, and its test fallback is not secure production storage. Local editing needs no API key. Google Fonts are loaded using external CSS; fully offline operation after clearing cache is not assured. Do not commit secrets, private data or restricted media. The historical asset register is a technical inventory of audit inputs, not blanket commercial license clearance.

GitHub Actions runs builds for main pull requests and pushes. A separate workflow publishes Pages on main pushes; merging documentation alone can trigger deployment.

## Verification

```bash
npm ci
node --test src/core/__tests__/*.test.mjs
npm run build
```

During this documentation audit, the local production build and Node tests completed successfully: the runner reported 82 passing tests (including test files that execute internal assertions). Browser E2E export was not tested as part of this documentation-only change. Lint is not a CI step. Test with non-sensitive sample projects and verify actual outputs before claiming production readiness.

Phase reports remain available in the [documentation index](README.md); this summary does not replace them.
