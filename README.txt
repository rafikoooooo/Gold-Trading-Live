
Gold Trading Live — Full package for APK build
==============================================

What's included:
- PWA files (index.html, config.js, manifest.json, service-worker.js)
- icon.png, splash.png
- bubblewrap-helper.sh (script with commands to build an APK locally)
- README (this file)

Important: I cannot build the APK inside this environment because Android SDK / Java JDK are not available here.
So I prepared the full project and build instructions so you can generate the APK locally (or on your PC) with minimal effort.

A) Quick test (install as PWA on Android)
-----------------------------------------
1. Copy the whole folder to any static host (Netlify, GitHub Pages) OR open index.html directly in Chrome on your Android phone.
2. From Chrome menu select "Add to Home screen" to install as PWA (quick test, no APK needed).

B) Build a real APK locally using Bubblewrap (Trusted Web Activity) — recommended
---------------------------------------------------------------------------------
Prerequisites (on your PC):
- Node.js (14+), npm
- Java JDK 11+ (for Android builds)
- Android SDK & Android Studio (for signing or running emulator)
- Bubblewrap CLI: `npm install -g @bubblewrap/cli`

Steps:
1. Host this PWA somewhere public (GitHub Pages or Netlify). Suppose the URL is: https://your-username.github.io/gold-trading-live/
2. In terminal, run:
   ```bash
   bubblewrap init --manifest=https://your-username.github.io/gold-trading-live/manifest.json
   bubblewrap build
   ```
3. The `bubblewrap build` command generates an Android project and an unsigned APK in `./android-build/`.
4. To sign the APK and align it, open the generated project in Android Studio and build a signed APK (recommended).

C) Alternative: PWABuilder (no coding)
--------------------------------------
1. Go to https://www.pwabuilder.com/
2. Enter your hosted PWA URL (after hosting on GitHub Pages or Netlify)
3. Select Android and follow the wizard to generate an APK. PWABuilder can generate an APK without installing Android SDK locally.

D) bubblewrap-helper.sh (example commands)
-------------------------------------------
The file `bubblewrap-helper.sh` included in this package contains the exact commands you'll run locally.

If you'd like, I can also:
- Prepare a GitHub repo (push these files) and send you the repo link.
- Guide you step-by-step while you run the build commands on your PC.
- After you generate the unsigned APK, I can tell you exactly how to sign it and integrate AdMob (if you want).

---
If you want me to proceed and **push these files to a GitHub repository** for you (so PWABuilder/Bubblewrap can use the hosted URL), tell me and I will prepare the repo contents here and give you the zip to upload to GitHub — or I can give you a one-click guide to publish to GitHub Pages.
