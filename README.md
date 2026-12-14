# Tidepool for Mac

[Get the latest release](https://github.com/jacodecob/tidepool-releases/releases/latest)

Tidepool is a preview browser for Apple Silicon Macs. It uses a development snapshot of Chromium. Keep sensitive work in a maintained stable browser.

## Install

Download the file named `Tidepool-<version>-arm64.zip` under Assets. Unzip it, move **Tidepool.app** to **Applications**, then open it there. Mac releases are Developer ID signed and notarized by Apple.

## Update

Starting with 0.15.0, Tidepool checks GitHub for a signed release at launch and every six hours while running. You can also choose **Tidepool → Check for Updates**. Choose **Download Update**, then **Update and Relaunch** when you're ready. Save unfinished work before restarting.

If you have an earlier copy, quit Tidepool and replace the app in Applications once using the latest ZIP. Keep your existing profile.

Update checks request public release metadata from GitHub. They send no browsing history or tab contents. The browser verifies the signed manifest, downloaded archive, and extracted app before installation.

## Release files

- `Tidepool-<version>-arm64.zip` contains the browser.
- `release.json` is the signed update manifest.
- `Third-party.zip` contains notices, blocker source, build inputs and modifications. See `chrome://credits` in Tidepool for Chromium component notices.

GitHub's automatically generated source archives contain this repository's documentation.
