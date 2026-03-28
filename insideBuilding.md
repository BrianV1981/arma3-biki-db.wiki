From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.12") [2.12](offline_stub "Category:Introduced with Arma 3 version 2.12")

Hover & click on the images for description

### Description

Description:
:   Returns how much a man is inside a building. The value is the same as normally returned by weapons/ammo sound controller "interior".
    It is possible to modify an individual object to use sound interior with [enableAudioFeature](enableAudioFeature "enableAudioFeature").

    ⓘ

    The sound is considered internal when the corresponding surface sound name starts with "int_".
    An object placed inside a building that does not have model CfgSurfaces' [soundEviron](Config_Properties_Megalist#soundEviron "Config Properties Megalist")[sic](offline_stub "Template:sic") parameter named this way would generate external sound inside the building, and insideBuilding on top of this object would return 0.

Groups:
:   [Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")

### Syntax

Syntax:
:   insideBuilding man

Parameters:
:   man: [Object](Object "Object") - entity of class Man

Return Value:
:   [Number](Number "Number") - in range 0..1, where 0 is outside, 1 is inside

### Examples

Example 1:
:   <private> _isFullyInside [=](a___b) insideBuilding <player> [==](a____b) 1;

### Additional Information

See also:
:   [buildingPos](buildingPos "buildingPos") [buildingExit](buildingExit "buildingExit") [enableAudioFeature](enableAudioFeature "enableAudioFeature") [BIS_fnc_buildingPositions](BIS_fnc_buildingPositions "BIS fnc buildingPositions")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=insideBuilding&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=insideBuilding&oldid=338343>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 2.12](offline_stub "Category:Introduced with Arma 3 version 2.12")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")