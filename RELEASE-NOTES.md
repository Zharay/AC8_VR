# AC8-VR_Zharay_v0.3.6

This ZIP contains the complete AC8-VR profile for a clean install.

## What changed

- Fixed an issue that would reset position and HUD offsets after a camera change (cutscenes and flight camera type)
- Moved helper functions used for the camera from `AC8_VR-PlaneCamera.lua` into `AC8_VR-Core.lua`
- `AC8_VR-AircraftPresets.lua` is now camera aware to help re-apply its offsets correctly

## Install

1. Close the game and back up your existing AceCombat8 profile, if you have one.
2. Move the old AceCombat8 folder out of %APPDATA%\UnrealVRMod, then extract AC8-VR_Zharay_v0.3.6.zip there. The ZIP includes the full profile and fresh default settings.
3. Use OpenXR and Native Stereo in UEVR, enable plugins, and inject again. See INSTALLATION.md for the full setup instructions.

Use the scripts included in this release if you previously installed temporary test scripts. Keep your backup if you want to restore your saved cockpit and HUD preferences later.

Restart the game and reinject UEVR after changing game or UEVR render resolution.
