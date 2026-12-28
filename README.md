# Splashdash

A mobile-first 3D momentum platformer vertical slice. The Coast Circuit includes ramps, boost strips, a water gap, corrupted targets, a shrink pool, a low passage and a lightweight switch.

## Run locally

Install Node.js 20 or newer, then run from this folder.

```sh
npm start
```

Open http://localhost:8080. Three.js is bundled in `vendor/`, so playing requires no external downloads or npm install. Set the `PORT` environment variable to change the port.

## Test on a phone

Connect the phone and computer to the same Wi-Fi network. Start the server, then open `http://COMPUTER_LAN_IP:8080` in Safari or Chrome on the phone. Use your computer's local network address in place of the placeholder. The computer must allow incoming connections to the selected port. Landscape gives the controls more room, and portrait also works.

Drag the left stick to move. Swipe the scene to orbit the camera and tap the circular arrow to recenter. **High** launches a higher jump and can be tapped once again in the air. It slows horizontal motion and cannot homing attack. **Dash** launches a lower, momentum-preserving jump and locks onto a nearby marked enemy. Tap again near the next target to chain attacks. Dash also strikes on contact during its active window.

The violet pool shrinks the blob for the passage. The pink switch activates at low mass, and gold paint pickups restore mass. Unarmed enemy contact drains mass and grants brief invulnerability. Falling or losing too much mass returns you to the latest checkpoint.

Pair a standard-mapped controller with the phone and press a button to activate it. The left stick moves, the right stick orbits, A / Cross triggers High, B / Circle or the right trigger triggers Dash, Y / Triangle or the left shoulder resets the camera, and Start pauses or resumes. On-screen controls fade when a controller is detected. Browser and OS controller support can vary by device.

## Tune and verify

Edit `TUNE` at the top of `src/physics.js` for acceleration, speed, slope force, jump velocities, damage and minimum mass. Physics uses a fixed 120 Hz step. `src/world.js` contains the Three.js scene and procedural models, `src/input.js` handles touch and gamepads, and `src/main.js` connects the simulation, camera and HUD.

```sh
npm test
npm run build
```

The build copies the static game into `www/`. Tests cover jump exclusivity, homing, damage, the passage, respawning and course completion.

## Package for iOS with Capacitor

On a Mac with a compatible Xcode installation and Apple signing configured, run these commands in the project folder. The included Capacitor configuration uses `www` as the web directory. Replace `com.example.splashdash` in `capacitor.config.json` with your app's unique identifier before creating the native project.

```sh
npm install @capacitor/core @capacitor/ios
npm install -D @capacitor/cli
npm run build
npx cap add ios
npx cap sync ios
npx cap open ios
```

In Xcode, select a signing team and a device or simulator, then run. Set supported orientations and app icons in the native project as desired. After web changes, run `npm run build` and `npx cap sync ios` again. Native iOS builds and signing require macOS and Xcode.

For Android, install `@capacitor/android` and use `npx cap add android`, `npx cap sync android` and `npx cap open android` with Android Studio.

See the [Capacitor setup guide](https://capacitorjs.com/docs/getting-started) and [iOS guide](https://capacitorjs.com/docs/ios) for platform requirements. Three.js is distributed under the license in `vendor/THREE-LICENSE.txt`.

## Build an unsigned IPA without owning a Mac

The included `.github/workflows/ios-unsigned.yml` runs Xcode on a GitHub-hosted macOS runner. It builds an unsigned device app and packages it as an IPA for a sideloading tool such as SideStore to sign.

1. Put the contents of this folder in a GitHub repository, including the `.github` folder.
2. Open the repository's **Actions** tab, select **Build unsigned iOS IPA**, then choose **Run workflow**.
3. When the run finishes, download **Splashdash-unsigned-IPA** from its artifacts and extract the ZIP to get `Splashdash.ipa`.
4. Transfer the IPA to your iPhone and open it in SideStore to install it.

GitHub Actions availability and usage limits depend on your account and repository. This workflow has not been run on a macOS runner in this project. SideStore installation and controller compatibility should be checked on the device.
