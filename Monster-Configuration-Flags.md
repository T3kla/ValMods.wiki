# Monster Configuration Flags
## General
Type  | Flag  | Description | Range
:---: | :---: | ----------- | :---:
`(string)` | **id** | Set are id. This id is what **Areas** will search to find their **AreaConfig**. |
`(int)` | **layer** | Overlapping areas will be resolved using this number. Higher numbers means higher priority. | [0,100]

## Level
Type  | Flag  | Description | Range
:---: | :---: | ----------- | :---:
`(int)` | **level_max** | Set max level at which given critter can appear | [0,100]
`(int)` | **level_min** | Set min level at which given critter can appear | [0,level_max]
`(int)` | **level_lvlUpChance** | Set chance of critter levelling up from min to max level. | [0,100]
`(int)` | **level_fixed** | Fix critter level | [0,100]

## Health

