From Bohemia Interactive Community

[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.05") [1.05](offline_stub "Category:Introduced with Armed Assault version 1.05")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Returns the role a unit is assigned to within its assigned vehicle.

    ⓘ

    See [AI Group Vehicle Management](AI_Group_Vehicle_Management "AI Group Vehicle Management") for more information.

Multiplayer:
:   On a client the command will return empty arrays for every unit that is not local. On the server the command correctly returns the role, regardless of the units locality.

Groups:
:   [Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")

### Syntax

Syntax:
:   assignedVehicleRole unitName

Parameters:
:   unitName: [Object](Object "Object")

Return Value:
:   [Array](Array "Array") - the array which is returned contains:  

    * [] - not assigned to any vehicle
    * ["driver"] - Assigned as driver
    * ["cargo"] or [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.32") [1.32](offline_stub "Category:Introduced with Arma 3 version 1.32") ["cargo", [turret path]] - assigned as cargo
    * ["turret", turretPath] - assigned to a turret (turretPath format [Turret Path](Turret_Path "Turret Path"))

### Examples

Example 1:
:   _RoleArray [=](a___b) assignedVehicleRole <player>;

Example 2:
:   Get weapons available to player at player occupied turret:

    _weaponsTurret [=](a___b) <vehicle> <player> <weaponsTurret> (assignedVehicleRole <player> <select> 1);

### Additional Information

See also:
:   [addVehicle](addVehicle "addVehicle") [assignedVehicle](assignedVehicle "assignedVehicle") [unassignVehicle](unassignVehicle "unassignVehicle") [leaveVehicle](leaveVehicle "leaveVehicle") [assignAsCargo](assignAsCargo "assignAsCargo") [assignAsCommander](assignAsCommander "assignAsCommander") [assignAsDriver](assignAsDriver "assignAsDriver") [assignAsGunner](assignAsGunner "assignAsGunner") [assignAsTurret](assignAsTurret "assignAsTurret") [crew](crew "crew") [assignedVehicles](assignedVehicles "assignedVehicles") [assignedGroup](assignedGroup "assignedGroup") [fullCrew](fullCrew "fullCrew")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=assignedVehicleRole&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Killzone_Kid](offline_stub "User:Killzone Kid") - [c](offline_stub "Special:Contributions/Killzone Kid")
:   Posted on Aug 31, 2013 - 16:18 (UTC)
:   When player is in a group of AIs and is not the leader, assignedVehicleRole of the player could be unpredictable and absolutely not related to the position player occupies.
    In short, forget about this command for the player, it is unreliable and has been broken too many times in the past.

Retrieved from "<https://community.bistudio.com/wiki?title=assignedVehicleRole&oldid=338904>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Armed Assault version 1.05](offline_stub "Category:Introduced with Armed Assault version 1.05")
* [ArmA: Armed Assault: New Scripting Commands](offline_stub "Category:ArmA: Armed Assault: New Scripting Commands")
* [ArmA: Armed Assault: Scripting Commands](offline_stub "Category:ArmA: Armed Assault: Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")