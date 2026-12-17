# Kangaroo · v0.5.1

Unofficial community mod by 21baronth for **UNDER the SAND · Update 36 · Steam Windows build 27473603**.

Tow a furnished camper with folding steps, a working bed, Queen of Sand and 39 cargo mounts. Public beta.

[**PAK**](https://github.com/21baronth/utskangaroo/releases/download/v0.5.1/UnderTheSand_CamperMini_v0.5.1_27_P.pak) · [**Windows installer**](https://github.com/21baronth/utskangaroo/releases/download/v0.5.1/utskangaroo_v0.5.1_Installer.zip) · [Mod Hub](https://21baronth.github.io/utsmods/) · [Screenshots and guide](https://21baronth.github.io/utsmods/kangaroo.html) · [Report a bug](https://21baronth.github.io/utsmods/report.html)

Read [IndieMax’s Modding Policy](https://steamcommunity.com/sharedfiles/filedetails/?id=3857664895) and our [policy notice](MODDING_POLICY.md) before using or distributing mods. A purchased copy of the game is required.

## Installation

1. Close the game and back up %LOCALAPPDATA%/UnderTheSandREDUX/Saved/SaveGames. Choose one download.
2. **Installer** · Extract the whole ZIP, run Install.cmd and confirm the game folder. The installer backs up recognized older versions.
3. **Manual** · Move earlier versions of this mod outside UnderTheSandREDUX/Content/Paks. Copy UnderTheSand_CamperMini_v0.5.1_27_P.pak there without renaming it.

Remove leftover CamperMini_CollisionProfile PAKs.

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

## Combining all five mods

Only for UTTAF Beta 15.1, SIERRA 1.1.1 with its UTTAF compatibility file, Road Rituals 0.9.2, Wagon 0.3.11 with the UTTAFBeta14or15 return file, and Kangaroo 0.5.1 together. After installing those five, place the [combined compatibility PAK](https://github.com/21baronth/uttaf/releases/download/v2.0.0-beta15.1/UnderTheSand_BaronCombined_v36.1_35_P.pak) in Paks. It combines changes to the cat interactions and vehicle return logic. Remove the combined PAK before changing this set. Other combinations can conflict.

## Testing and rollback

An isolated game session loaded and wrote a test save with this mod. The complete five-mod setup loaded and saved three test profiles across restarts. These checks do not cover every interaction, full road trips or all combinations.

To roll back, close the game, move the new files out of Paks and restore the previous mods and matching save together. Avoid loading your only save without its required mods.

## SHA-256 checksums

- UnderTheSand_CamperMini_v0.5.1_27_P.pak  
  8bcce79902f327fd2945bcd5a7bb4ae9baef7df1afa9c58e28d13a7460dfba6f
- utskangaroo_v0.5.1_Installer.zip  
  ce8538ba16592c4dfaf6a15f1b5ba39fcbb673ef2e80faa9d9c6e5e1e22ea323

## Credits

Original 3D model · [Stylized Small Camper Trailer Classic](https://www.cgtrader.com/3d-models/vehicle/other/stylized-small-camper-trailer-classic) by [slvpnk](https://www.cgtrader.com/designers/slvpnk) on CGTrader. Adapted for Kangaroo by Baron.

UNDER the SAND belongs to IndieMax. Mod design by Baron, with implementation and testing assistance from OpenAI Codex. Third-party model and texture rights remain with their owners.
