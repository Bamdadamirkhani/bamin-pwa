# BAMIN V15.2 — GitHub Pages deployment

## Publish
1. Create a new GitHub repository named `bamin-pwa` (public is simplest for GitHub Free Pages).
2. Upload the CONTENTS of this folder to the repository root. `index.html` must be at the root, not inside another nested folder.
3. Commit the files to the `main` branch.
4. Open repository Settings → Pages.
5. Under Build and deployment, set Source to `Deploy from a branch`.
6. Select Branch `main` and folder `/(root)`, then Save.
7. Wait for the Pages deployment to complete. GitHub displays the published URL in Settings → Pages.

The expected project-site URL format is:
`https://YOUR-GITHUB-USERNAME.github.io/bamin-pwa/`

## Android Chrome
1. Open the published HTTPS URL directly in Google Chrome.
2. Reload and wait until the service worker is installed.
3. Open Chrome ⋮ → Install app, if Chrome offers it.
4. Launch BAMIN from the Android app drawer and confirm it opens in standalone mode.

Chrome controls the native install eligibility and prompt. Hosting on GitHub Pages does not guarantee installation by itself.

## Important
- Keep `index.html`, `manifest.webmanifest`, `sw.js`, and both PNG icons at the repository root.
- The relative manifest and service-worker URLs support the `/bamin-pwa/` project path.
- `.nojekyll` tells GitHub Pages not to run Jekyll processing.
- GitHub Pages serves public website content. Do not commit property records, exports, backups, credentials, or other private user data.
- Property records are intended to remain in browser-local storage. Back up the data from within BAMIN before changing hostnames: browser storage is origin-specific, so data stored under the Netlify domain does not automatically appear under the GitHub Pages domain.
