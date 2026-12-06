# KEYgraffiti

Paint graffiti on real walls with your hands, in augmented reality.

## What's in the project

| File | What it does |
|---|---|
| `index.html` | the app |
| `manifest.webmanifest` | the app's name, icon and colors |
| `sw.js` | makes the app open faster, even on a weak connection |
| `icons/` | app icons for the web version |
| `assets/` | source images for the Android app icon (the graffiti K) |
| `fonts/` | street fonts (Sedgwick Ave Display and Permanent Marker, free licenses) |
| `codemagic.yaml` | instructions for Codemagic, which turns the app into an Android APK |

## Building the Android app with Codemagic

The Android project is not in the repository: Codemagic creates it from scratch on every build with
Capacitor, starting from the files above. During the build Codemagic also:

- downloads the hand tracking files into the app, so hands work without internet;
- installs the plugins to save/share photos and videos and to vibrate;
- creates the app icon from the `assets/` folder.

1. Go to [codemagic.io](https://codemagic.io) and sign in with your GitHub account.
2. Click **Add application**, pick the **KEYgraffiti** repository and choose **Other** as the project type.
3. Codemagic finds `codemagic.yaml` on its own, with the **KEYgraffiti Android (test APK)** workflow.
4. Click **Start new build**. After a few minutes, download the `.apk` file from the build page.

Every time you push changes to the `main` branch on GitHub, Codemagic builds a new APK automatically.

## Installing the APK on your phone

1. Copy the `.apk` file to your Android phone (or download it straight from the Codemagic build page on the phone).
2. Open it: the phone asks you to allow installs from this source, confirm.
3. The first time you open KEYgraffiti, allow access to the camera and motion sensors.

Photos and videos open the Android share menu: from there you can save them to the gallery, Google Photos, Drive and so on.

## Updating the app

Edit the files, commit and push to `main`: Codemagic builds the new APK, which you install over the old one.

## Still to do

- **Play Store:** the current APK is a test build. Publishing needs a signed build (an `.aab` file)
  and a Google developer account ($25, one time only). New personal accounts must also run a test
  with other people before Google lets them publish.
