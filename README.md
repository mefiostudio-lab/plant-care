# Leaf Buddy

A phone app that acts as your own digital gardener for house and garden plants: daily care jobs, moisture-meter watering, photo health checks, a health history for every plant, feeding and soil pH logs, illustrated how-to guides, a chat with your gardener for each plant, a photo gallery to compare growth, calendar reminders, points, streaks and badges.

Languages: English, Slovak, German, French, Spanish, Italian, Portuguese and Polish are built in. Any other language is translated once by the user's own AI.

Each person's plants and photos stay on their own phone. Photo checks and questions use the person's own AI key (Google Gemini has a free allowance; Anthropic Claude is pay as you go).

## Install on Android

1. Open the latest release under **Releases** on your phone.
2. Download `LeafBuddy-x.y.z.apk` and open it.
3. Allow "Install unknown apps" for your browser when Android asks.

## How it is built

- `app/` is a small Android app (app ID `app.leafbuddy.care`, targets Android 16 / API 36) that shows `app/src/main/assets/index.html` in a WebView, with camera and photo picking, edge-to-edge layout and saving backups and calendar files to Downloads.
- `.github/workflows/android.yml` builds an APK (attached to a release) and an `.aab` app bundle for Google Play (kept as a build artifact) on every push to `main`.
- `web/index.html` is the same app for a browser.

### Signing

Add these repository secrets so every build is signed with the same upload key: `KEYSTORE_BASE64` (the .jks file, base64-encoded), `KEYSTORE_PASSWORD`, `KEY_ALIAS`, `KEY_PASSWORD`. Without them, builds use a temporary key and are for testing only.
