# Plant Care

A phone app for looking after house and garden plants: daily care jobs, moisture-meter watering, photo health checks, illustrated how-to guides, AI conversations about each job, a photo gallery to compare growth, and calendar reminders. English and Slovak (switch in Settings).

Each person's plants and photos stay on their own phone. Photo checks and questions use the person's own AI key (Google Gemini has a free allowance; Anthropic Claude is pay as you go).

## Install on Android

1. Open the latest release under **Releases** on your phone.
2. Download `PlantCare-x.y.z.apk` and open it.
3. Allow "Install unknown apps" for your browser when Android asks.

## Use in a browser

`web/index.html` is the same app. If GitHub Pages is switched on for this repository (Settings → Pages → Source: GitHub Actions), it is published automatically on every change.

## How it is built

- `app/` is a small Android app that shows `app/src/main/assets/index.html` in a WebView, with camera/photo picking and saving backups and calendar files to Downloads.
- `.github/workflows/android.yml` builds the APK on GitHub and attaches it to a release on every push to `main`.
- To update the app, replace both `web/index.html` and `app/src/main/assets/index.html` with the new version.

### Signing

Without signing secrets the APK is signed with a temporary debug key, so each new build may need uninstalling the previous one first. To sign with your own key, add these repository secrets: `KEYSTORE_BASE64` (your .jks file, base64-encoded), `KEYSTORE_PASSWORD`, `KEY_ALIAS`, `KEY_PASSWORD`.

---

## Slovensky

Aplikácia na starostlivosť o izbové aj záhradné rastliny, po slovensky aj anglicky (prepína sa v Nastaveniach).

**Inštalácia na Android:** v mobile otvor najnovšie vydanie v časti **Releases**, stiahni súbor `PlantCare-…apk`, otvor ho a povoľ inštaláciu z neznámych zdrojov.
