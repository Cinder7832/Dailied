# AGENTS.md

This repository is the generated GitHub Pages deployment for Dailied. The editable application source is the sibling `../Dailied-Code` repository and the upstream GitHub repository `Cinder7832/Dailied-Code`.

## Rules

- Do not implement product behavior by editing generated `_expo/static/js/web/*.js` bundles.
- Make application, PWA template, Supabase, and build-script changes in `../Dailied-Code`.
- Documentation and `.github/workflows/pages.yml` are the only normally hand-edited files here.
- Preserve `.git`, `.github`, `README.md`, `AGENTS.md`, and `.nojekyll` when synchronizing a build.
- Never copy `.env`, source credentials, `node_modules`, native builds, local Supabase state, or unrelated source files into this repository.
- Do not commit, push, publish a release, or dispatch the Pages workflow unless the user explicitly asks.
- Preserve unrelated local changes.

## Generated contents

The deployable output normally includes:

```text
404.html
index.html
metadata.json
manifest.json
dailied-sw.js
favicon.ico
apple-touch-icon.png
pwa-icon-192.png
pwa-icon-512.png
pwa-maskable-512.png
assets/
_expo/
```

`index.html` and `404.html` differ intentionally: the source post-processing script inserts the `/Dailied/` base into the fallback document. Bundled asset URLs are also rewritten so the same build works on GitHub Pages and Discord Activity hosts.

## Build and synchronization

From `../Dailied-Code`:

```powershell
npm run typecheck
npx expo install --check
npm run build:web
```

`npm run build:web` exports the web application to `../Dailied-Code/dist` and runs `scripts/copy-web-fallback.js`.

When synchronization is explicitly requested:

1. Confirm both worktrees' status and identify unrelated changes.
2. Verify the source build.
3. Replace only the known generated site files/directories with the contents of `dist/`.
4. Remove stale hashed assets only after resolving their exact paths within this repository.
5. Preserve repository metadata and documentation.
6. Review the diff for accidental secrets, source maps, duplicate stale bundles, and missing assets.
7. Test locally before any commit or push.

The helper in the source repository serves this checkout at the production base path:

```powershell
node ..\Dailied-Code\scripts\serve-github-pages-local.js
```

Open <http://127.0.0.1:8098/Dailied/> and verify:

- `index.html` and fallback routing render.
- JavaScript, fonts, and images return successfully.
- `manifest.json`, icons, and `/Dailied/` scope are correct.
- Auth callback and password-recovery URLs retain the base path.
- Service-worker registration and push opt-in do not produce console errors.
- Narrow mobile and wide desktop layouts remain usable.
- Discord Activity asset paths still resolve when tested in its mapped host environment.

## Publishing

`.github/workflows/pages.yml` deploys the repository root on a push to `main` or manual dispatch. A local build or file sync does not publish anything by itself.

Before an authorized publish, review:

```powershell
git status --short
git diff --stat
git diff --check
```

Do not assume a commit or push is authorized merely because generated files have been updated.

## Android releases

The app reads releases from this GitHub repository. Release tags use `v<semver>` and APK assets use `Dailied.v<semver>.apk`, for example:

```text
v2.0.0
Dailied.v2.0.0.apk
```

APK creation, signing, and release publication originate from the source repository and require explicit user approval. Never upload an unsigned or differently signed APK over an existing installation line.
