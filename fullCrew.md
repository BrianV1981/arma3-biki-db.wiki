From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.34") [1.34](offline_stub "Category:Introduced with Arma 3 version 1.34")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Returns an array with all crew inside given vehicle, with or without empty seats.

    ⚠

    With the introduction of person turrets (FFV), the returned *cargoIndex* works with [moveInCargo](moveInCargo "moveInCargo") but does not with [actions](action "action") such as "GetInCargo" and "MoveToCargo".
    To find out indexes for actions, use the "cargo" filter (See [Example 3](#Example_3)).

Groups:
:   [Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")

### Syntax

Syntax:
:   fullCrew vehicle

Parameters:
:   vehicle: [Object](Object "Object")

Return Value:
:   [Array](Array "Array") - list of arrays in format [unit, role, cargoIndex, turretPath, personTurret, assignedUnit, positionName]:

    * unit: [Object](Object "Object")
    * role: [String](String "String") - not always lowercase before [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.04") [2.04](offline_stub "Category:Introduced with Arma 3 version 2.04")
    * cargoIndex: [Number](Number "Number")
    * turretPath: [Turret Path](Turret_Path "Turret Path")
    * personTurret: [Boolean](Boolean "Boolean")
    * [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.12") [2.12](offline_stub "Category:Introduced with Arma 3 version 2.12") assignedUnit: [Object](Object "Object") - see *assignAsXXX* commands, [assignAsDriver](assignAsDriver "assignAsDriver") for example
    * [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.12") [2.12](offline_stub "Category:Introduced with Arma 3 version 2.12") positionName: [String](String "String") - un[localized](localize "localize") entry for turret's `gunnerName`, for example "$STR_A3_TURRETS_CARGOTURRET_R2"

### Alternative Syntax

Syntax:
:   fullCrew [vehicle, type, includeEmpty]

Parameters:
:   vehicle: [Object](Object "Object")
:   type: [String](String "String") - role filter (case-insensitive). An invalid value (e.g "") will return all positions. Available values:

    * "driver"
    * "commander"
    * "gunner"
    * "turret"
    * "cargo"

since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/25px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.56") [1.56](offline_stub "Category:Introduced with Arma 3 version 1.56")
:   includeEmpty: [Boolean](Boolean "Boolean") - (Optional, default [false](false "false")) include empty crew seats

Return Value:
:   [Array](Array "Array") - list of arrays in format [unit, role, cargoIndex, turretPath, personTurret, assignedUnit, positionName]:

    * unit: [Object](Object "Object")
    * role: [String](String "String") - not always lowercase before [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.04") [2.04](offline_stub "Category:Introduced with Arma 3 version 2.04")
    * cargoIndex: [Number](Number "Number")
    * turretPath: [Turret Path](Turret_Path "Turret Path")
    * personTurret: [Boolean](Boolean "Boolean")
    * [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.12") [2.12](offline_stub "Category:Introduced with Arma 3 version 2.12") assignedUnit: [Object](Object "Object") - see *assignAsXXX* commands, [assignAsDriver](assignAsDriver "assignAsDriver") for example
    * [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.12") [2.12](offline_stub "Category:Introduced with Arma 3 version 2.12") positionName: [String](String "String") - un[localized](localize "localize") entry for turret's `gunnerName`, for example "$STR_A3_TURRETS_CARGOTURRET_R2"

### Examples

Example 1:
:   _list [=](a___b) fullCrew <vehicle> <player>;
    /*
    returns for example (on an armed WY-55 Hellcat):
    [
    [R Alpha 1-1:1, "driver", -1, [], false, R Alpha 1-1:1, "$STR_POSITION_DRIVER"],
    [R Alpha 1-1:2, "turret", -1, [0], false, R Alpha 1-1:2, "$STR_A3_COPILOT"]
    ]
    */

Example 2:
:   _list [=](a___b) fullCrew [<vehicle> <player>, "turret"];
    /*
    returns for example (on an armed WY-55 Hellcat):
    [
    [R Alpha 1-1:2, "turret", -1, [0], false, R Alpha 1-1:2, "$STR_A3_COPILOT"]
    ]
    */

Example 3:
:   <private> _actionCompatibleCargoIndexes [=](a___b) fullCrew [heli, "cargo", <true>];
    /*
    returns for example (on an empty armed WY-55 Hellcat):
    [
    [objNull, "cargo", 2, [], false, objNull, "$STR_GETIN_POS_PASSENGER"],
    [objNull, "cargo", 3, [], false, objNull, "$STR_GETIN_POS_PASSENGER"],
    [objNull, "cargo", 4, [], false, objNull, "$STR_GETIN_POS_PASSENGER"],
    [objNull, "cargo", 5, [], false, objNull, "$STR_GETIN_POS_PASSENGER"]
    ]
    using the element's index is compatible with action cargo commands - see below
    */
    // the following commands will put the player in the same seat:
    <player> <moveInCargo> [heli, 2];
    <player> <action> ["GetInCargo", heli, 0];

### Additional Information

See also:
:   [crew](crew "crew") [createVehicleCrew](createVehicleCrew "createVehicleCrew") [assignedVehicleRole](assignedVehicleRole "assignedVehicleRole") [allTurrets](allTurrets "allTurrets") [emptyPositions](emptyPositions "emptyPositions")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=fullCrew&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=fullCrew&oldid=377160>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.34](offline_stub "Category:Introduced with Arma 3 version 1.34")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")