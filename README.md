# Smart Expense Manager

A local-first iPhone-friendly expense manager starter PWA.

## Run locally
Open `index.html` in a modern browser. For installability/offline shell caching, host the folder on an HTTPS static host (or localhost during development), then open it in Safari and choose Share → Add to Home Screen.

## Included in this starter
- Dashboard with month totals, balance, category summary and recent transactions
- Income, expenses and account-to-account transfer entries
- Categories with emoji icons and colors
- Multiple accounts/wallets
- Search and filters
- Receipt image attachments
- Daily/weekly/monthly/annual/custom-period report views
- Print / Save as PDF using the browser print dialog
- CSV export and full JSON backup/restore
- Daily/weekly/monthly/annual budgets (current-period tracking)
- Savings goals, recurring payment reminders
- Dark/light/system themes
- IndexedDB local persistence and offline app shell

## Important limitations / next development stage
This is a functional first-stage prototype, not yet the complete production release.
- Automatic cloud backup requires a cloud provider/account and secure backend or supported connector.
- iOS does not guarantee background browser jobs when the app is closed.
- Receipt images are attached and saved; OCR extraction needs an OCR engine integration.
- Voice entry uses browser speech recognition where available and may not work in every iOS/browser version.
- PIN/biometric lock, encrypted sync, advanced debt/loan ledger, subscription notifications, automatic recurring transaction posting, forecast models and full net-worth asset/liability ledger remain planned.
- PDF is generated through the browser's Print → Save as PDF flow; a dedicated PDF report engine is a later enhancement.
- IndexedDB data is local to this browser/device. Export backups regularly; clearing Safari website data can erase records.

## Suggested production deployment
Deploy the folder to an HTTPS static host. For reliable cross-device sync and automated cloud backups, add authentication and a secured database service in a separate backend stage. Do not put cloud service secrets in browser code.
