HOW TO TURN THIS PROJECT INTO AN APK
=====================================
One-time setup:
  1. Install Android Studio (free): https://developer.android.com/studio
  2. Open Android Studio, choose  Open  and select THIS folder.
  3. Wait for "Gradle sync" to finish (first time needs internet and a few minutes).
     If it offers to upgrade Gradle / Android Gradle Plugin, you may accept or ignore.

Make the APK:
  4. Menu:  Build > Build Bundle(s) / APK(s) > Build APK(s)
  5. When it says "APK(s) generated successfully", click "locate".
     The file is:  app\build\outputs\apk\debug\app-debug.apk

Install on your phone:
  6. Copy app-debug.apk to the phone (USB cable, Google Drive, or email to yourself).
  7. Tap it on the phone. If asked, allow "Install unknown apps" for that file app.

Updating the app later: run ApkMaker again with the new index.html, or just replace
  app\src\main\assets\www\index.html  in this project and rebuild.

Notes:
  - Your page is stored inside the app and runs offline.
  - Anything your page loads from the internet (for example the Clippy helper) still needs a connection.
