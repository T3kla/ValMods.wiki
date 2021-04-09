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
`float` | **crouch_speed** |  | 
`float` | **walk_speed** |  | 
`float` | **speed** |  | 
`float` | **turn_speed** |  | 
`float` | **run_speed** |  | 
`float` | **run_turn_speed** |  | 
`float` | **fly_slow_speed** |  | 
`float` | **fly_fast_speed** |  | 
`float` | **fly_turn_speed** |  | 
`float` | **acceleration** |  | 
`float` | **jump_force** |  | 
`float` | **jump_force_forward** |  | 
`float` | **jump_force_tired_factor** |  | 
`float` | **air_control** |  | 
`bool` | **can_swim** |  | 
`float` | **swim_depth** |  | 
`float` | **swim_speed** |  | 
`float` | **swim_turn_speed** |  | 
`float` | **swim_acceleration** |  | 
`bool` | **flying** |  | 
`float` | **jump_stamina_usage** |  | 
`bool` | **tolerate_water** |  | 
`bool` | **tolerate_fire** |  | 
`bool` | **tolerate_smoke** |  | 
`float` | **health** |  | 
`bool` | **stagger_when_blocked** |  | 
`float` | **stagger_damage_factor** |  | 