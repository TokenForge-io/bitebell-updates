# bitebell-updates

Update files for the BiteBell Android apps (IMT Nagpur). **This repository must stay public**: the apps download from it without logging in.

| File | What it is |
|---|---|
| `latest.json` | The newest version of each app. Installed apps check it when opened and every 30 minutes. |
| `student-<version>.zip`, `owner-<version>.zip` | App screens and features. Downloaded automatically and applied the next time the app is opened (checked with sha256). |
| `BiteBell-Student.apk`, `BiteBell-CanteenOwner.apk` | Full Android apps, for new installs and for the rare updates that need a new app. |

It contains no source code and no secret keys. The Supabase URL and publishable key inside the bundles are public by design (the same ones built into the APKs); the database is protected by its security rules.

Published with `npm run publish-update` from the BiteBell project.
