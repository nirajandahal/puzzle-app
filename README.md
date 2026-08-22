# Swap Puzzle

A picture puzzle where you tap two tiles to trade their places. Players can use
their own photos, which stay on their device. Optional countdown timer.

Built as a single static HTML file wrapped with [Capacitor](https://capacitorjs.com)
for Android. No build step, no framework, no bundler.

---

## Quick start

### Run it in a browser

Open `www/index.html` directly, or serve it:

```bash
npm run serve
```

Serving is closer to how it behaves on a device, since IndexedDB is more
reliable over `http://` than over `file://`.

### Build an APK without installing anything

1. Push this folder to a GitHub repository.
2. Open the **Actions** tab. The build starts on push, or click
   **Build Android APK → Run workflow** to trigger it manually.
3. Wait 4–6 minutes for the first run (Gradle downloads a lot; later runs are faster).
4. Open the finished run and download **swap-puzzle-debug-apk** from the
   Artifacts section at the bottom. It arrives as a zip — unzip to get `app-debug.apk`.

### Build an APK locally instead

Requires Node 20 and JDK 21.

```bash
npm install
npm run android:add     # once only — generates the android/ folder
npm run android:sync
npm run android:apk
```

The APK lands at `android/app/build/outputs/apk/debug/app-debug.apk`.

### Install on your phone

Transfer the APK to the device (email, Drive, or USB) and tap it. Android will
block the install the first time; the prompt links to the toggle for whichever
app you are installing from. Allow it, then tap Install.

Debug APKs are signed with a throwaway key. Fine for testing, not accepted by
Google Play — that needs a release keystore.

---

## Before you publish

- [ ] Change `appId` in `capacitor.config.json`. It becomes your permanent
      package name on Google Play and **cannot be changed after publishing**.
- [ ] Change `appName` if you want a different label under the icon.
- [ ] Replace the app icon (see `npx @capacitor/assets generate`).
- [ ] Remove the **Solve** button from `www/index.html` — it exists for testing.
- [ ] Confirm the target SDK meets Google Play's current floor. The CI workflow
      prints `android/variables.gradle` on every run so you can check.
- [ ] Generate a release keystore and sign an app bundle (`.aab`, not `.apk`).
- [ ] Write a privacy policy and host it at a public URL.

---

## Project layout

```
.
├── www/
│   └── index.html              the entire game — markup, styles, logic
├── capacitor.config.json       app id, display name, web directory
├── package.json                Capacitor dependencies and helper scripts
├── .github/workflows/
│   └── android.yml             cloud APK build
└── .gitignore
```

`android/` is deliberately **not** committed. The CI workflow regenerates it on
every run, which keeps the repository small and avoids checking in thousands of
generated files. The trade-off: native customisation does not survive. Once you
start editing icons, `AndroidManifest.xml`, or `variables.gradle`, remove
`android/` from `.gitignore`, commit the folder, and the workflow will use your
committed version instead of regenerating it.

---

## How the game works

**Board state** is a single array. `pieces[slot]` holds the id of the image
fragment currently sitting in that slot. A swap is one destructuring assignment;
the board is solved when every `pieces[i] === i`.

**Shuffling** is a plain Fisher–Yates. Sliding puzzles need a parity check
because half of all permutations are unreachable, but when any two tiles may
swap, every permutation is reachable — so any shuffle is solvable. The only
guard is against dealing an already-solved board.

**Tile rendering** uses percentage background positions rather than pixel
offsets, so the board is correct at any size without recalculating on resize.

**Input** runs on Pointer Events, not HTML5 drag-and-drop, which does not fire
on touchscreens at all. A press that moves more than 10px becomes a drag;
anything less is treated as a tap.

**Images** are center-cropped to a square and downscaled to 1200px on a canvas
before storage, turning a 12MB camera photo into roughly 300KB. A separate
160px thumbnail is stored for the gallery strip.

**Storage** is IndexedDB across three stores: `library` (metadata + thumbnail),
`files` (full-size data URLs), and `settings`. Metadata is split from pixel data
so the gallery can list images without loading every full-size file into memory.
localStorage would not work here — its ~5MB cap fills after about ten images.
If IndexedDB is unavailable the app falls back to in-memory storage and tells
the user their images will not persist.

**The timer** measures wall-clock deltas rather than counting interval ticks,
because WebViews throttle timers when the app is backgrounded and a tick counter
drifts badly. It pauses when the app loses focus.

---

## Ads

Not implemented. Every ad decision routes through the `Ads` object in
`www/index.html`, which currently shows a placeholder card with a countdown so
the surrounding flow can be tested end to end.

| Hook | Fires when | Currently |
|---|---|---|
| `noteGameFinished()` | a game is solved | increments a persisted counter |
| `isInterstitialDue()` | before a new game starts | true every 2 games |
| `showInterstitial()` | when the above is true | placeholder card |
| `showRewarded()` | player taps "Watch ad for +1:00" | placeholder card, grants reward |

To wire up AdMob, install `@capacitor-community/admob` and replace the bodies of
`showInterstitial()` and `showRewarded()`. The comments inside each method mark
exactly where the plugin calls go.

One thing to preserve: `showRewarded()` returns a boolean and the caller branches
on it. Real rewarded ads only pay out if the user watches to completion, so
granting the reward unconditionally is a bug worth avoiding.

Adding ads also brings obligations that the game alone does not have: a privacy
policy URL, the Play Console Data safety declaration, an advertising-ID
disclosure, and a UMP consent form for users in the EEA, UK, and Switzerland.

---

## Permissions

None. Photo selection uses `<input type="file">`, which routes through the
Android system photo picker and grants access to only the chosen file. No
runtime permission prompt, no consent dialog. Using a native gallery plugin
instead would require declaring `READ_MEDIA_IMAGES` and writing a rationale
screen — worth remembering if you are ever tempted to switch.
