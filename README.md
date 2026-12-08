<div align="center">
  <h1>Crescent Client</h1>
  <p><strong>Minecraft: Java Edition for Android</strong></p>
  <p>Liquid Glass launcher experience with a companion Fabric client mod.</p>
</div>

Crescent Client is an Android launcher fork based on Zalith Launcher 2 / RayLauncher. It retains the existing Java Edition runtime and launcher systems while adding a Crescent-branded experience.

## Current project components

- **Android launcher** — Existing Zalith/Ray launcher engine, account handling, version management, downloads and game launch flow.
- **Liquid Glass foundation** — Existing PrismalAGSL integration and glass page capture infrastructure.
- **Crescent Fabric mod** — Separate client-side mod in `crescent-mod/` for Minecraft Java 1.20.1.
- **HUD modules** — FPS, CPS, ping and keystrokes modules, with a Right Shift toggle menu.

## Planned launcher/client work

- Crescent glass-styled home and settings experience.
- Persistent custom HUD layout and visibility controls.
- Performance profiles and safe graphics recommendations.
- Mod manager workflows for importing, listing and removing compatible mods.
- Build and publish the Android APK and Crescent Fabric mod JAR as separate artifacts.

## Build

The Android launcher is built from the repository root:

```bash
./gradlew ZalithLauncher:assembleRelease
```

The companion Fabric mod is built separately:

```bash
./gradlew -p crescent-mod build
```

The Fabric mod currently targets Minecraft Java 1.20.1 and requires Fabric Loader, Fabric API and Java 17 or newer. It is not automatically injected into every Minecraft version by the launcher; install it into a compatible Fabric instance.

## Credits and licensing

Crescent is based on Zalith Launcher 2 and contains upstream components and contributions. Preserve all upstream copyright notices and comply with the GPL-3.0 and the individual dependency licenses. See `LICENSE` and the relevant module files.
