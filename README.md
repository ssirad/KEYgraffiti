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

### Version for the Google Play Store

The **KEYgraffiti Android (Google Play AAB)** workflow builds a signed `.aab` file, the format the Play Store
wants. It never starts by itself: start it from Codemagic with **Start new build**.

1. Create an upload key once (Android Studio, or `keytool -genkey -v -keystore keygraffiti.jks -keyalg RSA -keysize 2048 -validity 10000 -alias upload`).
   **Keep the `.jks` file and its passwords safe**: without them you can't update the app.
2. In Codemagic: **Team settings → Code signing identities → Android keystores**, upload the `.jks` with
   the reference name `keygraffiti_upload`.
3. Start the workflow and download the `.aab` from the build page.
4. Upload the first `.aab` by hand in the Play Console. After that you can turn on the automatic upload
   at the end of `codemagic.yaml`.

Each build gets a higher version number on its own (the Codemagic build number).

## Connecting Spotify

The Music panel (top left) lets you browse your playlists, liked songs and recently played songs and pick
one to play. The music plays from the Spotify app; KEYgraffiti only controls it. Picking songs and the
play/pause/next buttons need **Spotify Premium**.
The Music button only appears once the Client ID is filled in (step 4 below). Logging out of your profile also
disconnects Spotify.

1. Go to [developer.spotify.com](https://developer.spotify.com/dashboard), sign in and click **Create app**.
2. Add these **Redirect URIs**:
   - `com.keygraffiti.app://spotify` (for the Android app)
   - the address of the web version, if you use one (for example `https://your-site.netlify.app/`)
3. Tick **Web API** and save.
4. Copy the **Client ID** and paste it in `index.html`, in the line `const SPOTIFY_CLIENT_ID = '';`
   (it is not a secret).
5. While the Spotify app is in development mode, only the accounts you add under **User Management**
   in the dashboard can sign in.

If a song does not start, open the Spotify app on your phone for a moment and try again.

## Painting on the real wall (stencil)

Open your card → **Tools** → **Wall**. The camera view splits the wall into parts (the wall it suggests is light green): plaster, bricks,
door, window, floor and so on. Pinch a part to pick it, pinch it again to remove it (with the headset, the
viewer's button picks the part under the crosshair in the middle; without it, tap the part). At the start, after the hands are
recognized, the app asks for a click with one hand (pinch index and thumb); then, with the back camera, this
screen opens by itself. The parts it recognizes are labeled **WALL**, **FLOOR** and **CEILING**:
the phone's tilt tells them apart (what is below the horizon is the floor). **Find wall** and **Find floor** pick
them in one go. When you press **Done**, the spray only
lands inside the picked parts, like masking tape, and a green line shows their edge. **Stencil** in the
Tools tab turns this on and off; the eraser works everywhere.

The phone camera can't measure depth, so parts are found by their color. They work best on walls with even
light, and the parts stay where they were as long as the view tracking stays aligned (use **Recenter** if
it drifts).

With the back camera, your hand is drawn in front of the paint, as if the colors were really on the wall
behind it. With the front camera (facing you) the paint stays on top, as before. Switch camera in **Settings → Other → Camera**
(the app always starts with the back camera).

## Installing the APK on your phone

1. Copy the `.apk` file to your Android phone (or download it straight from the Codemagic build page on the phone).
2. Open it: the phone asks you to allow installs from this source, confirm.
3. The first time you open KEYgraffiti, allow access to the camera and motion sensors.

Photos and videos open the Android share menu: from there you can save them to the gallery, Google Photos, Drive and so on. Videos show one eye only,
even with the headset.

Your painting is saved on the phone: when you open the app again, your last piece appears in front of you.
Logging out of your profile deletes it.

## Updating the app

Edit the files, commit and push to `main`: Codemagic builds the new APK, which you install over the old one.

## Still to do

- **Play Store:** the current APK is a test build. Publishing needs a signed build (an `.aab` file)
  and a Google developer account ($25, one time only). New personal accounts must also run a test
  with other people before Google lets them publish.
