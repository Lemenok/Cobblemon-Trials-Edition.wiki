This Page will walk you through the step by step process of how to create a new Structure file for this Mod. Having a basic understanding of how datapacks work will help but I will do my best to break this down in a way someone who has never worked on a Datapack before can understand.

## Step 1: Find a Structure Mod
In order to walk you through how to setup a Structure File, were of course going to need a structure to replace. For this example, we will be using [Dungeons and Taverns Ocean Monument Overhaul](https://modrinth.com/datapack/dungeons-and-taverns-ocean-monument-overhaul). I like this structure because it really shows off how this mod can be great for structures using already existing Trial Spawners.

Install the mod and load up Minecraft. In order to continue, we are going to need to find the structure Id and what mobs need to be replaced. You'll want to create a new creative world with cheats enabled.

>_Note: I highly suggest doing this without having Cobblemon Trials Edition installed, that way the spawners are left alone without being replaced by defaults._

## Step 2: Locate the Structure
Once the world is loaded you'll want to run the following command:
```
/locate structure nova_structures:trident_trial_monument
```
The "nova_structures:trident_trial_monument" is the Structure Id we need for our Structure File. So it would be best to write/copy this down somewhere. Obviously not all mods have this Id and if you are using another mod for this tutorial it will be up to you to find that structure Id.

>_Note: If your structure does not appear in this list it may be a feature, if that is the case this mod does not work well with feature spawner replacements, as they will be shifted to defaults. This is currently on the roadmap to be addressed in the future._

<img width="631" height="69" alt="tutorial1" src="https://github.com/user-attachments/assets/5564a25b-5a63-4279-aa8a-53bbe0fcd8b6" />

## Step 3: Get the list of Entities in Spawners
Once you have the location of your structure you'll want to teleport to it. Once teleported I suggest switching to spectator mode and navigating around the structure to make it easier. Once youve found a Spawner you'll want to look at it and run the following command:
```
/data get block
```
Do not forget to hit space after copying to get the x, y, and z coordinates of the block. From there you should have gotten an output of the blocks entity data. Look for a minecraft mob in the data. You'll want to take note of which mob and what Id it is. 

<img width="610" height="380" alt="tutorial3" src="https://github.com/user-attachments/assets/d863fc7d-a0f6-40c7-b1cd-cb4ad44bd5b2" />

For example this one here is the "minecraft:drowned"

<img width="692" height="445" alt="tutorial4" src="https://github.com/user-attachments/assets/809b1287-f726-4dc6-a1bf-65944af88ef1" />

For our Trident Monument Structure we have a list of 3 mobs. Drowned, Guardians, and Elder Guardians.

## Step 4: Creating the file
Now that we have the necessary information. We can start to create the Structure.json file.

First we are going to need to start creating a basic datapack. If you have never created a datapack before I suggest following along [here](https://minecraft.wiki/w/Tutorial:Creating_a_data_pack) or, you can download my [default datapack](https://modrinth.com/datapack/cobblemon-trials-edition-default-datapack). My datapack comes pre-loaded with all of the default structure files included in the mod, so you can simply edit one of those files or add a new file to it. If you want to know more about the file structure for this mod, you can read the [Overview Section](https://github.com/Lemenok/Cobblemon-Trials-Edition/wiki/Overview) on the right side of the screen.

For this example though we are going to create a new file. This file is going to be located under the structures folder:
```
data/cobblemontrialsedition/cobblemontrialsedition/structures
```
I have named this file "nova-structures-trident-trial-monument.json" and placed it in the structures folder. So your file should be located here in your data pack:
```
data/cobblemontrialsedition/cobblemontrialsedition/structures/nova-structures-trident-trial-monument.json
```


Now that the file is created, we can start to fill it out. We will go simple with this file and only include the required fields to keep things from being overwhelming. So to get started, I'm going to copy the default structure json from the [Structures page](https://github.com/Lemenok/Cobblemon-Trials-Edition/wiki/Structures)


>Here is our file so far:
<details>
  <summary> Click To Expand: </summary>

```
  "structureId": "minecraft:fortress",
  "spawnerProperties": [
    {
      "blockTypesToReplace": ["minecraft:spawner"],
      "mobEntitiesInSpawnerToReplace": ["minecraft:blaze"],
      "lootTables": ["cobblemontrialsedition:fortress"],
      "ominousLootTables": ["cobblemontrialsedition:ominous-fortress"],
      "spawns": {
        "listOfPokemonToSpawn": [{
          "species": "charcadet"
        }],
        "listOfOminousPokemonToSpawn": [
        {
          "species": "armarouge"
        }]
      }
    }
  ]
}
```
</details>

## Step 5: Modifying the Spawner Data
So lets update the file with the appropriate information. First lets update our "StructureId" to be the "nova_structures:trident_trial_monument", then update "blockEntityTypesToReplace" with "minecraft:trial_spawners" since we are replacing trial spawners. Finally lets start work on our first mob to replace, the Drowned. lets replace the "mobEntitiesInSpawnerToReplace" with "minecraft:drowned".

For a quick explanation: 
* "StructureId" refers to the StructureId of the structure in minecraft that the mod will look for to start replacing specific spawners. 
* "blockTypesToReplace" refers to the type of block entity within the chunk that is being replaced by the spawner, in this case we are looking for trial spawners to replace with the Cobblemon Trial Spawners.
* "mobEntitiesInSpawnerToReplace" is what mobs inside the existing Trial Spawner we want to be replaced with this type of Cobblemon Trial Spawner.

>Here is our updated file:
<details>
  <summary> Click To Expand: </summary>

```
  "structureId": "nova_structures:trident_trial_monument",
  "spawnerProperties": [
    {
      "blockTypesToReplace": ["minecraft:trial_spawner"],
      "mobEntitiesInSpawnerToReplace": ["minecraft:drowned"],
      "lootTables": ["cobblemontrialsedition:fortress"],
      "ominousLootTables": ["cobblemontrialsedition:ominous-fortress"],
      "spawns": {
         "listOfPokemonToSpawn": [{
             "species": "charcadet"
         }],
         "listOfOminousPokemonToSpawn": [{
             "species": "armarouge"
         }]
      }
    }
  ]
}
```
</details>

Next lets remove the entries in the loot tables. This mod, when replacing Trial Spawners, will pass the existing trial spawner's loot tables into the new Cobblemon Trials Spawner. Since we are replacing Trial Spawners, we should keep the existing loot tables from the trial spawner to ensure the experience the original structure had is kept somewhat intact. 

If you want to or are working with regular mob spawners. It is a good idea to either create a loot table file in the "loottables" folder or use an existing loot table. This mod uses the standard structure for loot tables.

>Here is our updated file:
<details>
  <summary> Click To Expand: </summary>

```
  "structureId": "nova_structures:trident_trial_monument",
  "spawnerProperties": [
    {
      "blockTypesToReplace": ["minecraft:trial_spawner"],
      "mobEntitiesInSpawnerToReplace": ["minecraft:drowned"],
      "lootTables": [],
      "ominousLootTables": [],
      "spawns": {
         "listOfPokemonToSpawn": [{
             "species": "charcadet"
         }],
         "listOfOminousPokemonToSpawn": [{
             "species": "armarouge"
         }]
      }
    }
  ]
}
```
</details>

## Step 6: Modifying the Pokemon Data
Lets get into setting up our Pokemon. A Cobblemon Trial Spawner has two sections for pokemon. "listOfPokemonToSpawn" and "listOfOminousPokemonToSpawn". The first is what will spawn from the Cobblemon Trial Spawner by default while the Ominous list is what Pokemon will spawn when the spawner is in Ominous mode. I typically suggest making the Ominous Pokemon higher level and a further evolution of the Pokemon listed in the default spawn list, but feel free to do as you like!

Currently our data lists "charcadet" as the pokemon to replace by default. This doesnt make much sense in our underwater ocean monument. So lets replace it with "tentacool" and since this isnt quite an early game structure, set the level to 30. Next is our Ominous Spawn, which is set to armarouge, so lets change that to "tentacruel" at level 60, double what a normal spawn is.

Thats actually it! Our first Spawner and Pokemon are now setup. So lets do the other mobs. Lets copy and paste the whole spawnerproperties object and do the next mob, the guardian.

>Note: Make sure you do not forget the , between each spawnerproperties object. The object being between {}. See updated file below:

>Here is our updated file:
<details>
  <summary> Click To Expand: </summary>

```
{
  "structureId": "nova_structures:trident_trial_monument",
  "spawnerProperties": [
    {
      "blockTypesToReplace": ["minecraft:trial_spawner"],
      "mobEntitiesInSpawnerToReplace": ["minecraft:drowned"],
      "lootTables": [],
      "ominousLootTables": [],
      "spawns": {
         "listOfPokemonToSpawn": [{
             "species": "tentacool",
             "spawnablePokemonStats": {
                 "level": 30
             }
         }],
         "listOfOminousPokemonToSpawn": [{
             "species": "tentacruel",
             "spawnablePokemonStats": {
                 "level": 60
             }
        }]
      }
    },
    {
      "blockTypesToReplace": ["minecraft:trial_spawner"],
      "mobEntitiesInSpawnerToReplace": ["minecraft:drowned"],
      "lootTables": [],
      "ominousLootTables": [],
      "spawns": {
         "listOfPokemonToSpawn": [{
             "species": "tentacool",
             "spawnablePokemonStats": {
                 "level": 30
             }
         }],
         "listOfOminousPokemonToSpawn": [{
             "species": "tentacruel",
             "spawnablePokemonStats": {
                 "level": 60
             }
         }]
      }
    }
  ]
}
```
</details>

Guardians are a bit more aggressive then Drowned. So I think the Carvanha line would be a good fit for this. Lets update the second SpawnerProperties object to replace "minecraft:guardian" with "carvanha" for default, and "sharpedo" for the ominous spawn.

>Here is our updated file:
<details>
  <summary> Click To Expand: </summary>

```
{
  "structureId": "nova_structures:trident_trial_monument",
  "spawnerProperties": [
    {
      "blockTypesToReplace": ["minecraft:trial_spawner"],
      "mobEntitiesInSpawnerToReplace": ["minecraft:drowned"],
      "lootTables": [],
      "ominousLootTables": [],
      "spawns": {
         "listOfPokemonToSpawn": [{
             "species": "tentacool",
             "spawnablePokemonStats": {
                 "level": 30
             }
         }],
         "listOfOminousPokemonToSpawn": [{
             "species": "tentacruel",
             "spawnablePokemonStats": {
                 "level": 60
             }
         }]
      }
    },
    {
      "blockTypesToReplace": ["minecraft:trial_spawner"],
      "mobEntitiesInSpawnerToReplace": ["minecraft:guardian"],
      "lootTables": [],
      "ominousLootTables": [],
      "spawns": {
         "listOfPokemonToSpawn": [{
             "species": "carvanha",
             "spawnablePokemonStats": {
                 "level": 30
             }
         }],
         "listOfOminousPokemonToSpawn": [{
             "species": "sharpedo",
             "spawnablePokemonStats": {
                 "level": 60
             }
         }]
      }
    }
  ]
}
```
</details>

Lets get to the fun bit. The Elder Guardian. The Elder Guardian is a minecraft boss and as such we want to kind of keep that theme going. So lets make sure the spawner can only spawn 1 per player but in turn lets make that pokemon more difficult. Im thinking of Gyarados for this as its pretty intimidating and fits the profile of the Elder Guardian slightly. Copy and paste another SpawnerProperties object and lets update it to "minecraft:elder_guardian" and "gyarados" for both regular and ominous spawns.

To restrict the spawns were going to need to add a few new fields to the Spawner Settings. add a field under "mobEntitiesInSpawnerToReplace" called "maximumNumberOfSimultaneousPokemon" and set it to 1. Add another field under that one called "totalNumberOfPokemonPerTrial" and set that to 1. This will ensure that no more than 1 pokemon can appear per player and the maximum number of pokemon fought before the trial is finished is 1.

>Here is our updated file:
<details>
  <summary> Click To Expand: </summary>

```
{
  "structureId": "nova_structures:trident_trial_monument",
  "spawnerProperties": [
    {
      "blockTypesToReplace": ["minecraft:trial_spawner"],
      "mobEntitiesInSpawnerToReplace": ["minecraft:drowned"],
      "lootTables": [],
      "ominousLootTables": [],
      "spawns": {
         "listOfPokemonToSpawn": [{
             "species": "tentacool",
             "spawnablePokemonStats": {
                 "level": 30
             }
         }],
         "listOfOminousPokemonToSpawn": [{
             "species": "tentacruel",
             "spawnablePokemonStats": {
                 "level": 60
             }
         }]
      }
    },
    {
      "blockTypesToReplace": ["minecraft:trial_spawner"],
      "mobEntitiesInSpawnerToReplace": ["minecraft:guardian"],
      "lootTables": [],
      "ominousLootTables": [],
      "spawns": {
         "listOfPokemonToSpawn": [{
             "species": "carvanha",
             "spawnablePokemonStats": {
                 "level": 30
             }
         }],
         "listOfOminousPokemonToSpawn": [{
             "species": "sharpedo",
             "spawnablePokemonStats": {
                 "level": 60
             }
         }]
      }
    },
    {
      "blockTypesToReplace": ["minecraft:trial_spawner"],
      "mobEntitiesInSpawnerToReplace": ["minecraft:elder_guardian"],
      "maximumNumberOfSimultaneousPokemon": 1,
      "totalNumberOfPokemonPerTrial": 1,
      "lootTables": [],
      "ominousLootTables": [],
      "spawns": {
         "listOfPokemonToSpawn": [{
             "species": "gyarados",
             "spawnablePokemonStats": {
                 "level": 30
             }
         }],
         "listOfOminousPokemonToSpawn": [{
             "species": "gyarados",
             "spawnablePokemonStats": {
                 "level": 60
             }
         }]
      }
    }
  ]
}
```
</details>

Lets make Gyrados more intimidating though and give it a higher level, a nature, defaultEVs, defaultIVs, and an ability. Lets also ensure its shiny just to make players extra sad they have to defeat a shiny pokemon. Finally lets also make the Ominous one a Mega pokemon just incase the [Mega Showdown](https://modrinth.com/mod/cobblemon-mega-showdown) mod is added.

>Here is our final file:
<details>
  <summary> Click To Expand: </summary>

```
{
  "structureId": "nova_structures:trident_trial_monument",
  "spawnerProperties": [
    {
      "blockTypesToReplace": ["minecraft:trial_spawner"],
      "mobEntitiesInSpawnerToReplace": ["minecraft:drowned"],
      "lootTables": [],
      "ominousLootTables": [],
      "spawns": {
         "listOfPokemonToSpawn": [{
             "species": "tentacool",
             "spawnablePokemonStats": {
                 "level": 30
             }
         }],
         "listOfOminousPokemonToSpawn": [{
             "species": "tentacruel",
             "spawnablePokemonStats": {
                 "level": 60
             }
         }]
      }
    },
    {
      "blockTypesToReplace": ["minecraft:trial_spawner"],
      "mobEntitiesInSpawnerToReplace": ["minecraft:guardian"],
      "lootTables": [],
      "ominousLootTables": [],
      "spawns": {
          "listOfPokemonToSpawn": [{
             "species": "carvanha",
             "spawnablePokemonStats": {
                 "level": 30
             }
          }],
          "listOfOminousPokemonToSpawn": [{
             "species": "sharpedo",
             "spawnablePokemonStats": {
                 "level": 60
             }
          }]
      }
    },
    {
      "blockTypesToReplace": ["minecraft:trial_spawner"],
      "mobEntitiesInSpawnerToReplace": ["minecraft:elder_guardian"],
      "maximumNumberOfSimultaneousPokemon": 1,
      "totalNumberOfPokemonPerTrial": 1,
      "lootTables": [],
      "ominousLootTables": [],
      "spawns": {
         "listOfPokemonToSpawn": [{
             "species": "gyarados",
             "spawnablePokemonStats": {
                 "level": 50,
                 "nature": "adamant",
                 "defaultEVs": [0,252,0,0,4,252],
                 "defaultIVs": [31,31,31,31,31,31],
                 "ability": "intimidate",
                 "isShiny": true
             }
         }],
         "listOfOminousPokemonToSpawn": [{
             "species": "gyarados",
             "spawnablePokemonStats": {
                 "level": 80,
                 "nature": "adamant",
                 "defaultEVs": [0,252,0,0,4,252],
                 "defaultIVs": [31,31,31,31,31,31],
                 "ability": "intimidate",
                 "form": ["mega"],
                 "isShiny": true
             }
         }]
      }
    }
  ]
}
```
</details>

## Step 7: Zip and Test
Zip up the folders at the data level (see image below)

<img width="651" height="323" alt="tutorial5" src="https://github.com/user-attachments/assets/61e40ca5-d439-4a7a-9fff-982b1faeaf93" />

Load up minecraft and create a new world and add your datapack to the world and locate the structure, or add your datapack to the existing world you previously made in Step 1 and find a new structure. This mod does not replace spawners from pre-existing chunks. Only new chunks.

<img width="697" height="400" alt="tutorial6" src="https://github.com/user-attachments/assets/15b5ec9d-6171-4b31-a311-ae2878f189b1" />
<img width="960" height="463" alt="tutorial7" src="https://github.com/user-attachments/assets/0f4eea82-4cf9-4da2-a8ec-c1155b97c00e" />

Looks like it worked! 

***

Just incase your zip didnt work, or you want this file for yourself, here is the finished datapack:
[Cobblemon Trials Edition - Tutorial.zip](https://github.com/user-attachments/files/30885340/Cobblemon.Trials.Edition.-.Tutorial.zip)


## Final Note
Thanks for following through this tutorial! Feel free to checkout the other pages for more details on all of the fields and values you can change in this mod. You can add multiple pokemon per spawn instance, different pokemon forms, and many more other features. Feel free to let me know if you want any more tutorials or if I can expand this one further!
