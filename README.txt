FIT MILES & MUSCLE — PWA PACKAGE

Files:
- index.html: your current app (version 3.0)
- manifest.webmanifest: install name, display settings and icons
- sw.js: offline app-shell cache
- icons/: PWA launcher icons

IMPORTANT:
1. A PWA must be hosted on HTTPS (GitHub Pages is suitable) or localhost.
2. Do not open index.html directly from the phone's Downloads folder; service workers and PWA installation require a secure hosted origin.
3. Upload the CONTENTS of this folder to the root of a GitHub repository, not the ZIP itself.
4. In GitHub: Settings > Pages > Deploy from a branch > main > /(root) > Save.
5. Wait for GitHub Pages to publish, then open the HTTPS URL in Chrome on Android.
6. In Chrome, use the menu > Install app or Add to Home screen.

Your app uses browser localStorage for saved data. Keep using the same installed app/site origin and export backups regularly. Moving to a different domain/origin does not automatically move localStorage data.

This PWA package does not create a Google Play AAB and does not add Strava OAuth/backend integration. Those are separate steps.
