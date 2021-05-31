Areas is a mod designed to allow very granular modifications to the different spawning systems in Valheim. To help this endeavour, the systems are modified through specific YAML files for easy identification.

‎<p align="center">[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/E1E04DO7O)</p>

# Commands
**Spawn Critter**: `asc [critter_name] -c [cfg] -p [x,y,z]`
* `-c [cfg]` Set the configuration to apply. Use cases:
  * `-c vanilla` Will not apply modifications other than setting the level
  * `-c some_cfg` Will apply this cfg modifications for this critter, if found
  * `not stated` Will trigger an area check and apply the first configuration it can find
* `-p [x,y,z]` Where to spawn the critter. Use cases:
  * `-p 0,0,0` Will generate the critter in the point x = 0, y = 0, z = 0
  * `not stated` Will search a patch of floor 5 units in front of your character and set it as spawn point

**Create Spawner**: `acs [critter_name] -p [x,y,z] -t [respawn_time] -d [respawn_at_day] -n [respawn_at_night]`
* `-p [x,y,z]` Where to spawn the critter. Use cases:
  * `-p 0,0,0` Will generate the critter in the point x = 0, y = 0, z = 0
  * `not stated` Will search a patch of floor 5 units in front of your character and set it as spawn point
* `-t [respawn_time]` Minutes it takes the spawner to check if it should spawn a new critter. Use cases:
  * `-t 1` Will check to spawn a new critter 1 minute after the death of the previous critter.
  * `not stated` Set a 30 minutes wait time.

**List Spawners**: `als`

**Remove Spawners**: `ars -r [radios:float] -c [critter_name:string]`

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
