# THE SYSTEM — Life RPG

A small installable web app/PWA inspired by dark fantasy RPG interfaces. It uses original visual design and no third-party libraries.

## Included
- Daily quests with XP
- Player levels and hunter ranks
- Eight skill categories
- Weekly missions and achievements
- Local progress saving and JSON export
- Offline cache after first successful load
- PWA manifest and app icons

## Publish it so you can add it to your iPhone Home Screen
The app needs to be hosted on an HTTPS website. The easiest route is GitHub Pages:
1. Sign in to GitHub and create a new public repository, e.g. `the-system-rpg`.
2. Upload all five files from this folder (`index.html`, `manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png`) to the repository's root.
3. In the repository, open Settings → Pages.
4. Under Build and deployment, choose Deploy from a branch, select `main` and `/ (root)`, then Save.
5. Wait for GitHub Pages to publish the site and open the HTTPS URL it gives you in Safari on your iPhone.
6. In Safari, tap Share → Add to Home Screen → Add.

Progress is stored locally in Safari on that device. Use Export Progress periodically to keep a backup. This first version does not sync across devices or have accounts/push notifications.
