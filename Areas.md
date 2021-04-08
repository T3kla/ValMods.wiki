Areas is a mod designed to allow very granular modifications to the different spawning systems Valheim has for spawning stuff. To help this endeavour, the different systems are modified through different files for easy identification. The reality of it is that 

# Files Info
### [Areas](https://github.com/T3kla/ValMods/wiki/areas.json)
The document **areas.json** is used to stablishes zones. This zones  Their properties are retrieved via the field **cfg_id**.

### [Critters](https://github.com/T3kla/ValMods/wiki/critters.json)
When a critter is spawned, Areas intercept it and apply any modifications written in this file. Modifications are bound to the available components in monsters. Currently only part of the **Character** component is available for modification, but I'll be adding more.

### [SpawnSystem](https://github.com/T3kla/ValMods/wiki/ss_data.json)
**SpawnSystem** is the spawning system responsible for general world spawning. Most Boars, Deer, Fish and wandering Greydwarfs spawn using this system.
It uses a list **m_spawners** which contains **SpawnSystem.SpawnData** objects, which are the ones responsible for spawning critters according to the data they contain.

### [CreatureSpawner](https://github.com/T3kla/ValMods/wiki/cs_data.json)
**CreatureSpawner** is responsible for spawning specific critters in specific locations. For example: Surtlings, Elite_Blobs in front of swamp dungeons or Boars in abandoned villages.

### [SpawnArea](https://github.com/T3kla/ValMods/wiki/sa_data.json)
**SpawnArea** is the spawning system that destructible spawners have. They implement a list called **prefabs** that, contrary to its name, contains a weighted list of **SpawnArea.SpawnData** objects which specifies which critters to spawn.

# Planned Features
* Modify monster parameters
* Modify monster size
* Balanced / Editable Monster loot
* Modify monster damage / lvl by scaling parameters (player lvl, distance, world age...?)
* Respawn Dungeons / Camps
* Monster Variants
