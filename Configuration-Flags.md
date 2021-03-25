# Area Config (area_configs.json)
Type  | Flag  | Description | Range
:---: | :---: | ----------- | :---:
`(string)` | **id** | Set are id. This id is what **Areas** will search to find their **AreaConfig**. |
`(int)` | **layer** | Overlapping areas will be resolved using this number. Higher numbers means higher priority. | [0,∞]
`(CritterCfg)` | **general** | This modifiers will apply to every critter spawned in the area. |
`(List<CritterCfg>)` | **specific** | Allows critter-specific modifications. | [0,∞]

# Critter Config
## General
Type  | Flag  | Description | Range
:---: | :---: | ----------- | :---:
`(string)` | **name** | Act as an ID and will be used when spawning critters to find specific modifications. | [1,∞]

## Level
Type  | Flag  | Description | Range
:---: | :---: | ----------- | :---:
`(int)` | **level_max** | Set max level at which given critter can appear | [1,∞]
`(int)` | **level_min** | Set min level at which given critter can appear | [1,level_max]
`(int)` | **level_lvlUpChance** | Set chance% of critter levelling up from min to max level. | [0,100]
`(int)` | **level_fixed** | Fix critter level | [1,∞]

## Health

