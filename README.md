# WAIORA — A little more in tune with yourself

A local-first personal wellbeing diary. This is a static HTML/CSS/JavaScript app designed for GitHub Pages. Personal entries are stored in the browser on the device; they are not sent to GitHub.

## Upload to GitHub Pages

1. Extract this ZIP.
2. Open the `Waiora` GitHub repository.
3. Choose **Add file → Upload files**.
4. Upload the contents of this `waiora` folder (including `index.html`, `assets`, `manifest.json`, `service-worker.js` and `icon.svg`) to the repository root.
5. Commit the files.
6. In **Settings → Pages**, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.

## Visual asset library

The visual library uses two complementary approved directions: the botanical/editorial artwork and the soft watercolour landscape with layered sage hills, ivory sky, terracotta sun and bird silhouettes.

- `assets/branding/` — WAIORA wordmark and standalone app icon.
- `assets/icons/` — individual SVG icons, plus the SVG symbol sheet used by the navigation.
- `assets/illustrations/` — individually named PNG illustrations and the original approved landscape artwork (`waiora-watercolour-landscape.webp`).

The landscape artwork is a standalone image file and is used as the Today screen banner. The botanical illustrations remain separate assets for future screen-specific use. No contact sheet is used as an in-app image.

## Local data and backups

The current app stores entries in browser localStorage. Use **Settings → Download backup** regularly. Browser data can be lost if site data is cleared or the app is opened in a different browser/device. Restoring a backup replaces the current WAIORA records after confirmation. No cloud sync or analytics are included.

## Current feature scope

Today check-in, diary entries, food and movement logging, medication and supplement list, little moments, colour year view, weekly summaries, and JSON backup/restore are included. This is an early functional build; more detailed tracker customisation and richer insight features can be added in later iterations.


## Project files

- `index.html` — app structure and entry point.
- `styles.css` — visual styling and responsive layout.
- `app.js` — app interactions and local data handling.
- `service-worker.js` — offline caching.
- `assets/` — individual icons, illustrations and branding files.
