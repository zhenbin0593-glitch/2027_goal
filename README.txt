MY WORLD PWA package

This folder contains the installable Progressive Web App version of MY WORLD V3.

Files:
- index.html: the MY WORLD app
- manifest.webmanifest: app name, icon and standalone display settings
- sw.js: offline app-shell cache
- icons/: app icons

IMPORTANT:
A PWA must be hosted on an HTTPS website before it can be installed from iPhone Safari. Upload the CONTENTS of this folder to a static hosting provider (for example Vercel). Do not open index.html directly from Files and expect the PWA installation option to appear.

On iPhone after HTTPS hosting:
1. Open the website in Safari.
2. Tap Share.
3. Choose Add to Home Screen.
4. Keep "Open as Web App" enabled if shown, then tap Add.

Progress is currently saved in the browser on this device. Cross-device cloud sync still requires the user's own Supabase project to be configured in the app.
