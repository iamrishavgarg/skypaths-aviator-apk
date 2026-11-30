# SkyPaths Aviator — Android APK

SkyPaths app with its Aviator section connected to the PakVIP server (`pakvip28.live`).

- **New package:** `com.skypaths.aviator` — installs as a fresh app, even if the old SkyPaths is already installed. No uninstall needed, no "Update" prompt.
- **App name:** `SkyPaths` (unchanged)
- All original screens, voice files, logo and deposit page copied byte-for-byte from the supplied APK
- Only change: 7 domain strings `92pak99.tech` → `pakvip28.live`, plus the new package identity
- Owner prediction feed served by `/api/owner/aviator/next` on the PakVIP VPS (verified round-for-round against settlement)
- Signed with the standard Android debug key

Download: `SkyPaths.apk` in this repository.
Live page: https://iamrishavgarg.github.io/skypaths-aviator-apk/
