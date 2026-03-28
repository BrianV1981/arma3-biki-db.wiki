From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.08") [1.08](offline_stub "Category:Introduced with Arma 3 version 1.08")

Hover & click on the images for description

### Description

Description:
:   Return object category and type.

Execution:
:   [call](call "call")

Groups:
:   [Object Manipulation](offline_stub "Category:Function Group: Object Manipulation")

### Syntax

Syntax:
:   anObject call BIS_fnc_objectType

Parameters:
:   anObject: [String](String "String") or [Object](Object "Object")

Return Value:
:   [Array](Array "Array") - in format [category, type]. One of:

    | Soldier | Vehicle / VehicleAutonomous | Logic | Object |
    | --- | --- | --- | --- |
    | * AT * Civilian * Diver * Infantry * Medic * MG * Officer * Pilot * Sniper * SpecialForces * UAVPilot | * Car * Helicopter * Motorcycle * Plane * Ship * StaticWeapon * Submarine * TrackedAPC * Tank * WheeledAPC | * Logic * Module | * Ammobox * Animal * Backpack * Camera * Church * Effect * Fire * Flag * Helipad * House * Marker * Mine * Parachute * Seagull * Sound * Target * Thing * Trigger * UnknownObject * VASI * Wreck |

### Examples

Example 1:
:   <private> _myType [=](a___b) <player> <call> BIS_fnc_objectType;

Example 2:
:   <private> _myType [=](a___b) "B_MRAP_01_F" <call> BIS_fnc_objectType;

### Additional Information

See also:
:   [typeOf](typeOf "typeOf") [countType](countType "countType") [isKindOf](isKindOf "isKindOf")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_objectType&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_objectType&oldid=327120>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.08](offline_stub "Category:Introduced with Arma 3 version 1.08")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Object Manipulation](offline_stub "Category:Function Group: Object Manipulation")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")