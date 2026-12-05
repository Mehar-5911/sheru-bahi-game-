# SHERU BHAI – BILLIONAIRE WARS

A playable 3D endless-runner prototype built with Three.js. The lion character and city are generated from 3D primitives, so no third-party character artwork is included.

## Play on a computer

Because this project uses JavaScript modules, run it through a local web server (do not double-click `index.html`).

1. Install Node.js (LTS).
2. Open this folder in VS Code.
3. Open Terminal and run:

   ```bash
   npm install
   npm run start
   ```
4. Open the local URL printed in the terminal.

You can also use the VS Code Live Server extension, but a simple local server is recommended.

## Controls

- Left / Right arrows or A / D: change lane
- Up arrow / W / Space: jump
- Down arrow / S: slide
- On a phone: use the on-screen controls or swipe left/right/up/down.

## Android build starter

This project includes a Capacitor Android wrapper configuration. After installing Node.js and Android Studio:

```bash
npm install
npx cap add android
npx cap sync android
npx cap open android
```

Build a signed Android App Bundle (AAB) from Android Studio for Play Console. You must configure the app icon, splash screen, privacy policy, data safety form, content rating, target API requirements and store listing before release.

## Monetization status

This ZIP does **not** contain live AdMob ads. To monetize, create your own AdMob app/ad units, integrate the official Google Mobile Ads SDK in the Android project, use Google's test ad unit IDs during development, and replace them with your own IDs only after testing. Never click your own live ads. Ads require policy review and approval; revenue is not guaranteed.

## Important limitations of this first build

- Three.js and Google Fonts are loaded from the internet, so the first run needs an internet connection.
- This is a complete playable first prototype, not a finished commercial release. Test on real Android devices, optimize performance, add licensed/original audio and art as desired, and complete Google Play testing/review before publishing.
- The name and character concept should be checked for trademark/personality rights before public commercial release, especially if “Sheru Bhai” refers to a real creator or existing character.
