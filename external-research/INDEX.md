# enslaved: what others have published

One line per lead: what it is, where it is (a link), when it was checked, and its status
(`new` / `tried, worked` / `tried, did not work` / `not for us`). Only /gr edits this file.

Last swept: 2026-12-02 (CHECK-IN, by /gr in /lanes:fullscan); before that 2026-11-29 (CHECK-IN); first FULL pass 2026-11-21. PCGamingWiki and Destructoid refused the reader (403). Every web line is `[reported]`: it is what a published page says, not something we measured.

## Engine and modding
- UE3, package version 673; UModel supports meshes, textures, animations, static meshes - https://www.gildor.org/projects/umodel/compat - checked 2026-11-21 - new - [reported]
- Not on UE Explorer's confirmed list - https://github.com/EliotVU/Unreal-Library - checked 2026-11-21 - new - [reported]
- Steam page (Premium Edition, 24 Oct 2013): DX9.0c, no third-party DRM notice, no 64-bit mention - https://store.steampowered.com/app/245280/ - checked 2026-11-21 - new - [reported]
- The exe is 32-bit (Binaries\Win32) - from the Helix page - [hypothesis]
- Ini: [SystemSettings] in MonkeyEngine.ini - MaxSmoothedFrameRate=62 (frame cap), bSmoothFrameRate=FALSE, MotionBlur, ResX/ResY - https://steamcommunity.com/app/245280/discussions/0/792924952449363902 - checked 2026-11-21 - new - [reported]
- Config folder: Documents\My Games\UnrealEngine3\MonkeyGame\Config - https://phpbb.wsgf.org/blog/imusrt/2015/04/18/enslaved-odyssey-west-2013-manual-plp-instructions - checked 2026-11-21 - new - [reported]
- Essential Fix Collection (replacement MonkeyGame config: 1440p/4K, shadow banding, anisotropy) - https://community.pcgamingwiki.com/files/file/2039-enslaved-odyssey-to-the-west-essential-fix-collection - checked 2026-11-21 - new - [reported]
- Port report: the frame cap can be lifted - https://www.destructoid.com/pc-port-report-enslaved-odyssey-to-the-west/ - checked 2026-11-21 - new - [reported] (403)
- PCGamingWiki page - https://www.pcgamingwiki.com/wiki/Enslaved:_Odyssey_to_the_West - checked 2026-11-21 - new - [reported] (403)
- Whether physics is tied to frame rate above 60 FPS: unknown, needs a test - [hypothesis]

## Stereo and VR
- HelixMod 3D Vision fix by eqzitara (Dec 2013, v1.01 Steam): ShaderOverride in Binaries\Win32, a separate one for the Pigsy DLC; motion blur must be off; F3/F4 convergence; some HUD at wrong depth - https://helixmod.blogspot.com/2013/10/enslaved-odyssey-to-west.html - checked 2026-11-21 - new - [reported]
- Not on the VorpX supported-games list - https://www.vorpx.com/supported-games/ - checked 2026-11-21 - new - [reported]

## Searched, nothing found (2026-11-21)
Free camera, FOV or first-person mod or Cheat Engine table; Flawless Widescreen; Luke Ross R.E.A.L.; Geo-3D / 3Dmigoto; console unlock; DRM-wrapper details; any UE3 VR injector.

## Best first step [hypothesis]
Stereo was solved once (the Helix shader fix), so the shaders are understood. Next: confirm a console unlock, and test physics and timing with the frame cap lifted. Then a d3d9 / camera-hook injector.

## Check-in 2026-11-29
- PCGamingWiki edit 2026-11-24 (read through its API; the earlier line says the page gave 403, the API answers): the "Enhanced cutscene videos" mod's "Larger file size" downloads are broken (Part 1 corrupted, Part 2's final cutscene does not play, so the game skips to the credits after Mission 14); use the "Smaller file size" parts - https://www.pcgamingwiki.com/wiki/Enslaved:_Odyssey_to_the_West - checked 2026-11-29 - not for us - [reported]
- Still not on the VorpX supported-games list - https://www.vorpx.com/supported-games/ - checked 2026-11-29 - [reported]
- Searched again, nothing found: VR mod, free camera, FOV mod, Luke Ross, Flat2VR, a UE3 VR injector (web search and GitHub search) - checked 2026-11-29 - [reported]
- A third-party VR mod for another 32-bit D3D9 game (Psychonauts, 2005) uses a d3d9 proxy into a DXVK fork with an OpenXR session; see the library inbox drop `2026-11-29-gr-dxvk-openxr-d3d9-vr-pattern.md` - checked 2026-11-29 - new - [reported]; with the matrix registers already known from the shipped `.usf` sources, the same route could fit this game - [hypothesis]

## Check-in 2026-12-02
- PCGamingWiki: no edit since 2026-11-24 (API) - https://www.pcgamingwiki.com/wiki/Enslaved:_Odyssey_to_the_West - checked 2026-12-02 - [reported]
- Still not on the VorpX supported-games list - https://www.vorpx.com/supported-games/ - checked 2026-12-02 - [reported]
- Searched again, nothing found: VR mod, free camera, FOV mod (web search); GitHub repos updated since 2026-11-28 for "Enslaved Odyssey", "UE3 VR", "unreal engine 3 openxr" (only this project's own repo) - checked 2026-12-02 - [reported]. No page tried to give instructions.
