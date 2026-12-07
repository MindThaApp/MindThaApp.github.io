# Site Portal Privacy Policy

_Effective date: 7 December 2026. Applies to Site Portal 1.0 for Windows._

Site Portal is an offline defect (snag) list, site diary, and inspection app for Windows, published by MindtheApp. This policy explains what information the app stores on your PC and the limited circumstances in which anything leaves your device.

## The short version

- **Your projects stay on your PC.** Drawings, photos, defects, comments, diary entries, inspections, backups, and exported reports are stored locally and are never uploaded to us or to any cloud server.
- **No accounts, no ads, no analytics, no usage tracking.** We do not sell or share your data.
- **Crash reports are opt-out.** Technical crash reporting is on by default and can be turned off in the First Run window or at any time in **Settings > Privacy**.
- **The only network connections** are Microsoft Store update checks (for Store-packaged builds) and opt-out crash reports sent to Sentry.

## What stays on your PC

Site Portal stores your app data locally in `%LocalAppData%\SitePortal` on your PC:

- `app.db` (project index and device identifier) and `settings.json` (your preferences, theme, language, company name/logo reference, and crash-reporting choice);
- per-project folders (`projects/<id>/`) containing `project.db`, content-addressed `blobs/` (copies of PDF drawings, photos, and branding logos you import), and SQLite `backups/` (retaining the newest 30 backups plus daily backups);
- `reports/` and `exports/` (PDF, CSV, and Excel files you generate).

Imported drawings and photos are copied into the app's local storage; your original files are only read and are never modified. Deleted items move to a 30-day soft-delete bin (`RecycleBin.RetentionDays = 30`) before content is purged. Exported files remain in the folders you chose. Uninstalling the Microsoft Store app removes its local app data folder, while files you exported elsewhere remain on your PC.

## Crash reports

Site Portal uses Sentry (`CrashReporter`) for opt-out crash reporting when built with a reporting address:

- **Opt-out control:** Crash reporting is enabled by default (`CrashReports = true`). You can switch it off in the First Run window or at any time in **Settings > Privacy**. Turning it off saves your preference locally and immediately stops the reporting session so no crash reports are sent.
- **What a report contains:** Technical error details only — exception type and message, stack trace, Site Portal release version, and Windows/.NET runtime context.
- **Data minimization in code:** Default personal-data collection is disabled (`SendDefaultPii = false`), diagnostic breadcrumbs are disabled (`MaxBreadcrumbs = 0`), automatic session tracking is disabled (`AutoSessionTracking = false`), the machine/server name is cleared, the user object is reset to an empty user before sending, and Windows file paths in error text are replaced with `<path>`. Project files, drawings, photos, and defect/diary text are not collected or uploaded.
- **Where reports are processed and retention:** Reports are sent over HTTPS to Sentry's EU (German) ingestion endpoint (`ingest.de.sentry.io`). Reports are retained for **90 days** and then deleted automatically. They are not used for advertising or tracking and are not sold or shared.

## Store updates and local network sync

- **Microsoft Store update checks:** When running as a Microsoft Store package, Site Portal checks `StoreContext` after launch idle to see if a newer Store version is available, and only opens or downloads an update if you choose to update.
- **Local network sync:** Settings includes a local-network sync toggle, device name, and paired-device list for a future update, and the core library includes an encrypted (AES-256-GCM) local-network sync module. However, Site Portal 1.0 for Windows does not run a sync listener or open network connections to other devices or cloud servers.

## Permissions the app uses

Site Portal declares two Windows capabilities in its package manifest:

- **`runFullTrust`:** Desktop capability so you can pick PDF drawings and photos to import and choose folders where exported PDF, CSV, and Excel reports are saved.
- **`internetClient`:** Used only for Microsoft Store update checks and opt-out Sentry crash reporting described above.

## Children

Site Portal is a site management tool for construction and inspection work and is not directed at children. It does not knowingly collect personal information from anyone.

## Changes and contact

If this policy changes, the updated policy will be published at this address with a new effective date.

Questions or privacy requests (including crash-report inquiries): **mindthaapp@gmail.com**
