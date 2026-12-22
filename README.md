# Baron's UNDER the SAND — Kangaroo v0.6.0 Public Beta — Living on the Road

> Unofficial community project by 21baronth. Read [IndieMax’s Modding Policy](https://steamcommunity.com/sharedfiles/filedetails/?id=3857664895) and the [project guidelines](MODDING_POLICY.md) before use or distribution.

[**Baron's Mod Hub**](https://21baronth.github.io/utsmods/) · Browse all UNDER the SAND mods and tools

A towable camper with folding stairs, a working bed, Queen of Sand and 39 cargo mounts.

[**Standalone PAK**](https://github.com/21baronth/utskangaroo/releases/download/v0.6.0/UnderTheSand_CamperMini_v0.6.0_27_P.pak) · [**ZIP with player guide**](https://github.com/21baronth/utskangaroo/releases/download/v0.6.0/UnderTheSand_Kangaroo_v0.6.0_Beta.zip) · [Release notes](https://github.com/21baronth/utskangaroo/releases/tag/v0.6.0)

**Standalone beta.** The v0.5.1 installer and compatibility patches target the older version. Back up your saves and move old Kangaroo patches outside the Paks folder before testing v0.6.0. If you depend on those patches, stay on [v0.5.1](https://github.com/21baronth/utskangaroo/releases/tag/v0.5.1) until your combination is verified.

## Update 36 · Windows build 27473603


Original 3D model · [Stylized Small Camper Trailer Classic](https://www.cgtrader.com/3d-models/vehicle/other/stylized-small-camper-trailer-classic) by [slvpnk](https://www.cgtrader.com/designers/slvpnk) on CGTrader. Adapted for Kangaroo by Baron.

## Living on the Road in v0.6.0

### Cassette radio

Put collected tapes in the wall rack. Use the green button on the radio above the curtains to play a mounted cassette. Press it again to advance through the mounted tapes in attachment order. After the last one the radio starts over on the next press. Red stops playback. Removing the playing cassette stops it too. The radio starts the first track of each tape’s original playlist. Playback is local to the player.

### Setting up camp

Park on firm, gently sloping or flat ground, unhitch and let the camper settle. Leave about 2.3 metres of clear space on the door side. Use the green exterior switch just behind the door to extend the canopy, two folding chairs and four stabilizers. Use it again to pack up. Deployment takes about 2.2 seconds. Hitching automatically packs up and releases the parking hold. The switch stays disabled while hitched or travelling.

The camper levels itself and holds still while deployed. The four feet and both awning poles extend to the sampled ground. Each folding chair follows the slope beneath it. Avoid ledges and rough ground where individual chair legs may lose contact. Once the chairs unfold completely, stand near either one, aim at the seat and left-click to sit. Press Jump (Space by default) to stand where you started. Packing up automatically gets you out of the chair. Only one campsite can be deployed per player at a time. The campsite starts packed and audio starts stopped when the level loads.

## Towing and save changes since v0.5.1

- Four blinds, both curtain panels and the microwave door remember their open or closed position separately for each Kangaroo. Saving during animation selects the nearer endpoint.
- Cargo now records its owning trailer as well as its mount. When loading an older save for the first time, park campers apart before upgrading if possible. Check the cargo, then save once to record ownership.
- Suspension travel increases from 19 to 20 cm and shock absorption from 4.75 to 5.0. Hitch damping begins at 22 degrees of swing and 3 m/s. It ramps up to 9500 at 58 degrees and 10.5 m/s. Mass remains 650 kg.
- The warmer ceiling lamp casts shadows and uses a slightly shorter range to limit spill outside.
- The save definition retains all 53 Road Rituals 1.0.1 fields. Other mods replacing SG_GameSave or BP_SaveController need compatibility review.

## Install on Windows

1. Close the game. Back up the SaveGames folder under %LOCALAPPDATA%/UnderTheSandREDUX/Saved.
2. In Steam, browse the local files for UNDER the SAND. Open UnderTheSandREDUX/Content/Paks.
3. Move earlier UnderTheSand_CamperMini and CamperMini_CollisionProfile PAKs outside Paks. Keep them with your backup.
4. Copy only UnderTheSand_CamperMini_v0.6.0_27_P.pak into Paks. Keep its filename. Start the game.

This compiled PAK runs with the base game. No Python, UE4SS, earlier camper PAK or separate UTTAF installation is required.

## Getting started

On foot, stand on open, level ground with at least 10 metres clear in front. Press Ctrl+Y once. If nothing appears, move away from vehicles, walls and steep ground and try again. The hitch appears about 7 metres ahead. Kangaroo checks for other campers across the intended parking space, even after reloading. To spawn another camper, move to a separate clear area. This update leaves existing vehicles in your save intact. If an earlier build already stacked two campers, restore a backup from before the duplicate appeared.

Use the normal interact action for the door, blinds, curtains and microwave. Rest while parked. Hold a compatible item to see its green mounting preview. Assemble each tire on its rim before hanging the spare. The microwave holds one food item. It does not cook.

Return home with the camper hitched. It parks behind the garage. Loose cabin and rear-platform items go to the blue container. Mounted items stay attached. The ownership link is specific to each save. A camper left behind during a trip is outside this return feature.

## Compatibility and rollback

This build leaves BP_Hero to Workshop vehicles. It includes shared UTTAF beta15 logic for the controller, hitch, items, level and saves. Mods that also replace these files, wheel or paint logic can conflict. The clean-install test covers standalone use. Check compatibility before combining this beta with other vehicle or save mods.

To roll back, close the game, move this PAK outside Paks and restore the matching previous mods and save backup. Do not load your only copy of a modded save without its mods. Report problems with your mod list, tow vehicle, cargo and steps to reproduce.

Camper model, collision and framed picture supplied by the project owner. Integration and testing assisted by OpenAI Codex (GPT-6). Built for UNDER the SAND using its native game systems.


UNDER the SAND belongs to IndieMax. Third-party model and texture rights remain with their owners.

[Previous version guide](https://github.com/21baronth/utskangaroo/blob/v0.5.1/README.md) · [Report a bug](https://21baronth.github.io/utsmods/report.html)
