From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.56") [1.56](offline_stub "Category:Introduced with Arma 3 version 1.56")

Hover & click on the images for description

### Description

Description:
:   Returns [Config](Config "Config") entry for the given scenario attribute from the 1st tier. The attribute can be config class or config property. If it is defined in multiple places, the command checks them in the following order:

    1. External *[Description.ext](Description.ext "Description.ext")* file
    2. [Eden Editor](Eden_Editor__Scenario_Atttributes "Eden Editor: Scenario Atttributes") scenario attribute

    So if attribute exists in both places, attribute from [description.ext](Description.ext "Description.ext") is used. Previously, scenario attributes were extracted from *Description.ext* using [missionConfigFile](missionConfigFile "missionConfigFile"). That still works, but it ignores attributes set directly in the editor and it should not be used anymore.

Groups:
:   [Config](offline_stub "Category:Command Group: Config")[Mission Information](offline_stub "Category:Command Group: Mission Information")

### Syntax

Syntax:
:   getMissionConfig attribute

Parameters:
:   attribute: [String](String "String") - attribute name

Return Value:
:   [Config](Config "Config")

### Examples

Example 1:
:   _header [=](a___b) getMissionConfig "Header";

    Returns scenario header config. Replaces the previous approach which would scan only the external *Description.ext* file, but ignore the value set in the Eden Editor:

    _header [=](a___b) <missionConfigFile> [>>](config_greater_greater_name) "Header"; // Old approach

### Additional Information

See also:
:   [getMissionConfigValue](getMissionConfigValue "getMissionConfigValue") [missionConfigFile](missionConfigFile "missionConfigFile") [BIS_fnc_getParamValue](BIS_fnc_getParamValue "BIS fnc getParamValue") [Mission_Parameters](Mission_Parameters "Mission Parameters")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=getMissionConfig&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=getMissionConfig&oldid=341696>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.56](offline_stub "Category:Introduced with Arma 3 version 1.56")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Config](offline_stub "Category:Command Group: Config")
* [Command Group: Mission Information](offline_stub "Category:Command Group: Mission Information")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")