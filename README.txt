ETHAN TRACKER - PWA FILES

Upload the contents of this folder to the ROOT of your GitHub Pages repository.
Keep the existing filename ethan-tracker.html.

Files:
- ethan-tracker.html: updated app page with PWA manifest and service worker registration
- manifest.json: install metadata and icon declarations
- service-worker.js: app-shell offline cache
- icons/: install icons and Apple touch icon

IMPORTANT:
1. Upload the entire icons folder, not just the PNG files.
2. Keep manifest.json and service-worker.js beside ethan-tracker.html in the repository root.
3. Do not rename the HTML file unless you also update start_url and service-worker.js.
4. Existing payroll data is stored locally in each browser/device. Installing the app on another device does NOT transfer records. Export a backup before changing devices or clearing browser data.
5. The PIN in the app is an app lock, not encryption. Avoid sharing a device profile with sensitive payroll information.
6. After publishing, open the GitHub Pages URL in Safari on iPhone, then Share > Add to Home Screen. On Android, use the browser menu > Install app / Add to Home screen.
