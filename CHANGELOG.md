# Changelog

All releases of Forgotten Sands Android Recomp. The newest version is at the top.

## 1.0 (2026-11-25)

First Android release.

- Native Android port (64-bit ARM, Vulkan) of Prince of Persia: The Forgotten Sands (Xbox 360), made by static
  recompilation - not an emulator.
- Runs from your own disc image: pick the `.iso` at the first start and it is unpacked once into the app's folder.
- 60 fps on the AYN Odin 3 and the Samsung Galaxy S26 (the only devices it was tested on).
- On-screen touch controls when no controller is used: floating move stick, face buttons, d-pad, shoulder buttons,
  START / SELECT, and swipe-to-look camera with adjustable speed (slow / normal / fast) and invert (up-down,
  left-right, both).
- Controllers: the Odin's built-in controls and any controller Android recognises; button pictures for Odin, Xbox and
  PlayStation layouts.
- Settings screen on the start screen: resolution, frame rate (30 / 60 / 120 / no limit), smooth edges, button
  pictures, touch controls, touch camera speed and invert, vibration, frame rate counter.
- Wide phone screens: the game's 16:9 picture is kept in shape and centred (no stretching).
- Shaders are built in the background and kept in a cache, so later starts and revisited areas load smoothly.
- Faster on phones: less work per frame on the game's main thread, the screen runs at 60 Hz for even frame pacing.
- Fixes found on the way: sunlight flicker on walls (Adreno GPUs), thin lines at the screen edges, a rare crash in the
  sound engine.
