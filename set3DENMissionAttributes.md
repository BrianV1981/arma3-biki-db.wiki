From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.56") [1.56](offline_stub "Category:Introduced with Arma 3 version 1.56")

Hover & click on the images for description

### Description

Description:
:   Set [scenario attributes](Eden_Editor__Scenario_Atttributes "Eden Editor: Scenario Atttributes").
    An attribute is identified by its property (data when it is an engine-driven attribute) value in config.
    For the list of all attributes with their properties, see [Mission Attributes](Eden_Editor__Setting_Attributes#Scenario "Eden Editor: Setting Attributes").

    ⚠

    Attributes are available only within the Eden Editor workspace. You cannot access them in scenario preview or exported scenario!

Groups:
:   [Eden Editor](offline_stub "Category:Command Group: Eden Editor")

### Syntax

Syntax:
:   set3DENMissionAttributes [[section1, class1, value1], ...]

Parameters:
:   sectionN: [String](String "String") - attribute section. See [Sections & Properties](Eden_Editor__Setting_Attributes#Sections_.26_Properties "Eden Editor: Setting Attributes")
:   classN: [String](String "String") - attribute name
:   valueN: [Anything](Anything "Anything") - new attribute value

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   // set respawn type to 3 and respawn delay to 10 seconds
    set3DENMissionAttributes [["Multiplayer", "respawn", 3], ["Multiplayer", "respawnDelay", 10]];

### Additional Information

See also:
:   [get3DENMissionAttribute](get3DENMissionAttribute "get3DENMissionAttribute") [set3DENMissionAttribute](set3DENMissionAttribute "set3DENMissionAttribute")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=set3DENMissionAttributes&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[R3vo](offline_stub "User:R3vo") - [c](offline_stub "Special:Contributions/R3vo")
:   Posted on Jan 02, 2019 - 12:09 (UTC)
:   Usually, the attributes value can be received by

    _sectionName <get3DENMissionAttribute> _attributeName; // See example above

    However, if the attribute was not changed and it is default value is used [get3DENMissionAttribute](get3DENMissionAttribute "get3DENMissionAttribute") might return [Nothing](Nothing "Nothing"), even though in [Eden Editor](offline_stub "Category:Eden Editor") the attribute has got a value. In that case the attribute's config name is not identical to the 'property' or 'data' config value. To get the right values in these cases one has to do:  

    _sectionName <get3DENMissionAttribute> _propertyName;
    // or
    _sectionName <get3DENMissionAttribute> _dataName;

Retrieved from "<https://community.bistudio.com/wiki?title=set3DENMissionAttributes&oldid=364856>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.56](offline_stub "Category:Introduced with Arma 3 version 1.56")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Eden Editor](offline_stub "Category:Command Group: Eden Editor")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")