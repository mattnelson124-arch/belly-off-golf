# Belly Off & Golf Fitness

A mobile-friendly, offline-capable, eight-week training journal adapted from the Belly Off concept. This is not the original Men's Health workout plan or a medical prescription. Have the planned exercises and progression reviewed by the cardiac rehabilitation team. Follow their personal exercise guidance rather than app defaults.

## Publish on GitHub Pages

1. Extract the ZIP file on your computer.
2. Open your GitHub repository (or create a new one). For a new repository, use a name such as `belly-off-golf`.
3. Select **Add file → Upload files**. Upload the files inside the extracted folder to the repository root (not the ZIP or a parent directory). If replacing the earlier app, overwrite `index.html`, `manifest.webmanifest`, `sw.js`, and both icons.
4. Commit the files to the `main` branch. You can delete the old README.txt if replacing the original app.
5. Go to **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**. Select `main` and `/ (root)`, then **Save**. GitHub displays the published URL once deployment completes. If Pages is already configured for the repository root, simply committing the update should redeploy it.
6. Open that HTTPS URL on your phone. iPhone: Safari → Share → Add to Home Screen. Android: Chrome → three-dot menu → Add to Home screen or Install app. If an old installation still shows the previous program, reopen the live site online and reload; if needed, remove the old home-screen shortcut and add it again. Do not clear site data without backing up.

## First use

- Open Today → Settings & backup. Choose a Monday start date (defaults to the next Monday, or today if Monday). Set personalized weekly cardio targets, prescribed exercise heart-rate range, and any rehab guidance if applicable. Daily suggested minutes reflect the original plan and may be adjusted to match that guidance.
- Go to Progress and enter the actual baseline weight and waist measurement. Milestones are calculated from the entered baseline, not a fixed goal.
- Use Workouts to select the week/day, log sets/reps/load and aerobic minutes, and record before/after check-ins. Friday is optional light golf conditioning. The Golf tab contains a daily mobility routine and practice log. The Habits tab tracks simple heart-healthy habits.
- Exercise cards have written technique cues and substitutions. No videos are bundled. Rest as needed and never use the tracker to push through symptoms.

## Data and updates

- Everything is saved in local browser storage on that device. No server, login, analytics, or cloud sync. Source files are generic; personal measurements and medical details are not embedded in the published files. Do not upload private JSON/CSV exports to GitHub.
- Use Settings & backup to export all entries as JSON or daily workout logs as CSV. JSON restores the full journal; CSV is for viewing or analysis. Export before clearing browser data or switching devices.
- This version uses a separate storage key to avoid mixing old workouts with the new program. Old logs are not migrated; the previous app's storage is left untouched. Old JSON backups cannot be imported into this version.
- Offline use works after the hosted site has been loaded successfully and its service worker has cached the assets. The standalone HTML file can be opened locally for preview; installation and offline caching need HTTPS hosting (or localhost for development).

## Files

- `index.html`: complete app (HTML, styles, program and logic)
- `manifest.webmanifest`: installable web app metadata
- `sw.js`: offline caching and update handling
- `icon-192.png`, `icon-512.png`: app icons
- `README.md`: this guide
