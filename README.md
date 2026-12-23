# Study Planner Android starter

This repository packages the supplied `index.html` as an Android app using Capacitor and builds a debug APK with GitHub Actions.

## Build on a phone
1. Create a GitHub repository.
2. Upload every file and folder from this ZIP to the repository root (including `.github/workflows/build-apk.yml`).
3. Open the repository's Actions tab. If prompted, enable Actions.
4. Open **Build Study Planner APK** and tap **Run workflow**, or push/commit a change to `main`.
5. When the run succeeds, open it and download the `study-planner-debug-apk` artifact.
6. Extract the ZIP and install `app-debug.apk`.

## Important Firebase note
This APK packages the supplied web app; it does not convert browser Google popup authentication into native Android Google sign-in. Firebase Google sign-in may still fail inside the Android WebView until native Google authentication is integrated and the Android app's SHA fingerprints / OAuth configuration are registered. Test guest/local features first.
