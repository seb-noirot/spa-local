# Spa local

Spa local is a static, installable PWA for tracking hot tub maintenance. The public app is at `https://spa-local.vercel.app/`. Keep the app at `/`. The separate presentation is at `/presentation.html`.

## Architecture and local data

- Use the existing HTML, CSS and vanilla JavaScript. Serve from the repository root. There is no dependency install or build step.
- `index.html` contains the app, including its views, calculation rules, application state, translations and backup logic. `presentation.html` is a separate static page. `manifest.webmanifest` and `sw.js` handle installation and offline access.
- The app stores profiles, product rules and journal entries in browser local storage under `spa-local-v1`. The presentation may read the locale from that key. Preserve existing users' data when evolving the stored shape. Give new optional fields backward-compatible defaults or add an explicit migration.
- Preserve stable spa, product and journal IDs. Measurements, actual doses and sessions are scoped to a spa. Reminders for treatments depend on actual dose entries linked to the product, not on calculations or page visits.
- Keep personal data on the device. Backups are user-initiated local files. Avoid introducing a backend, analytics or third-party dependencies without an explicit product requirement.

## Calculations and backups

- Products can use a measured correction range, a fixed dose or a rule based on bather count. Apply scaling only according to the configured label rule. Preserve the entered units and the configured maximum per addition. Keep a computed dose separate from what the user records as actually added.
- Keep maintenance reminders in the app. After-use and maximum-interval rules can both apply. A bather-based product can have a separately configured dose for zero bathers.
- Backups use the `spa-local-backup` format and currently export version `1`. Validate before writing. Support previous versions through explicit readers or migrations when changing the format. Distinguish an omitted journal from an included empty journal.
- Add mode keeps local records for matching IDs and deduplicates history. Replace mode requires confirmation. When journal import is skipped, preserve local history for spa IDs present in the resulting configuration. Write the complete import successfully before replacing in-memory state.

## Interface and verification

- Keep UI strings in French, English and Norwegian Bokmål. Reuse the translation functions and check dates, decimals and unit labels in all three locales. Keep controls keyboard-accessible and check their labels and layout around 360 px.
- Use locally hosted assets. After changing cached files, bump the cache version in `sw.js` and include new offline assets in its precache list. Keep unrelated caches intact.
- Serve locally with `python3 -m http.server 8000` and test the affected flow. For storage or schema work, test an older saved state and both backup modes. For dosage or reminder work, test a reading in range, an exceeded cap, and the affected after-use or deadline logic as applicable. For PWA changes, open once online and reload both the app and presentation offline.
- Commit only project sources and relevant docs. Vercel currently receives direct static deployments. If Git-based deployment is enabled later, verify the linked repository and production branch before changing the release workflow. After publishing, verify the production URL and the affected feature.
