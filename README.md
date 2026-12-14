# Shankar Translator

A mobile-first translation PWA with Odia, English, Hindi and additional language choices.

## Features
- Responsive glass-style interface
- Translation through a browser-accessible Google Translate endpoint
- Language selection and swap
- Voice input where browser support and microphone permission are available
- Text-to-speech where installed voices support the selected language
- Copy and share
- Local translation history and favourites
- Offline app shell and local history

## Important limitations
- Live translation requires internet access.
- The app uses an unofficial Google Translate web endpoint (`translate.googleapis.com`). It is not an official Google Cloud Translation API. Google may change, rate-limit or block it at any time. Do not rely on it for business-critical or confidential text.
- Voice input depends on browser/device support. Odia speech recognition and speech synthesis may not be available on every Android device.
- Offline mode caches the app interface; it does not provide offline machine translation.
- APK packaging is a separate step. The PWA can be installed from a supported browser; a signed APK requires an Android packaging workflow.

## Deploy free on GitHub Pages
1. Create a GitHub repository named `shankar-translator`.
2. Upload all files and folders from this project to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select **main** and **/(root)**, then Save.
6. Wait for the published URL, usually `https://YOUR-USERNAME.github.io/shankar-translator/`.
7. Open the HTTPS URL in Chrome on Android → menu → **Install app** or **Add to Home screen**.

## APK route
After publishing the PWA, use PWABuilder (https://www.pwabuilder.com/) with the published HTTPS URL to inspect the PWA and follow its Android/Trusted Web Activity packaging flow. APK signing and Android package generation may require Android build tools or a supported cloud build. Check the generated package before distributing it.

## Local preview
Serve the folder over localhost (not by opening `index.html` as a file), for example with VS Code Live Server or `python -m http.server 8000`.


## Fix for repositories with root-level icons
This version intentionally keeps `icon-192.png`, `icon-512.png`, and `icon.svg` in the repository root. The manifest, HTML and service worker paths have been aligned to that layout.
