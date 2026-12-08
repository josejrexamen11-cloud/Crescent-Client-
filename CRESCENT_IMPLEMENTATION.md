# Crescent Client implementation status

## Available now

- The Android launcher keeps the upstream Zalith/Ray Java Edition launch pipeline.
- The launcher already contains PrismalAGSL-based Liquid Glass components.
- The repository includes a separate Fabric client mod under `crescent-mod/`.
- The Fabric mod currently registers FPS, CPS, ping and keystrokes HUD modules.
- The mod menu opens with Right Shift and allows the available HUD modules to be toggled.
- The Android launcher already contains version management and modpack/file import functionality.

## Build outputs

The Crescent build workflow publishes two independent outputs:
1. Android release APKs for ARM64 and ARMv7.
2. A Fabric mod JAR targeting Minecraft Java 1.20.1.

The Fabric JAR is a separate installable mod artifact; it is not silently bundled into every game version. Use a compatible Fabric profile and install Fabric API as required by the mod metadata.

## Next implementation tasks

- Add a glass-styled Crescent settings destination to the launcher navigation.
- Persist HUD module visibility, position, scale and opacity.
- Add a draggable in-game HUD editor and save layout per Minecraft profile.
- Add selectable performance presets that change supported game JVM/renderer settings without promising universal FPS gains.
- Improve the Fabric module menu with categories, search and accessible touch-friendly controls.
- Connect launcher mod manager screens to the selected game version's mods directory and show compatibility warnings.

## Compatibility note

The current Fabric mod metadata targets Minecraft 1.20.1. Do not install it into other Minecraft versions unless the mod is rebuilt and tested against those mappings and APIs.
