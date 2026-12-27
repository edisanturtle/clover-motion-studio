# Contributing to Clover Motion Studio

[Bahasa Indonesia](CONTRIBUTING.id.md) · **English** · [Documentation](docs/README.md)

## Set up

```bash
git clone https://github.com/edisanturtle/clover-motion-studio.git
cd clover-motion-studio
npm ci
npm run dev
```

Use Node.js 22 as in CI. Create a feature branch from main. Keep unrelated work out of the diff and do not commit local credentials, imported media, generated builds or private data.

## Where changes belong

| Change | Location |
| --- | --- |
| Main template | `src/constants/templateCatalog.js` (`TEMPLATE_CATALOG` → `STUDIO_TEMPLATES`) |
| Poster layout / graphic asset | `src/constants/graphicAssets.js` (`POSTER_LAYOUT_BLUEPRINTS`, asset catalog) |
| 3D showcase | `src/constants/animosTemplates.js` and `src/engine/animosRenderer.js` |
| Effects | `src/constants/effectCraftEffects.js`, effect models/services and renderer |
| Procedural audio | `src/constants/audioTracks.js` (`DEMO_TRACKS`) and `src/engine/audioEngine.js` |
| Schema/timebase/persistence | `src/core/domain` & `src/core/services` |
| UI interaction | `src/components` |

Keep data catalogs declarative. Changes to project data must respect schema normalization, stable IDs, history, storage and format variants. Add or extend focused tests for new behavior. For render/output changes, verify actual output instead of relying on a preview or a filename.

## Check and submit

```bash
node --test src/core/__tests__/*.test.mjs
npm run build
```

Run `npm run lint` as appropriate; it is not an existing CI step. Test affected interactions in a browser and record limitations. Only add media with verified usage rights. Use Conventional Commits (`feat:`, `fix:`, `refactor:`, `docs:`, `chore:`) and open a scoped pull request with a summary, test evidence and known remaining risks. Main pushes deploy GitHub Pages; don't bypass review for live changes.

See [AGENTS.md](AGENTS.md) for repository engineering guidance and [current status](docs/CURRENT-STATUS.en.md) for implementation boundaries. Keep both README language versions aligned when behavior changes.
