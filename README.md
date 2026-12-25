# Digital Calculator

A simple, responsive digital calculator built with HTML, CSS, and JavaScript.

## Download the Android APK

**[Download Digital-Calculator.apk](https://github.com/cutehujur51-hub/Digital-Calculator/releases/download/apk-latest/Digital-Calculator.apk)**

You can also open the [latest APK release](https://github.com/cutehujur51-hub/Digital-Calculator/releases/tag/apk-latest).

The APK is debug-signed for direct download and installation; it is not a Play Store release build. Android may ask you to allow installation from your browser or file manager.

## Features

- Basic arithmetic operations
- Responsive design for mobile and desktop
- Currency conversion support through an external exchange-rate API
- Android WebView app that loads the calculator from local assets, so the calculator works offline; live currency rates need internet access

## Run locally

Open `index.html` in any modern web browser. No build step or installation is required.

## Build the APK

GitHub Actions builds the APK automatically when the calculator or Android project changes on the `main` branch. The workflow copies `index.html` into the Android app assets, builds a debug-signed APK, uploads it as a workflow artifact, and publishes it to the `apk-latest` GitHub Release.

## Live version

After GitHub Pages is enabled for this repository, the calculator will be available from the repository's Pages URL.
