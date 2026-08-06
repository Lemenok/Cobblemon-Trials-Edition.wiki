Overview v2.0
=======
The idea for this structure is to allow modpack makers and players to modify and add any structure they like to the pool with their own custom loot tables. Spawner replacement can essentially be filtered by Structure, Spawner Type, and Entity in the original spawner.

You can download a default datapack to modify from these links:
- Modrinth: https://modrinth.com/datapack/cobblemon-trials-edition-default-datapack
- Curseforge: https://www.curseforge.com/minecraft/data-packs/cobblemon-trials-edition-default-datapack

Im sure there may be better ways to do this structure, but I felt that this allowed the most customization with the least amount of files and classes.

For a Datapack, the folder structure is as follows:

<img width="492" height="477" alt="v1" src="https://github.com/user-attachments/assets/a47f1ccd-1ddd-4627-80c5-b4812448d51a" />

>### defaults
>Contains the default-spawners JSON information for ****Structures****. If you wish to change spawners being swapped for features in your world, you will want to edit the file in >here. **Note: It is not recommended to add any files to this folder at this time. So you don't need to include this folder if you don't want to.**

>### features
>Contains the default-spawners JSON information for ****Features****. If you wish to change spawners being swapped for features in your world, you will want to edit the file in >here. **Note: It is not recommended to add any files to this folder at this time. So you don't need to include this folder if you don't want to.**

>### loot_table
>Contains custom loot table JSON files that will be referenced by the structure file associated with them. These follow the standard format for minecraft >loot tables.

>### structures
>Contains the JSON files for Structures that contains both the Spawner information and Pokemon Information.

***
Files
=======

The Cobblemon Trial Spawners have 2 json files that can be used. One is a Structure file, which includes information about the Structure, the Spawner, and the Pokemon inside of the Spawner. The Second file is a Loot Table file, which is optional if you intended the Cobblemon Trial Spawner to replace a Minecraft Trial Spawner and keep the same loot tables.

File names do not actually matter but naming following the mod and the structure is suggested if only for readability.

For more information on how these files are read and work checkout the Documentation.