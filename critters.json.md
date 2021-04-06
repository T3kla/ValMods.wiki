## Example:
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