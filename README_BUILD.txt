ECLIPSE LEGENDS — Android Project + Phone-only Cloud Build

This is source code, not an APK. A GitHub Actions workflow is included to compile a debug APK in the cloud, so a computer is not required.

PHONE-ONLY STEPS
1. Download and extract this ZIP using a file manager app that supports ZIP extraction.
2. In your phone browser, sign in/create a GitHub account and create a new repository.
3. Upload the extracted project files/folders to the repository root (ensure .github/workflows/android-apk.yml is included).
4. Open the repository > Actions. Enable workflows if GitHub asks.
5. Select "Build ECLIPSE LEGENDS APK" > Run workflow, or push/upload to main to trigger it.
6. Wait for the workflow to finish green. Open its run page, scroll to Artifacts, and download "Eclipse-Legends-debug-apk".
7. Extract the downloaded artifact ZIP to find app-debug.apk. Tap it to install; Android may ask to allow installs from your browser/files app.

REQUIREMENTS
- Phone browser and GitHub account
- Internet access
- Android may need permission to install unknown apps for the browser/file manager

This workflow builds a debug APK using Android Gradle Plugin 8.6.1 and Java 17. This build has not been executed/tested in this environment. The game is a simple prototype, not the finished full game.
