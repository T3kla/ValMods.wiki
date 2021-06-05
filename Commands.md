# Commands
### **Spawn Critter**: `asc [critter_name] -c [cfg] -p [x,y,z]`
```
asc Boar
asc Boar -c config
```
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