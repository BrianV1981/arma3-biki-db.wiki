From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.18") [2.18](offline_stub "Category:Introduced with Arma 3 version 2.18")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Returns various properties for the respawning vehicle (see [Vehicle Respawn](Vehicle_Respawn "Vehicle Respawn")). All properties are synched over the network and should be the same on every client including [JIP](JIP "JIP").

Groups:
:   [Multiplayer](offline_stub "Category:Command Group: Multiplayer")

### Syntax

Syntax:
:   getRespawnVehicleInfo vehicle

Parameters:
:   vehicle: [Object](Object "Object") - transport

Return Value:
:   [Array](Array "Array") with [respawnDelay, respawnCount, deleteOldWreck, respawnOnServer, respawnFlying, respawnUnit, respawnMode, respawnSide, useRespawnMarkerDir, canRespawn, isRespawning, respawnMarkerName, respawnTimeRemaining, missionRespawnDelay, missionRespawnMode]

    * respawnDelay: [Number](Number "Number") - how long the vehicle will be in respawn queue after death. -1 - 'missionRespawnDelay' value is used.
    * respawnCount: [Number](Number "Number") - how many times left for the vehicle to respawn. -1 - indefinite, 0 - no more respawns
    * deleteOldWreck: [Boolean](Boolean "Boolean") - if [true](true "true") then the old wreck will be deleted when vehicle respawns.
    * respawnOnServer: [Boolean](Boolean "Boolean") - if [true](true "true") the wreck will be transfered to the server and vehicle will respawn on server.
    * respawnFlying: [Boolean](Boolean "Boolean") - if [true](true "true") vehicle will not be forced to the ground and if can fly and has pilot will be spawned flying.
    * respawnUnit: [Object](Object "Object") - pilot/driver unit that will be placed into the new vehicle.
    * respawnMode: [Number](Number "Number") - individual respawn mode for this vehicle. Any mode other than 2,3 or -1 means disabled respawn. -1 - use 'missionRespawnMode'
    * respawnSide: [Side](Side "Side") - what side markers to use for respawn. For example if 'respawnSide' set to [east](east "east") the markers with names 'respawn_vehicle_eastXXX' and 'respawn_eastXXX' will be used.
    * useRespawnMarkerDir: [Boolean](Boolean "Boolean") - align respawned vehicle with respawn marker direction or with wreck direction if no marker found or "INSTANT" mode is used. Otherwise, direction is random.
    * canRespawn: [Boolean](Boolean "Boolean") - [true](true "true") if vehicle is respawnable (all conditions for respawn are ok)
    * isRespawning: [Boolean](Boolean "Boolean") - [true](true "true") if vehicle is currently in the respawn queue awaiting respawn.
    * respawnMarkerName: [String](String "String") - Chosen vehicle respawn marker, when vehicle respawns it will use the marker params. The respawn marker is processed instantly uppon vehicle's death.
    * respawnTimeRemaining: [Number](Number "Number") - how long left before the respawn. -1 after vehicle has respawned or has respawn disabled.
    * missionRespawnDelay: [Number](Number "Number") - global mission vehicle respawn delay. script command > mission param > 3DEN param
    * missionRespawnMode: [Number](Number "Number") - global mission vehicle respawn mode. script command > mission param > 3DEN param

### Alternative Syntax

Syntax:
:   vehicle getRespawnVehicleInfo index

Parameters:
:   vehicle: [Object](Object "Object") - transport
:   index: [Number](Number "Number") - property index (see main syntax, for example 10 for isRespawning)

Return Value:
:   [Anything](Anything "Anything") - depends on the requested property, or [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   <private> _vehInfo [=](a___b) getRespawnVehicleInfo veh1;

Example 2:
:   <private> _isRespawning [=](a___b) veh1 getRespawnVehicleInfo 10;

### Additional Information

See also:
:   [Vehicle Respawn](Vehicle_Respawn "Vehicle Respawn") [respawnVehicle](respawnVehicle "respawnVehicle")[playerRespawnTime](playerRespawnTime "playerRespawnTime")[getEntityInfo](getEntityInfo "getEntityInfo")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=getRespawnVehicleInfo&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=getRespawnVehicleInfo&oldid=377795>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 2.18](offline_stub "Category:Introduced with Arma 3 version 2.18")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Multiplayer](offline_stub "Category:Command Group: Multiplayer")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")