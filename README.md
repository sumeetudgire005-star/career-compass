# Career Compass – Japan Roadmap

A free, offline-first personal development tracker. It stores data in browser localStorage on the device. No login, cloud account, paid hosting, or external database is used.

## Ubuntu desktop

1. Extract the ZIP.
2. Open a terminal in the `japan-career-tracker` folder.
3. Run `python3 -m http.server 8000`.
4. Open `http://localhost:8000` in Chrome or Chromium.
5. Use the browser's Install app option (address-bar install icon or menu) to install it as a desktop app.

Keep the terminal server running while opening the app for the first time. After installation, the service worker caches the app for offline use.

## Android

The same responsive PWA can be installed without an APK:

1. Serve the folder from a secure HTTPS address (or use a local development server on the same Wi-Fi and open the computer's local IP on the phone; HTTPS is recommended for full PWA installation support).
2. Open the site in Android Chrome.
3. Tap the three-dot menu → **Install app** or **Add to Home screen**.

This creates an app-like launcher icon and offline-capable experience. It is free and does not require Play Store publishing. A separately signed APK is not included in this package; creating one requires Android build tooling and a signing step. The PWA install is the simpler free option.

## Data and backup

Progress is stored locally in the browser profile. Use **Export backup** regularly. Import the JSON backup on another browser/device to restore it. Clearing browser/site data can erase the local copy.

## Routine philosophy

The suggested schedule is a flexible template, not a strict rule. Prioritize sleep (generally 7–9 hours), sustainable exercise, focused study, Japanese, communication practice and creative work. Anime is retained as planned leisure, not treated as a failure. During college exams, reduce targets rather than abandoning the routine.

## Run locally

`python3 -m http.server 8000`
