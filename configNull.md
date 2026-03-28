From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.56") [1.56](offline_stub "Category:Introduced with Arma 3 version 1.56")

Hover & click on the images for description

### Description

Description:
:   A non-existing [Config](Config "Config").

    ⚠

    Unlike other null values ([objNull](objNull "objNull"), [grpNull](grpNull "grpNull"), etc), configNull returns [true](true "true") when compared to itself.

    configNull [==](a____b) configNull; // returns true
    <isNull> configNull; // returns true
    configNull <isEqualTo> configNull; // returns true
    configNull [==](a____b) <configFile> [>>](config_greater_greater_name) "ANonExistentEntry"; // returns true

Groups:
:   [Variables](offline_stub "Category:Command Group: Variables")[Config](offline_stub "Category:Command Group: Config")

### Syntax

Syntax:
:   configNull

Return Value:
:   [Config](Config "Config")

### Examples

Example 1:
:   _config [=](a___b) <missionNamespace> <getVariable> ["myConfig", configNull];

Example 2:
:   <str> configNull; // returns ""

### Additional Information

See also:
:   [controlNull](controlNull "controlNull") [displayNull](displayNull "displayNull") [grpNull](grpNull "grpNull") [locationNull](locationNull "locationNull") [objNull](objNull "objNull") [taskNull](taskNull "taskNull") [teamMemberNull](teamMemberNull "teamMemberNull") [scriptNull](scriptNull "scriptNull") [typeName](typeName "typeName") [isNull](isNull "isNull")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=configNull&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=configNull&oldid=321052>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.56](offline_stub "Category:Introduced with Arma 3 version 1.56")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Variables](offline_stub "Category:Command Group: Variables")
* [Command Group: Config](offline_stub "Category:Command Group: Config")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")