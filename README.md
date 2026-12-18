# WingRiser
Run Windows PC games on Android, with a Windows-style Desktop Mode.

## Status (v0.1)
- Done: Game library, Windows-style desktop (icons, taskbar, start menu, clock), settings profiles (Box64 preset, Turnip/VirGL, DXVK/WineD3D/VKD3D, resolution, FPS HUD), Box64+Wine launcher, GitHub Actions APK build.
- Not yet: bundled runtime and display. The emulation stack (Box64, Wine, DXVK, Mesa Turnip, X11/Wayland server, input mapping) must be added; see Roadmap.

## Get the APK
1. Push this folder to a new GitHub repo.
2. Actions tab → "Build WingRiser APK" → download artifact `WingRiser-debug-apk`.
3. Install on an arm64 Android 8+ phone (Snapdragon + Adreno recommended).

## Roadmap
1. Runtime pack importer (extract box64 + wine + DXVK into `filesDir/runtime`).
2. Embedded XServer + SurfaceView renderer (take Winlator's open-source code as reference; mind its licence).
3. On-screen gamepad / keyboard / mouse touchpad overlay, controller mapping.
4. Per-game profiles, Windows components installer (vcredist, DirectX, .NET).
5. External display / Samsung DeX style full desktop.

## Notes
- targetSdk is 28 so the app may execute binaries from its private storage (Android 10+ blocks this for higher targets); this prevents Play Store release, so distribute via GitHub Releases.
- Respect game licences; only run games you own.
