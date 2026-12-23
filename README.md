# DESK AI (starter project)

Offline-first Android desk assistant starter. Minimum SDK 21 (Android 5.0).

## Included
- Minimal two-eye face and digital clock/date
- Android Text-to-Speech output
- Basic voice command matching for time, date, alarm, YouTube and camera
- A one-minute test reminder notification
- GitHub Actions workflow that builds and uploads a debug APK

## Important limitations
- Android's built-in `SpeechRecognizer` may use a network service. It is NOT guaranteed to work offline, and this project does not bundle an offline Bangla/Banglish acoustic model.
- Continuous listening is a user-started, foreground-screen recognition loop prototype. It is not an always-on background microphone service. Recognition can stop on errors, and Android/device battery and privacy restrictions apply.
- Weather needs internet for fresh data.
- This is an early starter build, not a finished release app. It has not been device-tested on Android 6 or 10 yet.

## Build APK using only your phone
1. Create a new GitHub repository.
2. Extract this ZIP and upload all its files and folders to the repository root. Keep `.github/workflows/android.yml` in place.
3. Open the repository's **Actions** tab.
4. Select **Build DESK AI APK** and press **Run workflow**. A push to `main` or `master` also starts a build.
5. Open the completed workflow run and download the `DESK-AI-debug-apk` artifact.
6. Extract that downloaded artifact ZIP and install `app-debug.apk`.

If GitHub Actions reports a build error, open the failed run and share the error log so the project can be corrected.
