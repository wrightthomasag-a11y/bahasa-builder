BAHASA BUILDER V1
=================

This is an installable Progressive Web App (PWA).

FILES
- index.html: complete app and 50-card vocabulary deck
- manifest.webmanifest: Android install metadata
- sw.js: offline caching
- icons/: app icons

IMPORTANT
A PWA must be served from an HTTPS website (or localhost) for Android's
"Install app" / "Add to Home screen" and offline service worker to work.
Opening index.html directly from a file manager will let you try the app,
but install/offline features will not activate.

QUICK TEST
Open index.html in a modern browser.

INSTALL ON ANDROID
1. Publish the contents of this folder to an HTTPS static host.
2. Open the hosted URL in Chrome on your Samsung phone.
3. Open Chrome's menu (three dots).
4. Tap "Install app" or "Add to Home screen".
5. Launch Bahasa Builder from the new home-screen icon.

DATA
Learning progress is stored in browser localStorage on this device.
Use Progress > Export backup to save a JSON backup before clearing browser
data or changing devices. Import backup restores saved progress.
