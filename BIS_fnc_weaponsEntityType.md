From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")

Hover & click on the images for description

### Description

Description:
:   Return object's weapons as defined in config. Scans also turrets and pylons.

Execution:
:   [call](call "call")

Groups:
:   [Weapons](offline_stub "Category:Function Group: Weapons")

### Syntax

Syntax:
:   class call BIS_fnc_weaponsEntityType

Parameters:
:   class: [String](String "String") or [Array](Array "Array") of [Strings](String "String") - entity classes

Return Value:
:   [Array](Array "Array") of [Strings](String "String")

### Examples

Example 1:
:   ["B_Soldier_GL_F"] <call> BIS_fnc_weaponsEntityType;
    // returns e.g ["arifle_MX_GL_ACO_F","hgun_P07_F","Throw","Put"]

Example 2:
:   "B_Plane_CAS_01_dynamicLoadout_F" <call> BIS_fnc_weaponsEntityType;
    /*
    returns e.g
    [
    "Gatling_30mm_Plane_CAS_01_F",
    "Laserdesignator_pilotCamera",
    "CMFlareLauncher",
    "Missile_AA_04_Plane_CAS_01_F",
    "Rocket_04_HE_Plane_CAS_01_F",
    "Missile_AGM_02_Plane_CAS_01_F",
    "Bomb_04_Plane_CAS_01_F",
    "Rocket_04_AP_Plane_CAS_01_F"
    ]
    */

### Additional Information

See also:
:   [weapons](weapons "weapons") [weaponsTurret](weaponsTurret "weaponsTurret")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_weaponsEntityType&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_weaponsEntityType&oldid=327745>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Weapons](offline_stub "Category:Function Group: Weapons")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")