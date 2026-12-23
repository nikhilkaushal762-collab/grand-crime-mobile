# Grand Crime Mobile (Android APK)

Direct Android debug APK for **Grand Crime Mobile** (`com.vicefrontiers.game`, minSdk 23, targetSdk 35).

## Direct Download
- **Direct APK:** https://github.com/nikhilkaushal762-collab/grand-crime-mobile/raw/main/app-debug.apk
- **Size:** `73251419` bytes (~70 MB)
- **SHA-256:** `66cc242375e78a19eef1641f423f42857476096c568a0569dbe7149c02ff868f`

## Changelog
- **v1.0.1 (Latest):** Fixed Android black-screen and crash on startup:
  - Sequential PBR/model loading with on-load texture downscaling (cuts runtime GPU VRAM from ~540 MB to ~55–75 MB while keeping all bundled assets).
  - Lazy HDRI loading (only `sunset_1k.hdr` loaded at boot).
  - Default graphics preset set to `medium` on mobile (direct WebGL2 render without HalfFloat Bloom FBOs on boot).
  - Added `android:largeHeap="true"`, SplashScreen theme attributes, hardened `MainActivity.java` cutout/fullscreen setup + `onRenderProcessGone` recovery, and WebGL/boot error overlay.

## Install Instructions
1. If you have an older build installed, uninstall it first.
2. Download `app-debug.apk` and open it on your Android phone.
3. Allow **Install unknown apps** if prompted, then tap **Install**.
