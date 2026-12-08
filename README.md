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

## Connecting Spotify

The Music panel (top left) lets you browse your playlists, liked songs and recently played songs and pick
one to play. The music plays from the Spotify app; KEYgraffiti only controls it. Picking songs and the
play/pause/next buttons need **Spotify Premium**.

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

Open your card → **Tools** → **Wall**. The camera view splits the wall into colored parts: plaster, bricks,
door, window, floor and so on. Pinch a part to pick it, pinch it again to remove it (with the headset, the
viewer's button picks the part under the crosshair in the middle; without it, tap the part). **Find wall**
picks the biggest part in the middle of what you're looking at. When you press **Done**, the spray only
lands inside the picked parts, like masking tape, and a green line shows their edge. **Stencil** in the
Tools tab turns this on and off; the eraser works everywhere.

The phone camera can't measure depth, so parts are found by their color. They work best on walls with even
light, and the parts stay where they were as long as the view tracking stays aligned (use **Recenter** if
it drifts).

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
