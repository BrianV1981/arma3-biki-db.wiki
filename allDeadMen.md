From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Return a list of dead units including agents. Dead unit might be inside vehicle.

Groups:
:   [Object Detection](offline_stub "Category:Command Group: Object Detection")

### Syntax

Syntax:
:   allDeadMen

Return Value:
:   [Array](Array "Array") of [Objects](Object "Object")

### Examples

Example 1:
:   { <deleteVehicle> [_x](Magic_Variables#x) } <forEach> allDeadMen;

### Additional Information

See also:
:   [allDead](allDead "allDead") [allUnits](allUnits "allUnits") [allGroups](allGroups "allGroups") [playableUnits](playableUnits "playableUnits") [switchableUnits](switchableUnits "switchableUnits") [units](units "units") [vehicles](vehicles "vehicles") [allCurators](allCurators "allCurators") [getCorpse](getCorpse "getCorpse")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=allDeadMen&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Pierre MGI](offline_stub "User:Pierre MGI") - [c](offline_stub "Special:Contributions/Pierre MGI")
:   Posted on Oct 15, 2015 - 04:08 (UTC)
:   As dead men are civilian side, don't try to count them with { <side> [_x](Magic_Variables#x) <isEqualTo> <east> } <count> allDeadMen; result will always be 0.  
    Use the configfile "side" instead:

    0 <spawn>
    {
    <while> { <true> } <do>
    {
    <sleep> 0.1;
    _westScore [=](a___b)
    {
    <getNumber> (<configFile> [>>](config_greater_greater_name) "CfgVehicles" [>>](config_greater_greater_name) <typeOf> [_x](Magic_Variables#x) [>>](config_greater_greater_name) "side") [==](a____b) 0
    } <count> allDeadMen;
    <hintSilent> <format> ["East killed: %1", _westScore];
    };
    };

Retrieved from "<https://community.bistudio.com/wiki?title=allDeadMen&oldid=377006>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Object Detection](offline_stub "Category:Command Group: Object Detection")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")