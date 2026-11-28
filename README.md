# EduMission LK - Official Mobile App (Android & iOS)

This repository contains the standalone mobile application wrapper for [EduMission LK](https://edumissionlk.site), powered by **Capacitor**.

## Features
- **Direct Live Connection**: Seamlessly loads `https://edumissionlk.site` with native shell performance.
- **Auto APK Generator**: Powered by GitHub Actions. Every push to `main` builds a fresh `EduMissionLK-v1.0.0-debug.apk` in the **Actions** tab.
- **Native Android Download Manager**: Automatic support for downloading A/L past papers, model papers, and PDFs directly to the phone's Downloads directory.
- **Hardware Back Button Handling**: Smooth back navigation between past papers and learning pages without accidentally exiting the app.
- **Offline Fallback**: Displays a custom offline reconnection screen if mobile data or Wi-Fi is disconnected.

## How to Get the APK
1. Push this repository to GitHub.
2. Go to the **Actions** tab on your GitHub repository.
3. Click on the latest workflow run: **Build Android APK**.
4. Scroll down to **Artifacts** and download **`EduMissionLK-Android-APK.zip`**.
5. Extract the ZIP and install `EduMissionLK-v1.0.0-debug.apk` on your Android phone!
