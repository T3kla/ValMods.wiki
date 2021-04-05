# SpawnArea
**SpawnArea** is the spawning system that destructible spawners have. They implement a list called **prefabs** that, contrary to its name, contains a weighted list of **SpawnArea.SpawnData** objects which specifies which critters to spawn.

# Example:
```json
{
    "cfg_0": {
        "Spawner_Blob": {
            "max_level": 2,
            "min_level": 4,
            "levelUp_chance": 13,
            "respawn_time_minutes": 0,
            "trigger_distance": 30,
            "trigger_noise": 0,
            "spawn_at_day": true,
            "spawn_at_night": false,
            "require_spawn_area": false,
            "spawn_in_player_base": false,
            "set_patrol_spawn_point": false
        }
    },
    "cfg_1": {
        "Spawner_BlobElite": {
            "max_level": 1,
            "min_level": 3,
            "levelUp_chance": 50,
            "respawn_time_minutes": 0,
            "trigger_distance": 60,
            "trigger_noise": 0,
            "spawn_at_day": true,
            "spawn_at_night": true,
            "require_spawn_area": false,
            "spawn_in_player_base": false,
            "set_patrol_spawn_point": false
        }
    }
}
```

## Flags
Type  | Flag  | Description | Range
:---: | :---: | ----------- | :---:
`int` | **max_level** | Set group max spawn size. | [group_size_min,∞]
`int` | **min_level** | Set group min spawn size. | [1,group_size_max]
`int` | **levelUp_chance** |  | [1,∞]
`bool` | **respawn_time_minutes** |  | 
`bool` | **trigger_distance** | 
`int` | **max_altitude** |  | [1,∞]
`int` | **max_altitude** |  | [1,∞]

## Prefab Names
Since the system is... a little weird, we have to resort to prefab names to modify creature spawners.
--Name-- | --Critter-- 
:---: | :---: 
Spawner_Blob | Blob 
Spawner_BlobElite | BlobElite
Spawner_Boar | Boar
Spawner_Draugr | Draugr
Spawner_Draugr_Elite | Draugr_Elite
Spawner_Draugr_Noise | Draugr
Spawner_Draugr_Ranged | Draugr_Ranged
Spawner_Draugr_Ranged_Noise | Draugr_Ranged
Spawner_Draugr_respawn_30 | Draugr
Spawner_Fenring | Fenring
Spawner_Fish4 | Fish4_cave
Spawner_Ghost | Ghost
Spawner_Goblin | Goblin
Spawner_GoblinArcher | GoblinArcher
Spawner_GoblinBrute | GoblinBrute
Spawner_GoblinShaman | GoblinShaman
Spawner_Greydwarf | Greydwarf
Spawner_Greydwarf_Elite | Greydwarf_Elite
Spawner_Greydwarf_Shaman | Greydwarf_Shaman
Spawner_Hatchling | Hatchling
Spawner_imp | Surtling
Spawner_imp_respawn | Surtling
Spawner_Leech_cave | Leech_cave
Spawner_Location_Elite | Greydwarf_Elite
Spawner_Location_Greydwarf | Greydwarf
Spawner_Location_Shaman | Greydwarf_Shaman
Spawner_Skeleton | Skeleton
Spawner_Skeleton_night_noarcher | Skeleton_NoArcher
Spawner_Skeleton_poison | Skeleton_Poison
Spawner_Skeleton_respawn_30 | Skeleton
Spawner_StoneGolem | StoneGolem
Spawner_Troll | Troll
Spawner_Wraith | Wraith
