# Sajeda Gafur Model Madrasa (SGMM) - Android Application

Package Name: `com.sgmm.madrasa`  
Portal URL: `https://sikkha.pro/g/3b5207`

## Option 1: Build APK Online (Without Installing Android Studio)
1. Create a new free repository on **GitHub** (github.com).
2. Upload all extracted files from this ZIP into the repository (make sure `.github/workflows/build-apk.yml` is included).
3. Open the **Actions** tab in your GitHub repository.
4. Click **Build SGMM Android APK** -> **Run workflow** (it also runs automatically on push).
5. Once finished (~2 minutes), download **SGMM-app-debug-apk** from the Artifacts section and install `app-debug.apk` on your Android phone.

## Option 2: Build APK in Android Studio
1. Extract the ZIP folder.
2. Open **Android Studio** -> **Open** -> select the extracted folder.
3. Wait for Gradle Sync to finish.
4. Click **Build -> Build Bundle(s) / APK(s) -> Build APK(s)** (or Run directly on your device).
