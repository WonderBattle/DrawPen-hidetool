# Copilot — Project context for DrawPen 🔎

## Short summary
- DrawPen is an Electron screen-annotation app (repo fork of `https://github.com/DmytroVasin/DrawPen`).
- Dev workflow: `npm install` → `npm start` (dev) → `npm run make` / `npm run package` (build installers).
- Main tooling: Electron (electron-forge), Node 20 (CI), GitHub Actions for build/release.

---

## Important files & locations
- `README.md` — high-level description, installation, keybindings.
- `CONTRIBUTING.md` — local dev steps and packaging tips.
- `RELEASE_PROCESS.md` — canonical release steps (update changelog, `npm version`, push tags, publish).
- `CHANGELOG.md` — change history; update before releases.
- `package.json` — scripts: `start`, `package`, `make`, `publish`; current version: `0.0.33`.
- `.github/workflows/*` — `make.yml` (build on PR), `release.yml` (publish on tag).
- Cursor & hide-cursor relevant file: `src/renderer/app_page/components/components/CuteCursor.js`.
- UI entry points: `src/main/index.js`, `src/renderer/*`.

---

## Quick dev commands (local)
- Install deps: `npm install`
- Dev run (hot-reload): `npm start`
- Create app package (local binary): `npm run package` or `npm run package_no_sign`
- Make installers: `npm run make`
- Publish (requires GH token/secrets): `npm run publish` or `GH_TOKEN=... npm run publish`

## Release summary (short)
1. Update `CHANGELOG.md` (commit message: `[CHANGELOG]`).
2. Bump version: `npm version [major|minor|patch]` (updates `package.json` + tag).
3. Push tags: `git push --follow-tags`.
4. Verify GitHub Draft release, publish release.
5. Build & publish installers: `npm run make` and `npm run publish` (CI will also run these on tag).

> Note: publishing requires a valid GitHub token (see `RELEASE_PROCESS.md` and Actions secrets).

---

## Hotkeys (most relevant)
- Show/Hide App: `CMD/CTRL + SHIFT + A`
- Activate Pen: `1`  — Shapes: `2`, Text: `3`, Highlighter: `4`, Laser: `5`, Eraser: `6`
- Toggle Toolbar: `CMD/CTRL + T`  — Clear Desk: `CMD/CTRL + K`

---

## CI / Packaging notes
- CI uses Node 20 and Python 3.12 (macOS workflows require `appdmg`).
- Packaging: `electron-forge` with makers for dmg/deb/rpm/squirrel/zip.
- Electron version in `package.json` is `38.2.1`.

---

## Developer tips for Copilot suggestions
- Keep PRs small and include a `CHANGELOG.md` entry when behavior changes.
- Before proposing UI changes: run `npm start` and verify in the running app.
- For release-related changes, follow `RELEASE_PROCESS.md` exactly (use `npm version`).
- There are no automated tests in the repo — prefer manual verification for UI/behavior.

---

## Quick references
- Fork remote: `origin` (your fork); upstream: `https://github.com/DmytroVasin/DrawPen.git` (`upstream`) — keep in sync via `git fetch upstream && git merge upstream/main`.
- Where app stores settings (developer note): see `CONTRIBUTING.md` for the `userData` path and how to remove `config.json`.

---

If you want, I can:
- commit `copilot-instructions.md` to your current branch, or
- open the file for editing, or
- extract additional context from specific files.

Choose the next step.