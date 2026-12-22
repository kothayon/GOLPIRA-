# GolpoVerse Android (Trusted Web Activity)

This folder contains the Bubblewrap Trusted Web Activity configuration for the existing GolpoVerse PWA.

- App label: GolpoVerse
- Android application ID: `com.golpaverse.app`
- Website/PWA: https://golpaverse.vercel.app/
- Web manifest: https://golpaverse.vercel.app/manifest.webmanifest

The Android app opens the same PWA origin. It does not create a second database or a second approval queue; sign-in, stories, and moderation continue to use the website's existing Supabase integration.

## Build from GitHub Actions

1. Open the repository's **Actions** tab.
2. Select **Build GolpoVerse Android (unsigned)**.
3. Tap **Run workflow**.
4. When the run finishes, download the `golpaverse-android-unsigned` artifact.

The unsigned output is for build verification only. It is NOT ready to install or publish to Google Play. A release must be signed with a persistent private upload key. Never commit a keystore or passwords to this repository.

## Before a Play Store release

1. Create and securely back up the release keystore. Losing it can prevent future app updates.
2. Build a signed APK/AAB using GitHub Actions secrets (keystore file, keystore password, key password, and alias).
3. Add the release signing certificate SHA-256 fingerprint to `https://golpaverse.vercel.app/.well-known/assetlinks.json` so Android can verify the website/app relationship.
4. Test login, external story links, navigation/back behavior, downloads, ads, and admin approval on real Android devices.
5. Complete Play Console's current account, testing, privacy, and app-content requirements.

## Important

- This is a TWA wrapper, not a separate native Android UI.
- The same Supabase backend is shared because the app opens the existing website.
- Offline reading of individual stories is not implemented by this wrapper; that needs a separate website feature.
- Do not publish until the TWA validation and Digital Asset Links verification pass.
