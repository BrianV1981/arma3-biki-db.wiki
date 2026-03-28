From Bohemia Interactive Community

Category: [Arma 3: Editing](offline_stub "Category:Arma 3: Editing")

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.18") [2.18](offline_stub "Category:Introduced with Arma 3 version 2.18")

Arma 3 v2.18 improved and extended the vehicle respawn functionality. The new options can be found on [respawnVehicle](respawnVehicle "respawnVehicle") and [getRespawnVehicleInfo](getRespawnVehicleInfo "getRespawnVehicleInfo") pages.

### Description.ext

⚠

Any mode set for vehicle that is invalid (e.g 4/"GROUP") will be treated as 0/"NONE".

| Respawn Type | | Available To | |
| --- | --- | --- | --- |
| Number | String | Character | Vehicle |
| 0 | "NONE" | Checked | Checked |
| 1 | "BIRD" | Checked | Unchecked |
| 2 | "INSTANT" | Checked | Checked |
| 3 | "BASE" | Checked | Checked |
| 4 | "GROUP" | Checked | Unchecked |
| 5 | "SIDE" | Checked | Unchecked |

The 'respawn' mode parameter is applied to both units and vehicles. Since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.18") [2.18](offline_stub "Category:Introduced with Arma 3 version 2.18") there is a new [respawnVehicle](respawnVehicle "respawnVehicle") parameter that can set individual respawn mode for vehicles:

| Before [Arma 3 logo black.png](offline_stub "Category:Introduced with Arma 3 version 2.18") [2.18](offline_stub "Category:Introduced with Arma 3 version 2.18") | Since [Arma 3 logo black.png](offline_stub "Category:Introduced with Arma 3 version 2.18") [2.18](offline_stub "Category:Introduced with Arma 3 version 2.18") |
| --- | --- |
| ``` respawn = 3;				// sets respawn mode for units and vehicles respawnDelay = 8;			// sets respawn delay for units   respawnVehicleDelay = 30;	// sets respawn delay for vehicles ``` | ``` respawn = 3;				// sets respawn mode for units respawnDelay = 8;			// sets respawn delay for units // if 'respawnVehicle' is not set, 'respawn' is used for vehicles respawnVehicle = 2;			// sets respawn mode for vehicles respawnVehicleDelay = 30;	// sets respawn delay for vehicles ``` |

### 3den Editor

There are 6 respawn options in the 3DEN in Multiplayer options:

* Disabled - same as "NONE" or 0
* Respawn on Custom Position - same as "BASE" or 3
* Resapwn on Position Of Death - same as "INSTANT" or 2
* Switch to Group Member - same as "GROUP" or 4
* Switch to Side Member - same as "SIDE" or 5
* Switch to Spectator - same as "BIRD" or 1

This option is mirroring 'respawn' from description.ext. Only Disabled, Respawn on Custom Position and Resapwn on Position Of Death apply to vehicles.
There is no separate option for individual vehicle respawn mode, which is currently available in description.ext and via script command only.

Other parameters are:

* Respawn Delay - same as 'respawnDelay' from description.ext
* Vehicle Respawn Delay - same as 'respawnVehicleDelay' from description.ext

The description.ext respawn params take priority over 3DEN respawn params.

### Script

The vehicle respawn params can be set via [respawnVehicle](respawnVehicle "respawnVehicle") and read via [getRespawnVehicleInfo](getRespawnVehicleInfo "getRespawnVehicleInfo"). The script commands also provide additional options not available otherwise.

In addition to setting respawn mode and delay, it is possible to set:

* a finite number of respawns for a vehicle
* whether or not the old wreck should be deleted when new vehicle respawns (wreck left behind gets the _oldwreck suffix in [vehicleVarName](vehicleVarName "vehicleVarName") for it)
* force vehicle to spawn on the server (by default vehicle will spawn on the client it was destroyed)
* whether or not the vehicle respawns in the air
* the respawn unit
* the respawn side
* whether or not the respawned vehicle uses marker direction

The vehicle respawn is handled at the client where vehicle was destroyed. If client leaves the server, the vehicle respawn will be transferred to the server.
Vehicle placed in editor will also spawn on the server for the very first time.

[respawnVehicle](respawnVehicle "respawnVehicle") now has an option to force vehicle respawn on the server regardless, which should make it easier to use [respawnVehicle](respawnVehicle "respawnVehicle") command as it requires vehicle to be [local](local "local").
When vehicle respawn is "BASE", the moment a vehicle is destroyed, a respawn marker for it is chosen, which could be returned with [getRespawnVehicleInfo](getRespawnVehicleInfo "getRespawnVehicleInfo"). This is the process of selecting such marker:

1. vehicle specific side specific: search for all markers that prefix with "respawn_<vehicleVarName>_<side>", for example "respawn_car1_west_1". If several are found, a random one is chosen
2. vehicle specific: search for all markers that prefix with "respawn_<vehicleVarName>", for example "respawn_car1_123". If several are found, a random one is chosen
3. vehicle general side specific: search for all markers that prefix with "respawn_vehicle_<side>", for example "respawn_vehicle_east_FOREST". If several are found, a random one is chosen
4. vehicle general: search for all markers that prefix with "respawn_vehicle", for example "respawn_vehicle_garage". If several are found, a random one is chosen
5. any respawn marker: search for all markers that prefix with "respawn", for example "respawn_left1". If several are found, a random one is chosen
6. if no markers found, the wreck position and direction is used.

When a marker is found, the respawn position is chosen randomly within the marker. If the marker is Icon, or the size of the marker is 0, the position is marker position.
If the marker is Ellipse or Rectangular, the position is chosed randomly within its area.
Vehicle direction is chosen randomly unless specified to take direction of the marker with [respawnVehicle](respawnVehicle "respawnVehicle").
Alternatively, the respawn position can be passed as return value in the vehicle's [Respawn event handler](Arma_3__Event_Handlers#Respawn "Arma 3: Event Handlers").
By default all vehicles are respawned on the ground even if position's height is above the ground.
[respawnVehicle](respawnVehicle "respawnVehicle") has an option to respawn in the air.

Many respawn params can be ajusted on the fly while the vehicle is in respawn queue, but the vehicle has to be [local](local "local") for this to have an effect.

Vehicle specific side specific marker could be used to have the same named vehicle spawn on enemy or friendly side, depending on the respawn side param set with [respawnVehicle](respawnVehicle "respawnVehicle") command.
If there are 2 markers "respawn_car1_west", "respawn_car1_east", car1 will respawn on the marker that matches respawn side set after vehicle entered into repsawn queue.
For example one could make a scenario where enemy vehicles could get commandeered and on the next respawn appear on friendly side.

Retrieved from "<https://community.bistudio.com/wiki?title=Vehicle_Respawn&oldid=373037>"

[Category](offline_stub "Special:Categories"):

* [Arma 3: Editing](offline_stub "Category:Arma 3: Editing")