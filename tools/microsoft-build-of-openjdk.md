# Microsoft Build of OpenJDK

- **Type:** app
- **Category:** developer tools, coding
- **Official URL:** https://learn.microsoft.com/en-us/java/openjdk/download
- **Price:** Free
- **Decision:** Install
- **Safety verdict:** safe
- **Safety basis:** Official vendor
- **Last checked:** 2026-12-10

## Safety reason

First-party Microsoft build of OpenJDK. Checksum published by the vendor. Installed as a zip with no installer and no admin rights.

## Safe install

Not written yet: use Install notes and the fixes in the Safety reason.

## YOLO install

Not written yet.

## Install notes

Windows, no admin: download the zip from [https://aka.ms/download-jdk/microsoft-jdk-17.0.21.1-1-windows-x64.zip](https://aka.ms/download-jdk/microsoft-jdk-17.0.21.1-1-windows-x64.zip), check its sha256 against Microsoft's .sha256sum.txt, unzip under %LOCALAPPDATA%\\Programs\\Microsoft, and set JAVA_HOME only in the build shell. Purrsist uses JDK 17 for the Android Gradle build.
