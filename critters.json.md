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
--- | _**--- Custom Variables ---**_ | ---------------------------------------------------- | 
`int` | **level_max** | Set max level at which given critter can appear. | [level_min,∞]
`int` | **level_min** | Set min level at which given critter can appear. | [1,level_max]
`int` | **level_lvlUpChance** | Set chance of critter levelling up from min to max level. | [0,100]
`int` | **level_fixed** | Overrides critter level. | [1,∞]
`string` | **color** | Hex format: #, 00-red, 00-green, 00-blue, 00-alpha. Alpha have to be pretty low for the original texture to be visible. Use values from 20 to 40 aprox. | [#00000024, #ffffff24]
`float` | **size** | Multiplies critter size by given amount. A value of 2 will double the size while a value of 0.5 will half it. | [0.1,50] 
--- | _**--- Character Variables ---**_ | ---------------------------------------------------- | 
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
----- | _**--- Monster AI Variables ---**_ | ---------------------------------------------------- | 
`float` | **alert_range**  |  | 
`bool` | **flee_if_hurt_when_target_cant_be_reached** |  | 
`bool` | **flee_if_not_alerted** |  | 
`float` | **flee_if_low_health** |  | 
`bool` | **circulate_while_charging** |  | 
`bool` | **circulate_while_charging_flying** |  | 
`bool` | **enable_hunt_player** |  | 
`bool` | **attack_player_objects** |  | 
`bool` | **attack_player_objects_when_alerted** |  | 
`float` | **intercept_time_max** |  | 
`float` | **intercept_time_min** |  | 
`float` | **max_chase_distance** |  | 
`float` | **min_attack_interval** |  | 
`float` | **circle_target_interval** |  | 
`float` | **circle_target_duration** |  | 
`float` | **circle_target_distance** |  | 
`bool` | **sleeping** |  | 
`bool` | **noise_wakeup** |  | 
`float` | **noise_range_scale** |  | 
`float` | **wakeup_range** |  | 
`bool` | **avoid_land** |  | 
`float` | **consume_range** |  | 
`float` | **consume_search_range** |  | 
`float` | **consume_search_interval** |  | 
`float` | **consume_heal** |  | 