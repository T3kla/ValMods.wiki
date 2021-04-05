# Critters
When a critter is spawned, Areas intercept it and apply any modifications written in this file, when applies. This modifications are bound to the available components in monsters. Currently only part of the **Character** component is available for modification.

# Example:
```json
{
    "cfg_0": {
        "Greyling": {
            "level_min": 2,
            "level_max": 3,
            "level_lvlUpChance": 10
        },
        "Greydwarf": {
            "level_min": 2,
            "level_max": 3,
            "level_lvlUpChance": 30
        }
    },
    "cfg_1": {
        "Troll": {
            "level_fixed": 5
        },
        "Greydwarf_Shaman": {
            "level_fixed": 5
        }
    }
}
```

## Flags
Type  | Flag  | Description | Range
:---: | :---: | ----------- | :---:
`int` | **level_max** | Set max level at which given critter can appear | [1,∞]
`int` | **level_min** | Set min level at which given critter can appear | [1,level_max]
`int` | **level_lvlUpChance** | Set chance% of critter levelling up from min to max level. | [0,100]
`int` | **level_fixed** | Fix critter level | [1,∞]