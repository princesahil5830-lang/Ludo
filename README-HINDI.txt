PRISA LUDO — ANDROID APK PROJECT

IMPORTANT
This is an Android-app project, not a GitHub Pages website project.
GitHub Actions builds an installable debug APK for you.

HOW TO USE FROM YOUR PHONE
1. Extract this ZIP on your phone.
2. Open your GitHub repository: prisa-ludo.
3. Remove the old loose index.html and old ZIP from the repository if you want a clean layout (optional).
4. Upload ALL files and folders from inside this extracted folder to the ROOT of the repository.
   Make sure .github/workflows/build-apk.yml is included. On GitHub mobile, enabling "show hidden files"
   in your file picker may be necessary to upload the .github folder.
5. Commit the files to the main branch.
6. Open the repository's Actions tab.
7. Open "Build PRISA LUDO Android APK". Wait for the run to finish with a green check.
8. Open the completed run, scroll to Artifacts, and download PRISA-LUDO-debug-APK.
9. Extract the downloaded artifact ZIP. Install app-debug.apk on your Android phone.
   Android may ask permission to install apps from your browser/file manager.

OFFLINE
The packaged game assets are local. The app can run without internet after installation.
Internet is needed for GitHub Actions to build/download the APK.

CURRENT BUILD CONTENT
- PRISA LUDO V2 board/player UI and basic offline prototype gameplay.
- Private local test mode for manually selecting dice values.

NOT YET IMPLEMENTED
- Fully verified complete Ludo rules and final token-path validation.
- The requested 5-second hold-to-skip-home-lane rule and capture-unlocks-home rule.
- A separate second-phone controller APK and local-device pairing.
These need additional development; this package does not pretend they are finished.

PACKAGE
Capacitor wraps the local game files in an Android app. GitHub Actions generates the Android project
and builds a debug APK. A signed release APK/AAB for public Play Store publishing needs a separate
release-signing setup.
