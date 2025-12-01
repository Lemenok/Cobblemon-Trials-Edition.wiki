Structure files are the main files of the configuration. They contain the Structure Id, Spawner's information, and Pokemon information assigned to that Spawner. Loot tables are linked in this file by using the name of the json file in the "loot_table" folder.

Here is a detailed breakdown of each field and what they do in the json file:
***
### structureId (Required)
- The full id of the structure that the spawners will be replaced.
  - Examples: (minecraft:stronghold, nova_structures:trident_trial_monument)

### spawnerProperties (Required)
- An array of spawner properties. Each spawner property contains all of the information for a spawner replacement.

### blockEntityTypesToReplace (Required)
- The ids of either the Mob Spawner or Trial Spawner that you want to replace with these settings in the structure, since it is an array you can list both. 
- **Note: It cannot be any other id then the following as of right now:**
  - minecraft:mob_spawner
  - minecraft:trial_spawner

### mobEntitiesInSpawnerToReplace (Required)
- The ids of the mobs that exist in the spawner in the structure that you want to replace. This is a list, so if you want to replace multiple spawners that have different mobs in them with the same type of Cobblemon Trial Spawner, you can list them.
  - Example: if you want to replace a Mob Spawner that spawns blazes, you want to use the id of the blaze, minecraft:blaze

### ticksBetweenSpawnAttempts (Optional) - Default: 40
- The number of ticks the Cobblemon Trial Spawner will wait before attempting to spawn another pokemon.

### ticksBetweenSpawnAttempts (Optional) - Default: 40
### ticksBetweenSpawnAttempts (Optional) - Default: 40
### ticksBetweenSpawnAttempts (Optional) - Default: 40
### ticksBetweenSpawnAttempts (Optional) - Default: 40
### ticksBetweenSpawnAttempts (Optional) - Default: 40


***

Here is a example JSON file for a Structure with all fields:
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
      "totalNumberOfPokemonPerTrial": 6,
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

Here is the same example file with the minimum required fields:
```
  "structureId": "minecraft:fortress",
  "spawnerProperties": [
    {
      "blockEntityTypesToReplace": ["minecraft:mob_spawner"],
      "mobEntitiesInSpawnerToReplace": ["minecraft:blaze"],
      "lootTables": ["cobblemontrialsedition:fortress"],
      "ominousLootTables": ["cobblemontrialsedition:ominous-fortress"],
      "ominousSpawnerAttacksEnabled": false,
      "doPokemonSpawnedGlow": true,
      "listOfPokemonToSpawn": [{
          "species": "charcadet",
          "weight": 80,
          "level": 20,
        }],
      "listOfOminousPokemonToSpawn": [
        {
          "species": "armarouge",
          "weight": 20,
          "level": 40,
        }]
    }
  ]
}
```