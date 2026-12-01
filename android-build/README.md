# Android APK build

`.github/workflows/android.yml` builds the APK on every push to `main` and publishes it
as the GitHub release **apk** (file `penya-post.apk`). It wraps the same web app
(index.html, assets, fonts) with Capacitor, so the app works offline.

Signing: if the repository secrets `ANDROID_KEYSTORE_BASE64` and `ANDROID_KEYSTORE_PASSWORD`
are set, that key is used (so new versions install as updates). Otherwise the build signs
with the Android debug key of that run, which means a new version needs the old app
uninstalled first.
