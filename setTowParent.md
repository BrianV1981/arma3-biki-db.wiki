From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.06") [2.06](offline_stub "Category:Introduced with Arma 3 version 2.06")

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   | Simulation | Towable | Can Tow |
    | --- | --- | --- |
    | CarX | Checked | Checked |
    | TankX | Unchecked | Checked |
    | AirplaneX | Unchecked | Unchecked |
    | BoatX | Unchecked | Unchecked |

    Allows a vehicle to be towed by another. This loosens the towed vehicle's brakes and turns its steering wheels toward the towing vehicle.

    Supposed to be used together with a rope connecting both vehicles.

Multiplayer:
:   ⚠

    If a [player](player "player") enters the towing vehicle, the towed one will try to change its locality to be local to that [player](player "player"). This might be problematic if there is another [player](player "player") already in the towed vehicle. It is recommended to not have anyone in the towed vehicle!

Groups:
:   [PhysX](offline_stub "Category:Command Group: PhysX")[Ropes and Sling Loading](offline_stub "Category:Command Group: Ropes and Sling Loading")

### Syntax

Syntax:
:   towedVehicle setTowParent towingVehicle

Parameters:
:   towedVehicle: [Object](Object "Object") - vehicle of type CarX (no tanks, no aircrafts, no boats)
:   towingVehicle: [Object](Object "Object") - vehicle of type CarX or TankX (no aircrafts, no boats)

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   { <moveOut> [_x](Magic_Variables#x) } <forEach> <crew> _towedVehicle; // make sure nobody is in the towed vehicle
    _towedVehicle <lock> <true>; // make sure everybody stays out of it
    <ropeCreate> [_bobcat, [0,-5,0], _towedVehicle, [0,2,0]];
    _towedVehicle setTowParent _bobcat;

### Additional Information

See also:
:   [getTowParent](getTowParent "getTowParent") [ropeCreate](ropeCreate "ropeCreate")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=setTowParent&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=setTowParent&oldid=373896>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 2.06](offline_stub "Category:Introduced with Arma 3 version 2.06")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: PhysX](offline_stub "Category:Command Group: PhysX")
* [Command Group: Ropes and Sling Loading](offline_stub "Category:Command Group: Ropes and Sling Loading")
* [Scripting Commands: Global Effect](offline_stub "Category:Scripting Commands: Global Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")