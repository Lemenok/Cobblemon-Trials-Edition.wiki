Structure files are the main files of the configuration. They contain the Structure Id, Spawner's information, and Pokemon information assigned to that Spawner. Loot tables are linked in this file by using the name of the json file in the "loot_table" folder.

***

>Here is a example JSON file for a Structure with all fields:
<details>
  <summary> Click To Expand: </summary>

```
{
  "structureId": "minecraft:fortress",
  "spawnerProperties": [
    {
      "blockEntityTypesToReplace": ["minecraft:mob_spawner"],
      "mobEntitiesInSpawnerToReplace": ["minecraft:blaze"],
      "ticksBetweenSpawnAttempts": 40,
      "spawnerCooldown": 36000,
      "playerDetectionRange": 14,
      "spawnRange": 4,
      "maximumNumberOfSimultaneousPokemon": 2,
      "maximumNumberOfSimultaneousPokemonAddedPerPlayer": 1,
      "totalNumberOfPokemonPerTrial": 4,
      "totalNumberOfPokemonPerTrialAddedPerPlayer": 1,
      "lootTables": ["cobblemontrialsedition:fortress"],
      "ominousLootTables": ["cobblemontrialsedition:ominous-fortress"],
      "ominousSpawnerAttacksEnabled": false,
      "doPokemonSpawnedGlow": true,
      "listOfPokemonToSpawn": [{
          "species": "charcadet",
          "weight": 80,
          "form": "normal",
          "level": 20,
          "gender": "",
          "nature": "",
          "defaultEVs": [],
          "defaultIVs": [],
          "ability": "",
          "dynaMaxLevel": 0,
          "teraType": "bug",
          "isShiny": false,
          "scaleModifier": 1,
          "isUncatchable": true,
          "mustBeDefeatedInBattle": true
        }],
      "listOfOminousPokemonToSpawn": [
        {
          "species": "armarouge",
          "weight": 20,
          "form": "normal",
          "level": 40,
          "gender": "",
          "nature": "",
          "defaultEVs": [],
          "defaultIVs": [],
          "ability": "",
          "dynaMaxLevel": 0,
          "teraType": "poison",
          "isShiny": false,
          "scaleModifier": 1,
          "isUncatchable": true,
          "mustBeDefeatedInBattle": true
        }]
    }
  ]
}
```

</details>

>Here is the same example file with the minimum required fields:
<details>
  <summary> Click to Expand: </summary>

```
  "structureId": "minecraft:fortress",
  "spawnerProperties": [
    {
      "blockEntityTypesToReplace": ["minecraft:mob_spawner"],
      "mobEntitiesInSpawnerToReplace": ["minecraft:blaze"],
      "lootTables": ["cobblemontrialsedition:fortress"],
      "ominousLootTables": ["cobblemontrialsedition:ominous-fortress"],
      "listOfPokemonToSpawn": [{
          "species": "charcadet",
          "weight": 80,
          "level": 20
        }],
      "listOfOminousPokemonToSpawn": [
        {
          "species": "armarouge",
          "weight": 20,
          "level": 40
        }]
    }
  ]
}
```

</details>

### Here is a detailed breakdown of each field and what they do in the json file:
***
>### structureId - _holderset(list or tags of ResourceLocations)_ - (Required)
>- The full id of the structure that the spawners will be replaced.
>  - Examples: "minecraft:stronghold", ["nova_structures:trident_trial_monument", "minecraft:stronghold"]["#nova_structures:shrines"])

>### spawnerProperties - _list of spawnerProperties_ - (Required)
>- An array of spawner properties. Each spawner property contains all of the information for a spawner replacement.
>

> ### blockEntityTypesToReplace - _list of strings_ - (Required)
>- The ids of either the Mob Spawner or Trial Spawner that you want to replace with these settings in the structure, since it is an array you can list both. 
>- **Note: It cannot be any other id then the following as of right now:**
>- **minecraft:mob_spawner**
>- **minecraft:trial_spawner**
>- **minecraft:sculk_shrieker**

>### mobEntitiesInSpawnerToReplace - _list of strings_ - (Required)
>- The ids of the mobs that exist in the spawner in the structure that you want to replace. This is a list, so if you want to replace multiple spawners that have different mobs in them with the same type of Cobblemon Trial Spawner, you can list them.
>  - Example: if you want to replace a Mob Spawner that spawns blazes, you want to use the id of the blaze, "minecraft:blaze"
>- **Note: If you are replacing Sculk Shriekers it needs to be the following:**
>- **minecraft:warden**

>### ticksBetweenSpawnAttempts - _int_ - (Optional) - Default: 40
>- The number of ticks the Cobblemon Trial Spawner will wait before attempting to spawn another pokemon.

>### spawnerCooldown - _int_ - (Optional) - Default: 36000
>- The number of ticks the Cobblemon Trial Spawner waits after a trial is finished before being ready to spawn again.

>### playerDetectionRange - _int_ - (Optional) - Default: 14
>- The number of blocks that the Cobblemon Trial Spawner will check for a player to activate and start spawning.

>### spawnRange - _int_ - (Optional) - Default: 4
>- The number of blocks the Cobblemon Trial Spawner will check to spawn a Pokemon.

>### maximumNumberOfSimultaneousPokemon - _int_ - (Optional) - Default: 2
>- The maximum number of pokemon the Cobblemon Trial Spawner will allow spawned at the same time.

>### maximumNumberOfSimultaneousPokemonAddedPerPlayer - _int_ - (Optional) - Default: 1
>- The amount each additional player will add to the maximum limit the Cobblemon Trial Spawner will allow spawned at the same time.

>### totalNumberOfPokemonPerTrial - _int_ - (Optional) - Default: 4
>- The total amount of Pokemon spawned by the Cobblemon Trial Spawner before the trial ends and loot is dispensed.

>### totalNumberOfPokemonPerTrialAddedPerPlayer - _int_ - (Optional) - Default: 1
>- The amount each additional player will add to the total number of Pokemon the Cobblemon Trial Spawner will spawn per trial.

>### lootTables - _list of lootTables_ - (Required)
>- The List of loot tables that the Cobblemon Trial Spawner will dispense from when a trial is completed.
>- ***Notes:***
>  - ***If replacing a Minecraft Trial Spawner, leaving this empty will have the Cobblemon Trial Spawner inherit the loot tables.***
>  - ***You can use any Loot Table, including Minecraft Loot Tables or other Modded Tables.***
>  - ***If you create your own Loot table in the "loot_table" folder, it will need the cobblemontrialsedition location. "cobblemontrialsedition:fortress"***

>### ominousLootTables - _list of lootTables_ - (Required)
>- The List of loot tables that the Cobblemon Trial Spawner will dispense when it is Ominous.
>- ***Notes:***
>  - ***If replacing a Minecraft Trial Spawner, leaving this empty will have the Cobblemon Trial Spawner inherit the loot tables.***
>  - ***You can use any Loot Table, including Minecraft Loot Tables or other Modded Tables.***
>  - ***If you create your own Loot table in the "loot_table" folder, it will need the cobblemontrialsedition location. "cobblemontrialsedition:fortress"***

>### ominousSpawnerAttacksEnabled - _boolean_ - (Optional) - Default: false
>- This will determine if the Spawner is Ominous, Splash potions will be ejected at players and pokemon during the duration of the trial.

>### doPokemonSpawnedGlow - _boolean_ - (Optional) - Default: true
>- This determines if Spawned Pokemon from Cobblemon Trial Spawners are glowing.

>### listOfPokemonToSpawn - _list of pokemonProperties_ - (Required)
>- This is a list of Pokemon that will be spawned by the Cobblemon Trial Spawner
>- Please see the Pokemon Page for a more detailed breakdown.

>### listOfOminousPokemonToSpawn - _list of pokemonProperties_ - (Required)
>- This is a list of Pokemon that will be spawned by the Cobblemon Trial Spawner when it is Ominous.
>- Please see the Pokemon Page for a more detailed breakdown.