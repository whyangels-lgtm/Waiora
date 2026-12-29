# WAIORA
A mindful personal wellbeing diary. A little more in tune with yourself.

## Upload to GitHub Pages
1. Extract the ZIP file.
2. Open your `Waiora` GitHub repository.
3. Choose **Add file → Upload files**.
4. Upload the contents of this folder (not the enclosing `waiora` folder): `index.html`, `manifest.json`, `service-worker.js`, `icon.svg`, and `README.md`.
5. Commit the files to the `main` branch.
6. In the repository, open **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
7. GitHub will show the Pages address after deployment.

## Privacy and storage
WAIORA stores diary records in the browser's local storage on the device. It does not send diary records to a server. The static app files are hosted by GitHub Pages; personal records are not uploaded to GitHub. Use **Settings → Download backup** regularly. Clearing browser/site data can erase local records. Use the same browser and device to access the same diary; this first version does not sync between devices.

## Current build
Includes Today check-in, diary entries, food and movement logging, medication/supplement list, little moments, colour year diary, monthly calendar, basic weekly summaries, JSON backup and restore, and a basic offline app shell.

Nutrition estimates are optional and user-entered; the app does not claim to calculate precise calories or health outcomes. This is a personal diary, not medical advice or a clinical record system.

## Visual assets
The `assets/` folder contains WAIORA's botanical illustrations and reusable line-icon symbols. These are bundled locally and do not load from third-party image services.
