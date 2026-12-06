# KEYgraffiti

Paint graffiti on real walls with your hands, in augmented reality.

## What's in the project

| File | What it does |
|---|---|
| `index.html` | the app |
| `manifest.webmanifest` | the app's name, icon and colors |
| `sw.js` | makes the app open faster, even on a weak connection |
| `icons/` | app icons |
| `fonts/` | street fonts (Sedgwick Ave Display and Permanent Marker, free licenses) |
| `codemagic.yaml` | instructions for Codemagic, which turns the app into an Android APK |

## Building the Android app with Codemagic

The Android project is not in the repository: Codemagic creates it from scratch on every build with
Capacitor, starting from the files above.

1. Go to [codemagic.io](https://codemagic.io) and sign in with your GitHub account.
2. Click **Add application**, pick the **KEYgraffiti** repository and choose **Other** as the project type.
3. Codemagic finds `codemagic.yaml` on its own, with the **KEYgraffiti Android (test APK)** workflow.
4. Click **Start new build**. After a few minutes, download the `.apk` file from the build page.

Every time you push changes to the `main` branch on GitHub, Codemagic builds a new APK automatically.

## Installing the APK on your phone

1. Copy the `.apk` file to your Android phone (or download it straight from the Codemagic build page on the phone).
2. Open it: the phone asks you to allow installs from this source, confirm.
3. The first time you open KEYgraffiti, allow access to the camera and motion sensors.

## Updating the app

Edit the files, commit and push to `main`: Codemagic builds the new APK, which you install over the old one.

## Still to do

- **Icon:** for now the installed app has Capacitor's default icon, not the spray can.
- **Play Store:** the current APK is a test build. Publishing needs a signed build (an `.aab` file)
  and a Google developer account ($25, one time only). New personal accounts must also run a test
  with other people before Google lets them publish.
