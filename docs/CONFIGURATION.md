# Settings and optional modules

Keep Core enabled. The other seven scripts are independently optional. Uncheck a script in UEVR to disable its Lua code. To disable the whole module, move its file out of `scripts` while the game is closed and relaunch. The native plugin selects its work from the files present at startup. General HUD controls work without AircraftPresets; aircraft camera/size controls work without HUD Layout. HUD-preset controls naturally apply to the HUD feature when both are selected.

| Script | Responsibility |
|---|---|
| `AC8_VR-Core.lua` | Required shared services, pause/retry navigation, native tutorial card/blur policy and removed-feature recovery. |
| `AC8_VR-HUD_Layout.lua` | General HUD layout/group controls, linked ladder/FPM presentation, mission information and wingman status scaling, shared/global HUD defaults and first-launch UI setup. |
| `AC8_VR-AircraftPresets.lua` | Per-aircraft HUD, camera, UI Size and cockpit-size preferences; save/reset and master-enable controls. |
| `AC8_VR-HUD_Glow.lua` | Gameplay admission and widget policy for native per-eye glow. |
| `AC8_VR-Targets.lua` | World-target presentation, labels, material adjustments and indicator layout. |
| `AC8_VR-PlaneCamera.lua` | General camera-animation stabilization, independent of per-plane storage. |
| `AC8_VR-Loading.lua` | Mission-loading cover and transition handling. |
| `AC8_VR-Cinematics_Hangar_Presentation.lua` | Movie/hangar camera and UI ownership, framing and scoped hangar clipping. |

## Aircraft and global defaults

Open **UEVR → Lua → AC8 VR Setup** for HUD layout and aircraft controls. On older UEVR builds without custom panels, these controls remain in **Script UI**.

Save-result messages (success or failure) clear after 15 seconds. A new result restarts the timer. Persistent configuration and recovery warnings remain visible.

`data/AC8_VR-AircraftPresets.json` is the single aircraft data set. Entries can contain camera offsets, HUD layout, flight UI Size and cockpit-size/world-scale preferences. Unset fields use their default/fallback. Only a few aircraft are pre-tuned.

`data/AC8_VR-HUDDefaults.json` stores default/shared HUD layouts separately. **Save current HUD as global default** updates the fallback/shared layouts; **Save current camera as global default** changes the default position. Neither overwrites per-aircraft presets.

**Enable aircraft-specific settings** allows saved HUD layouts, cockpit camera positions, flight UI Size and cockpit size to vary by aircraft. Turning it off ignores those overrides but retains them. **Use one HUD layout for all aircraft** selects the shared HUD layout without overwriting custom aircraft layouts; it is disabled while aircraft-specific settings are off. With aircraft-specific settings off, all aircraft use the shared HUD layout regardless of this option. **Show only relevant settings** filters save actions according to whether aircraft-specific settings are on; turn it off to see all save actions. This display preference lasts for the current script session.

Adjust UI Size in UEVR and save it for the plane in the expandable **Flight UI Canvas Size** section below **Weapon projection calibration** when an aircraft is active. The **Cockpit size (cockpit view only)** controls appear directly below it. Flight UI Size includes pause/retry; other modes use the user's normal size. Cockpit size changes perceived scale, not headset FOV; save it with the cockpit-camera save action.

The FPM follows ladder movement/scale and retains native velocity motion. Separate FPM alignment controls provide an additional trim. Mission information and wingman status each have their own scale controls.

## Scene presentation and hangar camera

Open **UEVR → Lua → AC8 VR Scene Presentation** and check **Toggle Immersive Mode** to use the normal headset view for cinematics, the hangar, mission briefing, and mission review. The option is off by default. It leaves actual loading blackouts, game fades, and other menus unchanged. Keep both the Cinematics/Hangar and Loading scripts enabled for all four scenes.

With the hangar main menu or aircraft tree open, adjust UEVR's forward, right, and up camera offsets. **Save global hangar camera** saves the fallback for that menu. **Save camera for current map** saves a separate position for the current map and menu; **Delete camera for current map** removes it and reapplies the global fallback. Map-specific controls appear when the current world is identified; different streamed scenery in the same world may share a position. If no map-specific position exists, the global position is used; an unsaved global position defaults to `0, 0, 0`. Other hangar menus use `0, 0, 0`; leaving the hangar restores the previous offsets. This does not change any aircraft preset. The toggle and hangar cameras are stored in the profile's `data/AC8_VR-ScenePresentation.json`; existing global saves are retained.

## Cockpit origin after camera takeovers

AircraftPresets remembers the live UEVR offsets separately for cockpit and first-person (no cockpit) views while an owned camera is actually supplying the game camera. Returning to either view after a view switch, cinematic or mission retry restores that view's live offsets, rather than replacing them with saved defaults. Third-person offsets remain zero without discarding the remembered cockpit position. This also covers initial flight when the selected-view bootstrap is unavailable: a later camera-view event must not silently change the seat position.

Actual aircraft changes, configuration edits and master-enable changes clear remembered views and select saved preferences; a first visit to an unremembered view also uses its configured fallback. Menu/hangar entry clears the in-memory return positions. No game camera transform, headset calibration, HUD size or saved aircraft preference is changed by this restoration; it uses the existing transactional UEVR settings owner and works without the Cinematics module.

## First launch and runtime state

With native cropped hangar presentation active, matching flat UI/movie planes
are separated automatically to prevent menu flicker. The UI is presented
20 mm closer, with angular-size compensation. The aircraft/3D background and
border remain present; per-eye scene edges are fitted continuously inside the
corrected UI footprint so the background cannot overhang the menu.
Saved UEVR distance/size settings are not changed.
This hangar correction is limited to validated layouts outside transitions.
Cropped cutscene presentation applies the same separation to its pinned flat
UI, including subtitles and 2D video shown through the UI layer. Curved UI,
hangar full view, loading and expanded views retain their existing behavior.

The editable `HUD_PRESENTATION` block in HUD Layout supplies initial distance 1m, size 1 and curvature 113.625 degrees. The generated `AC8_VR-HUDPresentationSetup.json` marker admits this once; later saved UEVR changes are respected. It must be absent from a fresh-install archive and retained for an existing user's profile.

Other supplied `AC8_VR-*Controls.json` files contain feature settings. Changes made directly on disk generally require a script/game restart; prefer the exposed controls. Recovery journals and baseline/cache files are generated for functional restoration and should not be copied into fresh packages. Back up the profile before changing files.

All scripts/data/plugin names use `AC8_VR-`; `ac8-hud-assets` and every file inside it are intentionally exempt. Standard UEVR config/folder names remain standard. Personal UEVR `cameras.txt` slots are separate and are not supplied.
