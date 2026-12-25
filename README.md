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

The Android app loads the original calculator from local assets with no browser address bar or extra app UI. A GitHub Actions workflow is prepared locally to build a debug-signed APK and publish it to the `apk-latest` GitHub Release; adding workflow files requires GitHub App workflow permission.

## Live version

After GitHub Pages is enabled for this repository, the shared Pages link will show two options: **Download APK** and **Open in Browser**. The landing page is `index.html`; the original calculator is preserved unchanged in `calculator.html` and inside the Android app.
