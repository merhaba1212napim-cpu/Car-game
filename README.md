# WILD ROADS Android

This repository builds the WILD ROADS HTML/Three.js game as an Android APK using GitHub Actions. No Android Studio or local Android SDK is required on the phone.

## Build APK

1. Push this project to the `main` branch, or open **Actions → Build WILD ROADS APK → Run workflow**.
2. Wait for the workflow to finish successfully.
3. Open the completed run and download the `WILD-ROADS-debug-apk` artifact.
4. Extract the ZIP and install `app-debug.apk` on Android.

The current game uses Three.js from jsDelivr, so an internet connection is required when launching the game. The APK wrapper itself is native Android WebView. The app is landscape-locked.

## Termux upload (Android)

Install tools:

```sh
pkg update && pkg install git gh unzip
```

Authenticate safely with GitHub (device/browser login):

```sh
gh auth login
```

Clone the repository and extract this project ZIP into it:

```sh
cd ~
git clone https://github.com/merhaba1212napim-cpu/Car-game.git
cd Car-game
unzip -o ~/storage/downloads/WildRoads-GitHub-Project.zip -d .
```

If Android's Downloads folder is not accessible, run `termux-setup-storage` once and adjust the ZIP path. Then commit and push:

```sh
git add .
git config user.name "YOUR_GITHUB_USERNAME"
git config user.email "YOUR_GITHUB_EMAIL"
git commit -m "Add WILD ROADS Android project and APK workflow"
git branch -M main
git push -u origin main
```

GitHub Actions starts automatically after the push. APKs are downloadable from the workflow run's Artifacts section.
