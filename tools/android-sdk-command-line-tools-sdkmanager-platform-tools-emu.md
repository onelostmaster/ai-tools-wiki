# Android SDK command-line tools (sdkmanager, platform-tools, emulator)

- **Type:** CLI
- **Category:** developer tools, coding
- **Official URL:** https://developer.android.com/tools
- **Price:** Free
- **Decision:** Install
- **Safety verdict:** safe
- **Safety basis:** Official vendor
- **Last checked:** 2026-12-10

## Safety reason

First-party Google tools from Google's SDK repository, checksums in Google's manifest. adb asks for a firewall rule on first run; decline it, adb needs only [localhost](http://localhost) for the emulator.

## Safe install

Not written yet: use Install notes and the fixes in the Safety reason.

## YOLO install

Not written yet.

## Install notes

Windows, no admin: unzip commandlinetools-win-17093898_[latest.zip](http://latest.zip) (sha1 967ec3b35648fec8bb5720e2745b04073767a1ce in Google's repository2-3.xml) to %LOCALAPPDATA%\\Android\\Sdk\\cmdline-tools\\latest, then install packages with the SDK manager (it checks each package's checksum). Under cmd, sdkmanager splits names at ';', so use the slash names. Do not run 'android init' (it installs agent skills). The emulator runs headless with WHPX and needs no Windows feature change on this PC.
