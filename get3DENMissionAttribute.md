From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.56") [1.56](offline_stub "Category:Introduced with Arma 3 version 1.56")

Hover & click on the images for description

### Description

Description:
:   Return value of [scenario attribute](Eden_Editor__Scenario_Atttributes "Eden Editor: Scenario Atttributes"). For a list of all available mission attributes see [Mission Attributes](Eden_Editor__Setting_Attributes#Scenario "Eden Editor: Setting Attributes").

    ⚠

    Attributes are available only within the Eden Editor workspace. You cannot access them in scenario preview or exported scenario!

Groups:
:   [Eden Editor](offline_stub "Category:Command Group: Eden Editor")

### Syntax

Syntax:
:   section get3DENMissionAttribute class

Parameters:
:   section: [String](String "String") - attribute section. See [Sections & Properties](Eden_Editor__Setting_Attributes#Sections_.26_Properties "Eden Editor: Setting Attributes")
:   class: [String](String "String") - attribute name

Return Value:
:   [Anything](Anything "Anything")

### Examples

Example 1:
:   <systemChat> <str> ("Multiplayer" get3DENMissionAttribute "respawn");

### Additional Information

See also:
:   [set3DENMissionAttributes](set3DENMissionAttributes "set3DENMissionAttributes")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=get3DENMissionAttribute&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

:   Posted on 2016-02-26 - 16:54 (UTC)

[R3vo](offline_stub "User:R3vo")
:   The class names of the vanilla sections are:

    | Display Name | Class Name (section) |
    | --- | --- |
    | Environment | Intel |
    | Multiplayer | Multiplayer |
    | Performance | GarbageCollection |
    | Preferences | Preferences |

:   Posted on 2020-11-02 - 16:57 (UTC)

[R3vo](offline_stub "User:R3vo")
:   It seems that [Preferences](Eden_Editor__Configuring_Attributes#Preferences "Eden Editor: Configuring Attributes") can be returned just fine during preview.

Retrieved from "<https://community.bistudio.com/wiki?title=get3DENMissionAttribute&oldid=341146>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.56](offline_stub "Category:Introduced with Arma 3 version 1.56")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Eden Editor](offline_stub "Category:Command Group: Eden Editor")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")