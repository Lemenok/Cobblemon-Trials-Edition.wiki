### Changes in the v2.0+ structures are as follows:
- Added a new Optional Sub record called "SpawnablePokemonStats" since "SpawnablePokemonProperties" has a limit of 16.
- Moved form, level gender, nature, defaultEVs, defaultIVs, ability, dynaMaxLevel, TeraType, and isShiny to "SpawnablePokemonStats".
- Added moves and HeldItem to "SpawnablePokemonStats".
- Added aspects and isAlwaysAlpha to "SpawnablePokemonProperties".
- form is now a List of Strings, not just a string.
- Level is now listed as "Optional" and will default to level 25 if not set.
- Weight is now listed as "Optional" and will default to 10 if not set.

Pokemon are rolled into the Structure files and are listed out within the spawners. Pokemon can be configured to be as random or as specific as you may want. With EVs, IVs, form, and even Scale. 

Keep in mind that "Random" also only applies to the Spawner, not the Pokemon within the Spawner. So for example, if the random Nature rolled is "Jolly" all Pokemon from that Cobblemon Trial Spawner will be Jolly, but another Spawner nearby may have a different nature. If there are enough requests, I may see if I can change this, so each Pokemon spawned is completely random. But it didn't seem worth the effort as of this time.

***

>Here is a example JSON for a Pokemon with all fields:
<details>
  <summary> Click To Expand: </summary>

```
{
          "species": "charcadet",
          "weight": 80,
          "scaleModifier": 1,
          "isUncatchable": true,
          "mustBeDefeatedInBattle": true,
          "isAggressive": false,
          "isAlwaysAlpha": false,
          "aspects": "mini-boss",
          "spawnablePokemonStats": {
               "form": ["normal"],
               "level": 20,
               "gender": "male",
               "nature": "adamant",
               "defaultEVs": [0,0,0,10,0,20],
               "defaultIVs": [0,0,0,0,0,31],
               "ability": "flashfire",
               "moves": ["flamecharge","lavaplume"],
               "heldItem": "minecraft:blaze_powder"
               "dynaMaxLevel": 0,
               "teraType": "bug",
               "isShiny": false,
          }
        }
```

</details>

>Here is the same example with the minimum required fields:
<details>
  <summary> Click to Expand: </summary>

```
{
   "species": "charcadet"
}
```

</details>

### Here is a detailed breakdown of each field for SpawnablePokemonProperties and what they do in the json:
***
>### species - _string_ - (Required)
>- The name of the Pokemon.
>

>### weight - _int_ - (Optional) - Default: 10
>- The weight of the Pokemon determining the chance to spawn if there are multiple Pokemon listed in the spawn pool.
>

>### scaleModifier - _float_ - (Optional) - Default: 1
>- The scale of the Pokemon spawned. 2 would represent 2x the size.
>- Examples: 1, 1.3, 2.0

>### isUncatchable - _boolean_ - (Required) - Default: true
>- If the Pokemon spawned can be catchable or not.

>### mustBeDefeatedInBattle - _boolean_ - (Optional) - Default: false
>- If the Pokemon spawned can be damaged with weapons outside of battle.

>### isAggressive - _boolean_ - (Optional) - Default: true
>- If the Pokemon spawned will be aggressive if Fight or Flight is installed.

>### isAlwaysAlpha - _boolean_ - (Optional) - Default: true
>- If the Pokemon spawned will always be an Alpha Pokemon (Only supported for Cobblemon 1.8).

>### aspects - _list of strings_ - (Optional) - Default: empty
>- If the Pokemon spawned will have unique aspects to it. Typically used for quests or other integrations.
>- Examples: "mini-boss", "netherfortress", "anything really."

>### SpawnablePokemonStats - _object_ - (Optional) - Default: (all defaults listed below)
>- See Below.




### Here is a detailed breakdown of each field for SpawnablePokemonStats and what they do in the json:
***
> ### form - _list of strings_ - (Optional) - Default: ""
>- The list of forms for the Pokemon, this is used to set a Pokemon to a regional variant, mega, or gmax form.
>- Examples: ["normal"], ["alolan"], ["mega"], ["gmax"], ["gunslinger","mega_x"]

>### level - _int_ - (Optional) - Default: 25
>- The Level of the Pokemon when it is spawned by the Cobblemon Trial Spawner.
>

>### gender - _string_ - (Optional) - Default: ""
>- The Gender of the Pokemon when it is spawned. If the Gender supplied doesn't exist, it will choose a random one.

>### nature - _string_ - (Optional) - Default: ""
>- The Nature of the Pokemon when it is spawned. If the Nature supplied doesn't exist, it will choose a random one.

>### defaultEVs - _list of ints_ - (Optional) - Default: []
>- The default EVs for Pokemon spawned. It must either be empty, or have 6 values. Otherwise the values will be ignored, Each value must be between 0 and 252, with the total not exceeding more then 510 cumulatively.
>- The order is HP, Attack, Defense, Sp Atk, Sp Def, Speed
>- Examples: [252,100,0,0,0,158], [], [0,10,0,0,40,0]

>### defaultIVs - _list of ints_ - (Optional) - Default: ""
>- The default IVs for Pokemon spawned. It must either be empty, or have 6 values. Otherwise the values will be ignored. Each value must be between 0 and 31.
>- The order is HP, Attack, Defense, Sp Atk, Sp Def, Speed
>- Examples: [31,31,31,31,31,31], [], [0,10,0,0,15,0]

>### ability - _string_ - (Optional) - Default: ""
>- The ability of the Pokemon spawned by the Cobblemon Trial Spawner. This does allow illegal abilities to be set, which I have left for fun interactions for boss Pokemon.

>### moves - _list of strings_ - (Optional) - Default: ""
>- default moves that will be set for the pokemon spawned regardless of level or if the pokemon actually can learn the move.
>- Examples: "triattack", "shadowball"

>### heldItem - _resourceLocation_ - (Optional) - Default: ""
>- the item that a spawned pokemon will hold.
>- Examples: "minecraft:stick", "cobblemon:potion"

>### dynaMaxLevel - _int_ - (Optional) - Default: 0
>- The level of Dynamax the Pokemon will have when it is spawned. Its range is between 0 and 10. Any value higher will cap at 10.

>### teraType - _string_ - (Optional) - Default: ""
>- The Tera Type of the Pokemon will have when it is spawned.
>- Example: "fire", "electric", "stellar"

>### isShiny- _boolean_ - (Optional) - Default: false
>- If the Pokemon spawned will be shiny.