# BAMIN V15.1 — PWA compatibility repair

## Deploy to Netlify
1. Extract this ZIP.
2. Deploy the folder containing `index.html`, `manifest.webmanifest`, `sw.js`, the icons and `_headers` to Netlify.
3. Use the HTTPS Netlify URL. Do not deploy inside a nested directory unless the manifest and Service Worker paths are adjusted to that directory.
4. After deployment, open the site in Chrome and reload once. Allow a few seconds for the Service Worker to install and control the page.

## Install on Android Chrome
1. Open the Netlify HTTPS URL in Google Chrome (not an in-app browser).
2. Reload the page and wait a few seconds.
3. Open Chrome's ⋮ menu and choose **Install app** (wording can vary by Chrome version).
4. Confirm the installation. Launch BAMIN from the Android app drawer/home screen.
5. Verify it opens without the normal browser address bar.

The in-page install button appears when Chrome dispatches `beforeinstallprompt`. If Chrome does not dispatch that event, the button gives the manual Chrome menu instructions. The website cannot force Chrome to show its native installation prompt: Chrome decides eligibility and controls the native dialog.

## Local data and backups
- Existing records remain in the browser's local `localStorage` under the existing key `bamdad_erp_v1`; no property-record upload API was added.
- Existing JSON export/import and automatic local backup behavior is preserved.
- The app requests persistent browser storage where supported. The browser may decline that request.
- Browser storage is isolated by origin and browser profile. Clearing Chrome site data, uninstalling/clearing app data, or changing the site hostname can remove or make existing local records inaccessible. Export a JSON backup regularly and store it somewhere safe.
- The app's existing Google Fonts CSS import may request font files from Google when online; it does not transmit the property database. The Service Worker does not intercept external requests.

## Included files
- `index.html` — existing BAMIN interface and features, with PWA metadata and install handling repaired.
- `manifest.webmanifest` — Android/Chrome-compatible manifest and PNG icon declarations.
- `sw.js` — versioned offline app-shell cache and safe same-origin request handling.
- `icon-192.png`, `icon-512.png`, `icon.svg` — original application icons.
- `_headers` — Netlify MIME and cache headers.

## Verification notes
This package was checked locally for:
- Manifest JSON validity and required values.
- PNG file dimensions and formats.
- Service Worker and page JavaScript syntax.
- Required local PWA asset references.

A real Android Chrome installation cannot be proven from a ZIP alone. After deployment, confirm the native Chrome dialog and standalone launch on the target Android device.
