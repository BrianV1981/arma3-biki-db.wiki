From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.00") [2.00](offline_stub "Category:Introduced with Arma 3 version 2.00")

[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Returns an array with all [mission event handlers](addMissionEventHandler "addMissionEventHandler").

Groups:
:   [Diagnostic](offline_stub "Category:Command Group: Diagnostic")[Event Handlers](offline_stub "Category:Command Group: Event Handlers")

### Syntax

Syntax:
:   diag_allMissionEventHandlers

Return Value:
:   [Array](Array "Array") - in format ["EH1name", EH1count, "EH2name", EH2count, ...]

### Examples

Example 1:
:   diag_allMissionEventHandlers;
    /*
    returns:
    [
    "Ended",0,
    "SelectedActionPerformed",0,
    "SelectedRotorLibActionPerformed",0,
    "SelectedActionChanged",0,
    "SelectedRotorLibActionChanged",0,
    "ControlsShifted",0,
    "Draw3D",1,
    "Loaded",0,
    "HandleDisconnect",0,
    "EntityRespawned",0,
    "EntityKilled",0,
    "MapSingleClick",0,
    "HCGroupSelectionChanged",0,
    "CommandModeChanged",0,
    "PlayerConnected",0,
    "PlayerDisconnected",0,
    "TeamSwitch",0,
    "GroupIconClick",0,
    "GroupIconOverEnter",0,
    "GroupIconOverLeave",0,
    "EachFrame",0,
    "PreloadStarted",0,
    "PreloadFinished",0,
    "Map",0,
    "PlayerViewChanged",0,
    "BuildingChanged",0,
    "MPEnded",0,
    "HandleAccTime",0,
    "ExtensionCallback",0
    ]
    */

### Additional Information

See also:
:   [addMissionEventHandler](addMissionEventHandler "addMissionEventHandler") [Arma 3: Mission Event Handlers](Arma_3__Mission_Event_Handlers "Arma 3: Mission Event Handlers")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=diag_allMissionEventHandlers&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=diag_allMissionEventHandlers&oldid=363556>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 2.00](offline_stub "Category:Introduced with Arma 3 version 2.00")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Diagnostic](offline_stub "Category:Command Group: Diagnostic")
* [Command Group: Event Handlers](offline_stub "Category:Command Group: Event Handlers")
* [Scripting Commands: Local Effect](offline_stub "Category:Scripting Commands: Local Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")