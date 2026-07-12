# EMI Calculator — Android App (Capacitor)

Your HTML/CSS/JS EMI calculator, wrapped as a fully offline native Android app.

## What's in this project

```
emi-calculator-app/
├── package.json            # Capacitor deps + build scripts
├── capacitor.config.json   # App id, name, web asset folder
├── .gitignore
├── www/
│   └── index.html          # Your calculator (unchanged logic, 100% offline — no external calls)
└── android/                 # Generated in Step 2 below (not included yet — needs `cap add android`)
```

The calculator itself has zero network calls (no CDN scripts, no fonts, no APIs) — it already
runs fully client-side, so it needs nothing extra to work offline.

## Prerequisites (install once on your machine)

1. **Node.js** 18+ and npm — https://nodejs.org
2. **Android Studio** (includes Android SDK + Gradle) — https://developer.android.com/studio
3. Java JDK 17 (Android Studio bundles one; make sure `JAVA_HOME` points to it)

## Step 1 — Install dependencies

Unzip the project, then from the project root:

```bash
cd emi-calculator-app
npm install
```

## Step 2 — Add the Android platform

This generates the full native `android/` project (Gradle files, Android manifest, launcher icons, etc.):

```bash
npx cap add android
```

## Step 3 — Sync your web assets into the native project

Run this any time you change files in `www/`:

```bash
npx cap sync android
```

## Step 4 — Build the APK

**Option A: Command line (fastest, no Android Studio UI needed)**

```bash
cd android
./gradlew assembleDebug
```

The debug APK will be at:
```
android/app/build/outputs/apk/debug/app-debug.apk
```

Install it on a connected device/emulator:
```bash
adb install -r app/build/outputs/apk/debug/app-debug.apk
```

**Option B: Android Studio (better for testing/debugging)**

```bash
npx cap open android
```
This opens the project in Android Studio. Click **Run ▶** to deploy to an emulator or
connected phone, or use **Build > Build Bundle(s) / APK(s) > Build APK(s)**.

## Building a signed release APK (for installing outside Android Studio, or Play Store)

1. Generate a keystore (one-time):
   ```bash
   keytool -genkey -v -keystore emi-calculator.keystore -alias emi-calculator \
     -keyalg RSA -keysize 2048 -validity 10000
   ```
2. Create `android/key.properties`:
   ```
   storePassword=YOUR_STORE_PASSWORD
   keyPassword=YOUR_KEY_PASSWORD
   keyAlias=emi-calculator
   storeFile=../emi-calculator.keystore
   ```
3. In `android/app/build.gradle`, add signing config referencing `key.properties`
   (Android Studio's Build > Generate Signed Bundle/APK wizard can do this for you
   automatically — easiest path if you're not comfortable editing Gradle by hand).
4. Build:
   ```bash
   cd android
   ./gradlew assembleRelease
   ```
   Output: `android/app/build/outputs/apk/release/app-release.apk`

## Confirming it's fully offline

- `capacitor.config.json` has no remote `server.url` set, so the app loads `www/index.html`
  directly from the device's local storage — not from any website.
- Turn on **Airplane Mode** on your phone after installing and the app will work identically,
  since there are no external script/font/API calls anywhere in `index.html`.

## Customizing app name / icon / package id later

- App name & package id: edit `capacitor.config.json` (`appName`, `appId`), then re-run
  `npx cap sync android`. Changing `appId` after `cap add android` requires deleting and
  re-adding the `android/` folder, or manually renaming the package in Android Studio.
- Launcher icon: use Android Studio's **Image Asset Studio** (right-click `res/` folder →
  New > Image Asset) to generate all icon densities from a single PNG.

## Updating the calculator later

Just edit `www/index.html`, then:
```bash
npx cap sync android
cd android && ./gradlew assembleDebug
```
