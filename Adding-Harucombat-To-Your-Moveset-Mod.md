WIP

## Step 1) Add it as Dependency
* Open your mod-meta.yaml
* Add or change Dependencies like so: `Dependencies: c5144d04-1664-438e-bfd6-f1aaa8372e35`

This is important to make it clear to the Mod Manager that you depend on Harucombat's files for your mod to work, It will always try to install the library automatically for you.

## Important Files
From the essential files of [Haruka Combat Restoration](https://www.nexusmods.com/yakuza5remastered/mods/281) mod. These files are important to have an ideal realtime combat Haruka.
### bootpar
* Includes BGM definitions for Haruka's encounter music.
### chara
* Includes Haruka's coliseum outfit
### chara_common
* Includes definition for Haruka's coliseum outfit
### soundpar
* Includes Haruka's updated combat voice (26ec.acb), sound effects for her moveset's heat actions (rest of acbs) and sound_def.bin
### soundpar/sound_def.bin
* Includes BGM definitions for Haruka's encounter music and updated voice table.
### staypar
* Includes encounter tables for Haruka.
### pausepar
* Includes coliseum modifications for Haruka.
### wdr_par_en
* Enables Haruka to enter the gun shop in Sotenbori and coliseum on Kamurocho.
### motion
* Includes Haruka moveset

## Add These Files To Your Mod
* All movesets in fighter_command starting with "haruka_"
* BTL/P_HAL from ActionSet
* All HActs starting with y5c on hact chp
* Everything in property.bin starting with P_HAL_ENC and P_HAL_guard
