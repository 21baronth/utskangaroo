# Kangaroo · v0.5.1

Unofficial community mod by 21baronth for **UNDER the SAND · Update 36 · Steam Windows build 27473603**.

Tow a furnished camper with folding steps, a working bed, Queen of Sand and 39 cargo mounts. Public beta.

[**PAK**](https://github.com/21baronth/utskangaroo/releases/download/v0.5.1/UnderTheSand_CamperMini_v0.5.1_27_P.pak) · [**Windows installer**](https://github.com/21baronth/utskangaroo/releases/download/v0.5.1/utskangaroo_v0.5.1_Installer.zip) · [Mod Hub](https://21baronth.github.io/utsmods/) · [Screenshots and guide](https://21baronth.github.io/utsmods/kangaroo.html) · [Report a bug](https://21baronth.github.io/utsmods/report.html)

Read [IndieMax’s Modding Policy](https://steamcommunity.com/sharedfiles/filedetails/?id=3857664895) and our [policy notice](MODDING_POLICY.md) before using or distributing mods. A purchased copy of the game is required.

## Installation

**In-game mod list and patch warnings** · Installer 1.2.0 includes the shared menu PAK and an offline repair app in `UnderTheSandREDUX/Content`. If a **PATCH WARNING** appears, choose **Exit & Fix Patches**. The app waits for the game to close, backs up conflicting patches and restores the required ones. Reopen the game after confirmation. With just the [menu PAK](https://21baronth.github.io/utsmods/downloads/UnderTheSand_BaronInstalledMods_40_P.pak), the button opens [Hub repair](https://21baronth.github.io/utsmods/?repair=1#web-install). Choose the game folder and review changes in desktop Chrome or Edge. Keep the original PAK names. Remove the menu PAK and BaronPatchRepair EXE with the last mod. The optional [Spawn Shortcuts PAK](https://21baronth.github.io/utsmods/addons/UnderTheSand_BaronSpawnShortcuts_41_P.pak) adds a guide to the pause menu. Place it in `UnderTheSandREDUX/Content/Paks`.

> **Compatibility warning** · With Wagon or Road Rituals, add the matching patch for each. With all five, use Combined in place of both camper patches. Missing or conflicting patches can affect pickups, returning home or cat interactions.

Close the game and back up %LOCALAPPDATA%/UnderTheSandREDUX/Saved/SaveGames. Use one method.

- **Windows installer 1.2.0** · Extract each ZIP to its own folder outside the game and run Install.cmd. Install the mods you want in any order. Each installer adds required patches and backs up obsolete ones offline. Never copy the entire Patches folder.
- **Manual PAK** · Move earlier versions out of UnderTheSandREDUX/Content/Paks. Copy the main PAK and only the matching files below into that folder. Keep their original filenames. [Select your mods to see every required patch](https://21baronth.github.io/utsmods/#patch-finder).
- **Changing mods** · After changing mods by hand, choose Exit & Fix Patches if a warning appears. Repair.cmd is also available in each ZIP. This updates patches without installing the parent mod. Backups go to UnderTheSandREDUX/Content/ModHubBackups. Check the console for warnings before starting the game.

Remove leftover CamperMini collision profiles.

## Manual compatibility PAKs

- [Wagon + Kangaroo PAK](https://github.com/21baronth/utskangaroo/releases/download/v0.5.1/UnderTheSand_Wagon_Kangaroo_v36.1_35_P.pak) · Keeps the correct car and camper together on return. Skip this file if using all five mods.
- [Kangaroo + Road Rituals PAK](https://github.com/21baronth/utskangaroo/releases/download/v0.5.1/UnderTheSand_RoadRituals_Kangaroo_v36.1_36_P.pak) · Preserves cat interactions and preparation buffs. Skip this file if using all five mods.
- [All five · Combined PAK](https://github.com/21baronth/utskangaroo/releases/download/v0.5.1/UnderTheSand_BaronCombined_v36.1_35_P.pak) · Only for all five current mods. Keep Sierra + UTTAF and Wagon return · UTTAF. Remove both separate Kangaroo patches.

## Combining all five mods

Use UTTAF Beta 15.1, Sierra 1.1.1, Wagon 0.3.11, Kangaroo 0.5.1 and Road Rituals 0.9.2. Current installers handle the full set automatically. Manual installs require exactly three extra files alongside the five main PAKs.

[Sierra + UTTAF PAK](https://github.com/21baronth/utssierra/releases/download/v1.1.1/UnderTheSand_Sierra_v1.1.1_UTTAFbeta15_34_P.pak) · [Wagon return · UTTAF PAK](https://github.com/21baronth/utswagon/releases/download/v0.3.11/UnderTheSand_Wagon_Return_UTTAFBeta14or15_27_P.pak) · [All five · Combined PAK](https://github.com/21baronth/utskangaroo/releases/download/v0.5.1/UnderTheSand_BaronCombined_v36.1_35_P.pak)

Remove Stock, Sierra104 and both separate Kangaroo patches when using the full set. Other versions or mods that override these files may conflict.

## Getting started

On foot, stand on open, level ground with at least 10 metres clear in front. Press Ctrl+Y once. If nothing appears, move away from vehicles, walls and steep ground and try again. The hitch appears about 7 metres ahead. Your Workshop vehicle keeps its own shortcut.

Use the normal interact action for the door, blinds, curtains and microwave. Rest while parked. Hold a compatible item to see its green mounting preview. Assemble each tire on its rim before hanging the spare. The microwave holds one food item. It does not cook.

Return home with the camper hitched. It parks behind the garage. Loose cabin and rear-platform items go to the blue container. Mounted items stay attached. Avoid parking multiple campers close together when saving as the loader matches nearby sockets.

## Cozy Retreat interior
Actual native models, resized to fit: metal-finished shelves, radio, plant pot, framed art, flush rug, bedside cabinet and assembled microwave. The microwave has its own front-wall shelf, leaving the kitchen water mounts available. Radio and bedside lamp are decorative. Microwave door and food mount are interactive; no cooking or new radio audio. Standing aisle and Queen of Sand feeding checked in the isolated game. No added simulated weight.

## Roof and ornament adjustments
- Three grille-decoration mounts raised, spaced 51 cm apart and moved 12 cm toward the door to clear the chair. The wide cow skull uses the upper two mounts; smaller ornaments can use all three.
- Ceiling lamp moved rearward to clear the existing roof hatch.
- Interior ceiling cut beneath the exterior hatch, with reveal walls, vehicle glass and matching surrounding collision.

## Interior and storage expansion
- Rear floor lowered 41.2 cm to the main floor. Bed, pillow, table, chairs, food slots, rest interaction, Queen of Sand and her bowl lowered together. Bed narrowed along its inner edge to leave a standing-player aisle over 70 cm wide.
- Rear rack for three upright barrels side by side: water, petrol and oil barrels supported, each with an independent green preview/socket.
- Two front-wall spare-wheel mounts accept rims with their tires attached. Previews include the actual attached tire mesh as well as the held rim.
- Five figurine mounts on a shelf above the kitchen window, supporting all five dashboard figures.
- Three wall mounts beside the door for grille decorations, including the cow skull.
- Green previews disappear when placed or put away; empty slots reappear when holding a compatible item. Attached items use the camper's existing query-only treatment to avoid pushing the vehicle.

Hold a compatible item and use the normal attachment interaction on its green preview. For a complete spare wheel, assemble the tire onto its rim first, then attach the rim assembly to the camper.

Prior features retained: Queen of Sand, feeding, ceiling light, rest, food/water slots, glass, folding stairs, door motion/sounds, collision and towing/suspension refinements.

## Testing and rollback

Installer 1.2.0 handles patch selection in all 120 installation orders. Repair was checked with all 32 selections. The five main mods are unchanged. The compiled warnings passed all 4,096 combinations of the five mods and seven patches. In-game checks covered missing, conflicting, duplicate and correctly installed patches. Before this menu update, the five mods and three compatibility patches completed an 18.06 km automated drive with a loaded camper, a tunnel crossing, return home and two reloads. Individual combinations have less gameplay coverage.

To roll back, close the game, move the new files out of Paks and restore the previous mods and matching save together. Avoid loading your only save without its required mods.

## SHA-256 checksums

- `UnderTheSand_CamperMini_v0.5.1_27_P.pak` · `8bcce79902f327fd2945bcd5a7bb4ae9baef7df1afa9c58e28d13a7460dfba6f`
- `utskangaroo_v0.5.1_Installer.zip` · `9cec9e510ff525e7262f74c1c2da5525afae28373e992cf1121e5cfefe6c38d7`
- `UnderTheSand_Wagon_Kangaroo_v36.1_35_P.pak` · `cc54447454e75e51eab2968df8d48ad60d00939270be4993981112ee70d3b726`
- `UnderTheSand_RoadRituals_Kangaroo_v36.1_36_P.pak` · `65152b63389375fc24ca40dab5b434000a8f55279bb80e3acd0884e5688d9f1c`
- `UnderTheSand_BaronCombined_v36.1_35_P.pak` · `54f835fab410074c3ef94a1732c20602977e775be56d788b42dd425c7da35ee8`

## Credits

Original 3D model · [Stylized Small Camper Trailer Classic](https://www.cgtrader.com/3d-models/vehicle/other/stylized-small-camper-trailer-classic) by [slvpnk](https://www.cgtrader.com/designers/slvpnk) on CGTrader. Adapted for Kangaroo by Baron.

UNDER the SAND belongs to IndieMax. Mod design by Baron, with implementation and testing assistance from OpenAI Codex (GPT-6). Third-party model and texture rights remain with their owners.
