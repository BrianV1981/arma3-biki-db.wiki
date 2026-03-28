From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Removes mission event handler added by [addMissionEventHandler](addMissionEventHandler "addMissionEventHandler").

Groups:
:   [Event Handlers](offline_stub "Category:Command Group: Event Handlers")

### Syntax

Syntax:
:   removeMissionEventHandler [type, index]

Parameters:
:   type: [String](String "String")
:   index: [Number](Number "Number") - index is returned by addMissionEventHandler.

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   <private> _eventHandlerId [=](a___b) <addMissionEventHandler> ["Ended", { <diag_log> "mission complete"; }];
    // ...
    removeMissionEventHandler ["Ended", _eventHandlerId];

Example 2:
:   <for> "_i" <from> 0 <to> 4 <do> {
    <missionNamespace> <setVariable> [<format> ["handler%1",_i], <addMissionEventHandler> ["Loaded","hint ""_i"";"]];
    };
    removeMissionEventHandler ["Loaded", handler2]; // Remove the third index under type "Loaded"

Example 3:
:   <addMissionEventHandler> ["entityKilled",{<hint> "First kill!"; removeMissionEventHandler ["entityKilled", [_thisEventHandler](Magic_Variables#thisEventHandler)]; }];

### Additional Information

See also:
:   [addMissionEventHandler](addMissionEventHandler "addMissionEventHandler") [removeAllMissionEventHandlers](removeAllMissionEventHandlers "removeAllMissionEventHandlers")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=removeMissionEventHandler&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

:   Posted on 2015-08-06 - 22:02 (UTC)

[SilentSpike](offline_stub "User:SilentSpike")
:   As of Arma 3 version 1.38 you can safely remove mission event handlers without worrying about decrementing higher indices.  
    **EDIT:** this command used to decrement other EH ids above the deleted one (e.g EH 0,1,2,3, delete EH 1, EH would be 0,1,2 now and not 0,2,3) - [Lou Montana](offline_stub "User:Lou Montana") ([talk](User_talk_Lou_Montana "User talk:Lou Montana")) 19:29, 25 June 2020 (CEST)

Retrieved from "<https://community.bistudio.com/wiki?title=removeMissionEventHandler&oldid=369303>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Event Handlers](offline_stub "Category:Command Group: Event Handlers")
* [Scripting Commands: Local Effect](offline_stub "Category:Scripting Commands: Local Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")