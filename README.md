# My Life Tracker

A mobile-friendly personal tracker inspired by the supplied soft 3D/neumorphic dashboard reference. Your supplied portrait is used in the profile and welcome banner.

## Features
- Monthly calendar: tap a date to enter or review that day's records.
- Finance: income, expenses, categories and payment method.
- Fitness: activity, duration, distance, details and body weight.
- Diet: meals, calories, protein and water.
- Daily journal: sleep, mood and notes.
- Dashboard, monthly summaries, privacy toggle for finance totals.
- JSON export/import backup.
- PWA install support and offline app shell.

## Important data note
This first version stores records in the browser on the device (local storage). It does **not** automatically sync between devices or to the cloud. Export a backup regularly from Settings. To use cloud sync later, connect a database and authentication service; do not publish private credentials in a public GitHub repository.

## Publish with GitHub Pages
1. Create a new GitHub repository (for example `my-life-tracker`).
2. Extract this ZIP file.
3. Upload **all files and folders inside** the extracted `my-life-tracker` folder to the repository root. `index.html` must be at the root.
4. In GitHub, open **Settings → Pages**.
5. Under Build and deployment, choose **Deploy from a branch**.
6. Select branch `main` and folder `/ (root)`, then Save.
7. Wait for GitHub Pages to publish and open the provided website URL.
8. On iPhone, open the published URL in Safari → Share → Add to Home Screen.

## Backups
Open Settings & backup → Export backup. Save the JSON file somewhere safe. To restore, use Import backup. Import replaces the records currently stored in that browser.

## Privacy
The finance eye button hides totals on screen; it is not a password lock. Anyone with access to the same unlocked browser profile may be able to access local records. For sensitive records, use a device passcode and keep exported backup files private.

## Customisation
The profile image is `assets/profile.jpg`. Replace it with another square JPG using the same filename if you want to change the portrait.
