WONDERWORDS ACADEMY — INSTALLABLE OFFLINE PWA

WHAT IS INCLUDED
- index.html: the learning website
- manifest.webmanifest: installable-app metadata
- sw.js: offline app-shell cache
- icons/: app icons

HOW TO RUN
The app can be opened as a normal HTML file for basic local use, but browser install and offline caching require it to be served from HTTPS (or localhost). Service workers do not run from file:// URLs.

FREE HOSTING OPTION: GITHUB PAGES
1. Sign in to GitHub and create a new repository (for example, wonderwords-academy).
2. Upload every file and folder in this package to the repository's main/root branch. Keep index.html at the repository root.
3. In the repository, open Settings > Pages.
4. Under Build and deployment, choose Deploy from a branch, select the main branch and /(root), then Save.
5. Wait for GitHub Pages to publish the site. Open the HTTPS URL it provides on the tablet/computer.
6. In Chrome, use the Install app prompt or browser menu > Install app / Add to Home screen.

OFFLINE BEHAVIOR
- After the hosted app has been opened online once and its service worker has installed, the app shell and lessons are cached for offline use.
- Progress, parent email list, and queued help alerts are stored in that browser on that device.
- A help alert created offline is queued and retried when the app is open and the device reconnects. It is not guaranteed to send while the app is completely closed.
- ntfy phone/email delivery requires internet. Email forwarding requires recipients to be verified/allowed by ntfy.
- Browser speech recognition generally needs internet and browser support. Text-to-speech depends on installed device voices.

NTFY PRIVACY / SECURITY
This build uses the exact public topic URL supplied by the user: https://ntfy.sh/wJ9ti2QAC4WkOE4b
Anyone who knows a public topic name may be able to publish to or subscribe to it. Avoid including a child's full name or other sensitive information in notifications. Consider changing to a private/authenticated topic if the topic is shared beyond trusted parents.

EMAIL
The default parent email is geovanchee@gmail.com. Additional recipients can be added or removed in Parent area. ntfy email delivery depends on ntfy's current email verification and service limits; this app cannot guarantee email delivery. The phone push notification is the primary alert path.

DATA
This is a personal-use prototype. It stores learning progress, parent email settings, and pending alert messages in browser localStorage. Data is not synchronized between devices. Clearing browser data can erase it.
