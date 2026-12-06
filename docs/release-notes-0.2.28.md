# Strata 0.2.28 (pre-release): upstream 0.2.17 to 0.2.28, with the GeForce NOW fixes kept

This is a pre-release of the fork at https://github.com/0BlueYan0/GFN-Strata. The app and the Terminal are 0.2.28. Control is 0.1.75.1. The engines are the ones upstream 0.2.28 offers (0.1.67 to 0.1.74, depending on the model and the card).

## What you will notice

- **Everything upstream released from 0.2.17 to 0.2.28 is in this build.** Among it: a download service with a queue and per-file progress, using model files you already have, the Qwen4 engine, and many fixes. Upstream's notes list the details: [0.2.17](https://github.com/Niko1221/Strata/releases/tag/v0.2.17) · [0.2.18](https://github.com/Niko1221/Strata/releases/tag/v0.2.18) · [0.2.19](https://github.com/Niko1221/Strata/releases/tag/v0.2.19) · [0.2.20](https://github.com/Niko1221/Strata/releases/tag/v0.2.20) · [0.2.21](https://github.com/Niko1221/Strata/releases/tag/v0.2.21) · [0.2.22](https://github.com/Niko1221/Strata/releases/tag/v0.2.22) · [0.2.23](https://github.com/Niko1221/Strata/releases/tag/v0.2.23) · [0.2.24](https://github.com/Niko1221/Strata/releases/tag/v0.2.24) · [0.2.25](https://github.com/Niko1221/Strata/releases/tag/v0.2.25) · [0.2.26](https://github.com/Niko1221/Strata/releases/tag/v0.2.26) · [0.2.27](https://github.com/Niko1221/Strata/releases/tag/v0.2.27) · [0.2.28](https://github.com/Niko1221/Strata/releases/tag/v0.2.28).
- **The GeForce NOW fixes from 0.2.16.4 are still here:** the graphics card is read from the NVIDIA driver when `nvidia-smi` cannot be started, a settings file reached through the mounted drive is found, the settings file opens in an editor inside the app, the app's data stays in `%LOCALAPPDATA%\Strata\home`, and API requests up to 256 MiB are accepted.
- **The app and Control are still not updated from upstream.** Upstream 0.2.28 added an update that switches the running app to a new Control at once. In this build that update stays off, like the other app and Control updates. The engine is still offered by the in-app updater and by `strata update`.
- **The Traditional Chinese interface covers the new screens.** 316 new app sentences and 3 new sentences of the server web page are in Traditional Chinese.

## What we checked

- On a Windows PC: the Terminal tests for the parts the merge touched, the version test, the release version check, and the app tests that the merge changed.
- The installer was built on that PC. The Control inside it starts and reports `strata 0.2.28 (build 0.1.75.1)`. The installer itself was not run.
- The full app test run: 17 tests fail. The same 17 fail on upstream 0.2.28 without the fork's changes, on the same PC.
- A second reviewer read the merge. It found two problems, both fixed before this release: the new upstream update path did not check that app updates are off, and one test of the NVIDIA driver fallback still listed the card fields from before upstream began to read more of them.

## What we did not test

- This release on GeForce NOW.
- The full Terminal test run. It takes more than two hours on this PC and was not run.
- The new upstream features (download service, Qwen4, your own model files) on GeForce NOW.
- A PC with more than one NVIDIA card, Linux and Mac.

## Updating

- Install the new installer from https://github.com/0BlueYan0/GFN-Strata/releases over the old one.
- The in-app updater does not install the app or Control. The engine is still offered by the in-app updater and by `strata update`.

## Downloads

One Windows installer, `Strata-0.2.28-windows-x64-setup.exe`. It is not signed.
