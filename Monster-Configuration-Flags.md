# Monster Configuration Flags
## General
* `(string)` **id** - Set are id. This id is what **Areas** will search to find their **AreaConfig**.
* `(int)` **layer** - Overlapping areas will be resolved using this number. Higher numbers means higher priority.

## Level
* `(int)` **level_max** - Set max level at which given critter can appear
* `(int)` **level_min** - Set min level at which given critter can appear
* `(int)` **level_lvlUpChance** - Set chance of critter levelling up from min to max level. Range: [0,100]
* `(int)` **level_fixed** - Fix critter level

## Health