REASONING MASTER - Android APK project

This is a starter offline Android app project. It wraps its own bundled HTML app in Android WebView,
so it runs as a normal Android app and does not open Chrome. Question data is stored locally on the phone.

BUILD APK USING GITHUB (no Android Studio needed):
1. On your phone, open github.com and sign in/create an account.
2. Create a NEW repository named reasoning-master (Public or Private).
3. Upload the CONTENTS of this folder to the repository (not the outer folder).
4. Open the repository -> Actions -> "Build Android APK" -> Run workflow.
   If Actions asks for permission, enable workflows.
5. Wait until the run finishes with a green check.
6. Open that completed run -> Artifacts -> REASONING-MASTER-APK -> Download.
7. Extract the downloaded artifact ZIP. Inside is app-debug.apk. Tap it to install.
   Android may ask permission to install unknown apps; allow it for the browser/file manager you used.

IMPORTANT:
- This project is not itself an APK. GitHub Actions compiles the APK.
- This starter app works offline and stores questions on this phone.
- Question entry is manual. Automatic OCR from question/answer-key images is NOT included.
- Backup/restore is available as copy/paste JSON in the app.
- A debug APK is for personal testing. Do not share it as a production release.
