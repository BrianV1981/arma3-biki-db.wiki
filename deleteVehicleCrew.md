From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.32") [1.32](offline_stub "Category:Introduced with Arma 3 version 1.32")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Deletes a member of or the whole crew of a vehicle. Human players cannot be deleted.

    ⓘ

    This command attempts to move the given [crew](crew "crew") member out before deleting it. Made especially for deleting dead crew members, as using conventional [deleteVehicle](deleteVehicle "deleteVehicle") leads to all sorts of bugs and ghost objects. While the argument is global, you should take extra steps and execute this where vehicle is [local](Multiplayer_Scripting#Locality "Multiplayer Scripting") as moving units out of the vehicle happens where vehicle is [local](Multiplayer_Scripting#Locality "Multiplayer Scripting") and you want this to always precede deletion.

Groups:
:   [Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")

### Syntax

Syntax:
:   vehicle deleteVehicleCrew unit

Parameters:
:   vehicle: [Object](Object "Object")
:   unit: [Object](Object "Object")

Return Value:
:   [Nothing](Nothing "Nothing")

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.06") [2.06](offline_stub "Category:Introduced with Arma 3 version 2.06")

### Alternative Syntax

Syntax:
:   deleteVehicleCrew vehicle

Parameters:
:   vehicle: [Object](Object "Object")

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   // delete when knowing the vehicle
    _helicopter deleteVehicleCrew <driver> _helicopter;
    // delete when only knowing the unit
    // vehicle _soldier deleteVehicleCrew _soldier; // may return the unit itself when used on dead crew
    <objectParent> _soldier deleteVehicleCrew _soldier; // faster and always returns the vehicle

Example 2:
:   Delete entire crew:

    deleteVehicleCrew _tank; // since v2.06
    { _helicopter deleteVehicleCrew [_x](Magic_Variables#x) } <forEach> <crew> _helicopter; // before v2.06

### Additional Information

See also:
:   [createVehicleCrew](createVehicleCrew "createVehicleCrew") [moveInDriver](moveInDriver "moveInDriver") [moveInGunner](moveInGunner "moveInGunner") [moveInCommander](moveInCommander "moveInCommander") [moveInTurret](moveInTurret "moveInTurret") [moveInCargo](moveInCargo "moveInCargo")  [Deleted EH](Arma_3__Event_Handlers#Deleted "Arma 3: Event Handlers")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=deleteVehicleCrew&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Killzone_Kid](offline_stub "User:Killzone Kid") - [c](offline_stub "Special:Contributions/Killzone Kid")
:   Posted on Aug 31, 2014 - 10:15 (UTC)
:   If you delete the AI pilot with <deleteVehicle> <driver> heli the co-pilot will jump out.  
    If you delete the AI pilot with heli deleteVehicleCrew <driver> heli the co-pilot will stay.

Retrieved from "<https://community.bistudio.com/wiki?title=deleteVehicleCrew&oldid=347420>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.32](offline_stub "Category:Introduced with Arma 3 version 1.32")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")
* [Scripting Commands: Global Effect](offline_stub "Category:Scripting Commands: Global Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")