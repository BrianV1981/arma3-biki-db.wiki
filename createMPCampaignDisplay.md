From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.62") [1.62](offline_stub "Category:Introduced with Arma 3 version 1.62")

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Create a MP campaign display. The class name must be a mission collection declared in the configs; for example, <configFile> [>>](config_greater_greater_name) "CfgMissions" [>>](config_greater_greater_name) "MPMissions" [>>](config_greater_greater_name) "Apex"  
    If the class does not exist or is not a mission collection, the display will be created empty.

Groups:
:   [GUI Control](offline_stub "Category:Command Group: GUI Control")

### Syntax

Syntax:
:   display createMPCampaignDisplay class

Parameters:
:   display: [Display](Display "Display")
:   class: [String](String "String") - mission collection classname

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   <findDisplay> 46 createMPCampaignDisplay "Apex";

### Additional Information

See also:
:   [createMissionDisplay](createMissionDisplay "createMissionDisplay") [playMission](playMission "playMission") [playScriptedMission](playScriptedMission "playScriptedMission") [hostMission](hostMission "hostMission")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=createMPCampaignDisplay&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[R3vo](offline_stub "User:R3vo") - [c](offline_stub "Special:Contributions/R3vo")
:   Posted on Jul 14, 2016 - 23:16 (UTC)
:   <findDisplay> 46 createMPCampaignDisplay "123";

    [![APEX Protocol Campaign Screen](/wikidata/images/9/92/MPCampaignDisplay_Apex_Protocol.jpg)](offline_stub "APEX Protocol Campaign Screen")

Retrieved from "<https://community.bistudio.com/wiki?title=createMPCampaignDisplay&oldid=368963>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.62](offline_stub "Category:Introduced with Arma 3 version 1.62")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: GUI Control](offline_stub "Category:Command Group: GUI Control")
* [Scripting Commands: Local Effect](offline_stub "Category:Scripting Commands: Local Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")