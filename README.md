# 60-Day IELTS Study Plan (Unofficial)

A free, offline-capable study app for Bangla-speaking IELTS Academic learners. **Unofficial and made with AI assistance.** It is not from IELTS, the British Council, IDP or Cambridge, it has not yet been reviewed by a certified teacher, and no score is guaranteed.

- No server, no account, no tracking, no API keys. Everything runs in the browser.
- Progress is saved only in the learner's own browser (LocalStorage). Clearing browser data, changing phone or deleting the app can erase it, so the app reminds learners to back up (More > Backup and settings).

## Files (all must sit together at the top level)
`index.html` (the whole app) · `sw.js` (offline) · `manifest.webmanifest` · `logo.png` · `icon-192.png` · `icon-512.png` · `icon-maskable-512.png`

## Publish on GitHub Pages
1. Create a public repository and upload these files (not the zip).
2. Settings > Pages > Deploy from a branch > `main` / `(root)` > Save.
3. Open `https://YOUR-USERNAME.github.io/REPO-NAME/` after 1-3 minutes.

## Updating
Replace the files, then change the version number in `sw.js` (`const C="ielts60-v47"`, for example to `v48`) so phones fetch the new version.

## Run locally
`python3 -m http.server 8000` and open http://localhost:8000 (add `?all=1` to show lessons as one long page).

## Content
60 lessons, 480 vocabulary words, 491 quiz questions (including three full-length Reading passages), Bangla explanations, a spaced-repetition word review and a mistakes review. Practice material is original, not official IELTS. The app cannot mark Writing or Speaking. Computer-voice audio is a rough substitute for real IELTS recordings.

## Before wider release
- Have a certified IELTS teacher, a Bangla-English reviewer and a phonetics reviewer check the content.
- Re-check the Bangladesh test facts and Help links (last checked 6 December 2026).
- Test on real Android phones, including a screen reader.
- Check IELTS trademark and branding rules for the name and logo.
