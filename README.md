# Bubble Pop Galaxy

[Download the offline game](https://github.com/ashishiitkgp24-lgtm/BubbleSort/raw/refs/heads/main/game/Play-Bubble-Pop-Galaxy.html) · [Download the source](https://github.com/ashishiitkgp24-lgtm/BubbleSort/raw/refs/heads/main/game/Bubble-Pop-Galaxy.zip) · [Android builds](https://github.com/ashishiitkgp24-lgtm/BubbleSort/actions/workflows/build.yml)

Open the downloaded HTML in a modern browser. Aim and release to match three or more bubbles. Check the objective before spending your last shot. On marked boards you need to free every target, even if your score already qualifies for three stars.

Adventure has 200 levels. Daily puzzles and Endless mode are also available offline. Saves stay on the device. Browser saves for local files can depend on the browser and file location.

## What changed in 1.9.0

- All 128 marked boards now have different target layouts. Previously every one placed a goal in the upper-left corner.
- The last target has a contrasting ring. Shot previews and the end screen explain what remains.
- Fine aim lets you line up a shot, adjust left or right, swap bubble colors and press Shoot. Done restores normal aiming.
- The swap button keeps its tap area during animations. Leaving with a newly activated Guide asks for confirmation.
- Earlier boards remain available for existing saves and retries.

The same automated strategy at 0.01-radian intervals cleared 198 of 200 boards, including 49 of the last 50. It missed levels 150 and 180. Both have verified winning routes. These results measure a simulated player. Physical touchscreen testing is still needed.

## Run from source

The ZIP in `game/` contains TypeScript, level data, tests, the Android host, bundled fonts and their licenses. From a clean checkout with Node 24 and Python 3 installed, run

```sh
cd game
unzip Bubble-Pop-Galaxy.zip
npm ci
npm test
npm run test:release
npm run build
npm run dev
```

With Chrome installed, run `PLAYWRIGHT_CHANNEL=chrome npm run test:e2e`. To create the standalone file, run `npm run build:preview`. The output is in `releases/`. Update the source ZIP and the matching HTML together when publishing changes. Exclude dependencies, builds, evidence, environment files and keys.

## Android test build

Open **Actions → Build App → Run workflow** or update the source ZIP on main. Download the artifact from a successful run. It contains a test APK for Android 8 or later, its SHA-256 checksum, the offline HTML and an unsigned Android App Bundle.

The workflow uses the game's Android host with ads disabled and no internet permission. It has read-only repository access. Each runner generates a temporary test key. APKs from separate runs may require uninstalling the previous test app, which erases its local progress. The unsigned bundle needs a publisher identity, release signing and store readiness checks before distribution.

To build locally, set `BPG_JDK` to JDK 17, `BPG_ANDROID_SDK` to an SDK with platform 36 and build tools 35.0.0, and `BPG_BUNDLETOOL` to bundletool 1.18.3. Run `npm run build:aab` from the extracted game directory. This also builds and verifies the test APK.

The original template's `builder/` and `prompts/` are unused. App identity and permissions come from `android/AndroidManifest.xml` inside the source ZIP.
