From Bohemia Interactive Community

[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Ceases the using of the vehicle by a group and unassigns vehicle from the group.
    If the argument is a single unit, the vehicle will be unassigned from unit's group.
    After vehicle is unassigned from the group, each individual crew member then unassigned from the vehicle.  
      
    In short the command could be hypothetically presented as:  

    leaveVehicle [=](a___b) un<-><addVehicle> [+](_) <unassignVehicle> <forEach> <crew>

    However, to make it more reliable, it is best to move unit out of the vehicle manually with [moveOut](moveOut "moveOut") and force unassign the vehicle with [unassignVehicle](unassignVehicle "unassignVehicle").

    ⓘ

    See [AI Group Vehicle Management](AI_Group_Vehicle_Management "AI Group Vehicle Management") for more information.

Groups:
:   [Unit Control](offline_stub "Category:Command Group: Unit Control")[Groups](offline_stub "Category:Command Group: Groups")

### Syntax

Syntax:
:   group leaveVehicle vehicle

Parameters:
:   group: [Group](Group "Group") or [Object](Object "Object") - object's [Group](Group "Group") is used
:   vehicle: [Object](Object "Object")

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   _unit leaveVehicle _vehicle;

Example 2:
:   _grp leaveVehicle _vehicle;

### Additional Information

See also:
:   [addVehicle](addVehicle "addVehicle") [assignAsCargo](assignAsCargo "assignAsCargo") [assignAsCommander](assignAsCommander "assignAsCommander") [assignAsDriver](assignAsDriver "assignAsDriver") [assignAsGunner](assignAsGunner "assignAsGunner") [assignedVehicle](assignedVehicle "assignedVehicle") [unassignVehicle](unassignVehicle "unassignVehicle") [doGetOut](doGetOut "doGetOut") [commandGetOut](commandGetOut "commandGetOut") [createVehicleCrew](createVehicleCrew "createVehicleCrew") [assignedVehicles](assignedVehicles "assignedVehicles") [assignedGroup](assignedGroup "assignedGroup") [fullCrew](fullCrew "fullCrew")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=leaveVehicle&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Killzone_Kid](offline_stub "User:Killzone Kid") - [c](offline_stub "Special:Contributions/Killzone Kid")
:   Posted on Aug 31, 2013 - 16:08 (UTC)
:   In Arma 3 this command will not force a player to exit from a vehicle. It will unassign vehicle role for this player. AI crew however will also disembark.

Retrieved from "<https://community.bistudio.com/wiki?title=leaveVehicle&oldid=347946>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 2 version 1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")
* [Arma 2: New Scripting Commands](offline_stub "Category:Arma 2: New Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Unit Control](offline_stub "Category:Command Group: Unit Control")
* [Command Group: Groups](offline_stub "Category:Command Group: Groups")
* [Scripting Commands: Local Effect](offline_stub "Category:Scripting Commands: Local Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")