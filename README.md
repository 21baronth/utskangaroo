# Baron's UNDER the SAND | Kangaroo v0.8.0 Public Beta | Make It Yours

> Unofficial community project by 21baronth. Read [IndieMax’s Modding Policy](https://steamcommunity.com/sharedfiles/filedetails/?id=3857664895) and the [project guidelines](MODDING_POLICY.md) before use or distribution.

[**Baron's Mod Hub**](https://21baronth.github.io/utsmods/) · Browse all UNDER the SAND mods and tools

A towable camper with folding stairs, a working bed, Queen of Sand and 39 cargo mounts.

[**Standalone PAK**](https://github.com/21baronth/utskangaroo/releases/download/v0.8.0/UnderTheSand_CamperMini_v0.8.0_27_P.pak) · [**ZIP with player guide**](https://github.com/21baronth/utskangaroo/releases/download/v0.8.0/Kangaroo_v0.8.0_Public_Beta.zip) · [**Optional compatibility patches**](https://github.com/21baronth/utskangaroo/releases/download/v0.8.0/Kangaroo_v0.8.0_Optional_Compatibility.zip) · [Release notes](https://github.com/21baronth/utskangaroo/releases/tag/v0.8.0)

For Windows Update 36, build 27473603. Requires a purchased copy of UNDER the SAND. Extract the main ZIP or use the identical standalone PAK.

## Install on Windows

1. Close the game. Back up the SaveGames folder under %LOCALAPPDATA%/UnderTheSandREDUX/Saved.
2. In Steam, browse the local files for UNDER the SAND. Open UnderTheSandREDUX/Content/Paks.
3. Move older UnderTheSand_CamperMini, CamperMini_CollisionProfile and Kangaroo070 compatibility PAKs outside Paks. Keep them with your backup.
4. Copy only UnderTheSand_CamperMini_v0.8.0_27_P.pak into Paks. Keep its filename. If you use Wagon or Road Rituals, follow the compatibility section before starting the game.

This compiled PAK runs with the base game. No Python, UE4SS, earlier camper PAK or separate UTTAF installation is required.

## Getting started

On foot, stand on open, level ground with at least 10 metres clear in front. Press Ctrl+Y once. If nothing appears, move away from vehicles, walls and steep ground and try again. The hitch appears about 7 metres ahead. Kangaroo checks for other campers across the intended parking space, even after reloading. To spawn another camper, move to a separate clear area. This update leaves existing vehicles in your save intact. If an earlier build already stacked two campers, restore a backup from before the duplicate appeared.

Use the normal interact action for the door, blinds, curtains and microwave. Rest while parked. Hold a compatible item to see its green mounting preview. Assemble each tire on its rim before hanging the spare. The microwave holds one food item. It does not cook.

Return home with the camper hitched. It parks behind the garage. Loose cabin and rear-platform items go to the blue container. Mounted items stay attached. The ownership link is specific to each save. A camper left behind during a trip is outside this return feature.

## Compatibility and rollback

The standalone PAK needs no adapters. If you use the mods below, extract only the matching files from the optional compatibility ZIP into the same Paks folder. Keep the original filenames.

| Installed mod | Optional patch |
| --- | --- |
| Wagon 1.0.0 | UnderTheSand_Kangaroo080_Wagon_43_P.pak |
| Road Rituals 1.0.1 | UnderTheSand_Kangaroo080_RoadRituals_43_P.pak |

Use both files if you have both mods. Move the older Wagon Return beta14/15 patch outside Paks when using the Wagon adapter. The adapter includes the return changes. Other versions may conflict.

The mixed test setup also included UTTAF 2.17.1 with its separate Kangaroo spare-wheel patch, Sierra 1.1.1 and its compatibility patch, BaronCombined v36.1, BaronInstalledMods and BaronSpawnShortcuts. Those mods are separate downloads. Keep the spare-wheel patch if you already use that UTTAF setup. Avoid stacking replacements for player controls, level logic, saves, paint or wheels unless they have been checked together.

To roll back, close the game, move the Kangaroo PAK and its optional adapters outside Paks and restore the matching previous mods and save backup. Do not load your only copy of a modded save without its mods. Report problems with your mod list, tow vehicle, cargo and steps to reproduce.

Camper model, collision and framed picture supplied by the project owner. Integration and testing assisted by OpenAI Codex. Built for UNDER the SAND using its native game systems.

## Make It Yours in v0.8.0

Find the three switches beside the framed pickup picture on the back wall. Aim at a switch to see the current selection. Left-click to cycle.

| Control | Choices |
| --- | --- |
| Green | Sand and sage, terracotta and cream, charcoal and tan |
| Blue | Sand and sage, blue and gold, red and charcoal for the awning and chairs |
| Framed picture | Road trip, Mesa sunset, Moonlit dunes |
| Red | Restore the original cabin, fabric and artwork on this camper |

The cabin palette coordinates the walls, ceiling, wood floor, mattress, pillow, dinette seats and backrests. The two new prints are original desert scenes. Use a vehicle spray can for exterior paint. The body and door share one color. The red switch resets the interior, fabric and picture while keeping the paint.

Save normally to keep your choices. Campers in older saves start with the original finishes when no customization data exists. Paint missing from an old save cannot be recovered.

## Better Campsites in v0.7.0

### Cassette radio

Put collected tapes in the wall rack. Left-click the small green button beside any of the 14 cells to play that tape. The radio above the curtains has a green button to advance to the next mounted tape and a red button to stop. An empty cell leaves the current tape playing. Tracks advance within the selected playlist. Removing the playing tape stops playback.

### Setting up camp

Park on firm, gently sloping or flat ground, unhitch and let the camper settle. Leave about 2.3 metres of clear space on the door side. Use the green exterior switch just behind the door to extend the canopy, two folding chairs and four stabilizers. Use it again to pack up. Deployment takes about 2.2 seconds. Hitching automatically packs up and releases the parking hold. The switch stays disabled while hitched or travelling.

The camper levels itself and holds still while deployed. The four feet and both awning poles extend to the sampled ground. Each folding chair follows the slope beneath it. If the switch reports an obstruction or uneven ground, clear the area or reposition the camper. The checks cover the canopy, poles, doorway, seats, exits and both ends of the chair foot bars. Wait for the animation to finish before pressing the switch again. Clear any objects added around the chairs after deployment. The exit warning can miss them. Once the chairs unfold completely, stand near either one, aim at the seat and left-click to sit. Press Jump (Space by default) to stand where you started. Packing up automatically gets you out of the chair. Only one campsite can be deployed per player at a time. The campsite starts packed and audio starts stopped when the level loads.

## Model credit

Original 3D model · [Stylized Small Camper Trailer Classic](https://www.cgtrader.com/3d-models/vehicle/other/stylized-small-camper-trailer-classic) by [slvpnk](https://www.cgtrader.com/designers/slvpnk) on CGTrader. Adapted for Kangaroo by Baron.
