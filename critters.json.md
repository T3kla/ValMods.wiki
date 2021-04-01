# Critter Config

Example:
```
{
    "cfg_1": {},
    "cfg_2": {
        "Greyling": {
            "level_min": 3,
            "level_max": 5,
            "level_lvlUpChance": 50
        },
        "Greydwarf": {
            "level_min": 3,
            "level_max": 5,
            "level_lvlUpChance": 50
        },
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