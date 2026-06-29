# Air C2 — SCADA Operator Console (Installable PWA)

An installable **Progressive Web App** version of the Integrated Air Command & Control SCADA
operator console: a live PPI radar display, 50-radar status matrix, weapon systems, communication
backbone, event log, and a one-tap **chaotic-threat simulation**. Works offline once installed.

## Deploy to GitHub Pages

1. Create a new GitHub repository (e.g. `air-c2-scada`).
2. Upload **all files in this folder** to the repository root:
   ```
   index.html
   manifest.webmanifest
   sw.js
   .nojekyll
   icons/        (icon-192.png, icon-512.png, icon-512-maskable.png, apple-touch-icon.png, favicon-64.png)
   ```
   (Either drag-and-drop in the GitHub web UI, or `git add . && git commit && git push`.)
3. In the repo: **Settings → Pages**. Under *Build and deployment*, set
   **Source = Deploy from a branch**, **Branch = `main`**, **Folder = `/ (root)`**, then **Save**.
4. Wait ~1 minute. Your app is live at:
   ```
   https://<your-username>.github.io/<repo-name>/
   ```

GitHub Pages serves over HTTPS, which is required for the service worker and for the install
prompt to appear. All paths in this app are **relative**, so it works correctly from the
`/<repo-name>/` sub-path.

## Install on your phone

**Android (Chrome / Edge):** open the Pages URL → a banner or the ⋮ menu shows
**“Install app” / “Add to Home screen.”** Tap it; the app launches full-screen with its own icon.

**iPhone / iPad (Safari):** open the Pages URL → tap **Share** → **Add to Home Screen** → **Add**.
Launch it from the home screen for a standalone, full-screen experience.

**Desktop (Chrome / Edge):** an install icon appears in the address bar.

## Using the app
- Tap **▶ SIMULATE CHAOTIC THREAT** to launch a chaotic “dancing”-missile attack: hostiles
  (diamonds) converge on the asset, readiness escalates to RED, TEWA auto-engages, and network
  stressors (radar jamming, comms failover) appear in the log.
- Tap a blip on the radar to read its bearing / range / altitude / speed / class.
- **Spawn Threat**, **Pause Sweep**, **Range 100/200/400** and **Labels** are in the scope toolbar.

## Notes
- 100% client-side, no backend, no data leaves the device. Offline-capable via the service worker.
- To publish an update, edit the files and bump the cache name in `sw.js` (e.g. `air-c2-scada-v2`)
  so clients fetch the new version.
- `.nojekyll` tells GitHub Pages to serve files as-is (recommended for plain static sites).
