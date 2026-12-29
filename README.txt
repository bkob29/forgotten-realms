THE FORGOTTEN REALMS — INSTALLABLE PWA PACKAGE

Files:
- index.html: the game
- manifest.webmanifest: app name, icon, and install settings
- service-worker.js: offline cache
- icon.svg: home-screen/app icon

IMPORTANT:
A proper installable PWA must be served from HTTPS (or localhost). Opening index.html
directly from Downloads as a file will not enable service workers or offline PWA install.

Easiest setup:
1. Upload the contents of this folder to a static HTTPS host (for example, GitHub Pages).
2. Open the resulting HTTPS address in Chrome on your Samsung Galaxy S24.
3. Tap Chrome's three-dot menu.
4. Choose "Install app" or "Add to Home screen" (wording can vary).
5. Launch it from the new home-screen icon. Open it once while online so the offline
   files can be cached. Your game saves remain in the browser's local storage.

No game account, ads, payments, or external libraries are added by this package.
