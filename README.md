# GeoRunner — Enhanced Build (Phase 1+)

A single-file HTML Canvas arcade runner with local progression and PWA metadata. No VS Code, npm, or build step required.

## Included
- Rainbow neon theme and animated perspective grid
- Shorter, moderately challenging jump with forgiving coyote-time
- Single/double/triple spikes, raised platforms, yellow jump pads
- Overdrive (2× score/reward rate), Phase, and Chrono abilities
- Ability cooldowns and upgrades
- Score, best score, XP/ranks, Orbs and local autosave
- Icon Garage with unlockable cube skins, trails and ability upgrades
- Starter missions and reward claims
- Pause, restart, touch, mouse and keyboard controls
- PWA manifest, app icons and basic service-worker caching

## Publish on GitHub Pages
1. Download and extract `GeoRunner-Enhanced.zip`.
2. On GitHub, create a **public** repository named `GeoRunner`.
3. Open the repository → Add file → Upload files.
4. Upload the contents of this folder (index.html, manifest.webmanifest, sw.js, both icons, README.md).
5. Commit the upload.
6. Go to Settings → Pages.
7. Under Build and deployment, choose Deploy from a branch, select `main` and `/ (root)`, then Save.
8. Once published, the game URL is `https://YOUR-USERNAME.github.io/GeoRunner/`.

## Controls
- iPhone/iPad: tap the game area to jump; use the three on-screen ability buttons.
- Mac: Space, Up Arrow, W or click to jump; keys 1, 2, 3 activate abilities; Escape pauses.
- Tap/click the buttons in menus to visit the garage and missions.

## Saving and limitations
Progress is saved in browser local storage on each device. It does not sync between devices or accounts. The service worker caches the app shell after the first successful visit; first load requires internet. This is a browser/PWA game, not a native App Store app.

## Testing note
This is an expanded prototype. Please test on the target devices and report any bugs or balance issues before treating it as a finished release.
