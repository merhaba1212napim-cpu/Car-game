WILD ROADS Android wrapper project

Open this folder in Android Studio, allow Gradle sync, then choose:
Build > Build Bundle(s) / APK(s) > Build APK(s)

The generated debug APK will be at:
app/build/outputs/apk/debug/app-debug.apk

The game HTML is bundled in app/src/main/assets/index.html.
NOTE: The current HTML loads Three.js from jsDelivr CDN, so the first launch requires internet access. Bundle three.min.js locally and change the script src if you want a fully offline APK.
Recommended: Android Studio with JDK 17 and Android SDK Platform 35.
