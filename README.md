# nightreel-site

Public pages for the Nightreel iPhone app: `/privacy/`, `/terms/` and `/support/`. Each page has an English and a Vietnamese section.
Static HTML, dark theme with a neon purple accent to match the app. Served by GitHub Pages from `main` at https://phuongddx.github.io/nightreel-site/.
The app reads these URLs from `src/config/links.ts` in the app repository (App Store review requires all three to resolve).

Preview locally: `python3 -m http.server` in this folder, then open http://localhost:8000/.
