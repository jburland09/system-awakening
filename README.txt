SYSTEM AWAKENING — ANDROID INSTALLABLE WEB APP

WHAT THIS IS
A Progressive Web App (PWA) starter package. It can be installed on Android
from Chrome after you publish it to an HTTPS website. It is not an APK.

PUBLISHING
1. Create a GitHub account if you do not already have one.
2. Create a new public repository named system-awakening.
3. Upload index.html, manifest.webmanifest, sw.js and icon.svg to the repository root.
4. In the repository, open Settings > Pages.
5. Under Build and deployment, choose Deploy from a branch, select main and /(root), then Save.
6. Wait for GitHub Pages to publish your site. It will show you an HTTPS address.

INSTALL ON YOUR SAMSUNG
1. Open the published HTTPS address in Chrome on your phone.
2. Open Chrome's three-dot menu.
3. Tap Install app (or Add to Home screen, depending on Chrome version).
4. Confirm. The app icon will appear on your home screen.

IMPORTANT
- Progress is saved in this browser on this device using local storage.
- Export backups from Records regularly. Clearing browser/site data can erase progress.
- This starter version works offline after its first successful load and service-worker setup.
- It does not yet send notifications or sync progress across devices.
- Never upload a backup containing private journal entries to a public repository.
- The app is not affiliated with or endorsed by the creators of Solo Leveling.

TO MAKE A NATIVE APK LATER
This PWA can be wrapped with a tool such as Capacitor and built in Android Studio.
That requires an Android build environment and signing configuration.
system: awakening - version 1.0
