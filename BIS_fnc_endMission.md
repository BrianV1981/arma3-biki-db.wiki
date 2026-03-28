From Bohemia Interactive Community

![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/24px-tkoh_logo_small.png) Take On Helicopters

![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/24px-Arma_3_logo_black.png) Arma 3

[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")

[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Ends mission with the specified ending. Always ends with a 4 seconds black out effect.

    ⓘ

    *nextMission* and *endingId* parameters are assembled together to define which ending is called, in format nextMission_endType.

Execution:
:   [call](call "call")

Groups:
:   [Missions](offline_stub "Category:Function Group: Missions")

### Syntax

Syntax:
:   [nextMission, endingId, displayText, isSuccess, code] call BIS_fnc_endMission

Parameters:
:   nextMission: [String](String "String") - (Optional, default [worldName](worldName "worldName"))
:   endingId: [Number](Number "Number") - (Optional, default 1)
:   displayText: [String](String "String") - (Optional, default "") text displayed on black out
:   isSuccess: [Boolean](Boolean "Boolean") - (Optional, default [true](true "true")) [true](true "true") to [endMission](endMission "endMission"), [false](false "false") to [failMission](failMission "failMission")
:   successCode: [Code](Code "Code") - code executed right before mission ends, only if *isSuccess* is set to [true](true "true")

Return Value:
:   [Boolean](Boolean "Boolean")

### Examples

Example 1:
:   ["mission2", 1, "You won"] <call> BIS_fnc_endMission; // endMission "mission2_1"

Example 2:
:   ["mission2", 1, "You lose", <false>] <call> BIS_fnc_endMission; // failMission "mission2_1"

### Additional Information

See also:
:   [Debriefing](Debriefing "Debriefing") [endMission](endMission "endMission") [failMission](failMission "failMission")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_endMission&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Ends mission with a signature shot or a fade effect, marks it finished for Steam and activates a key in format <activateKey> <format> ["BIS_%1.%2_done", <missionName>, <worldName>];.

    ⚠

    This function should always be used instead of the simple [endMission](endMission "endMission")/[failMission](failMission "failMission") commands or trigger endings; otherwise, singleplayer scenarios will not properly be marked as played/finished in the game and on Steam!

Execution:
:   [call](call "call")

Groups:
:   [Missions](offline_stub "Category:Function Group: Missions")

### Syntax

Syntax:
:   [endName, isVictory, fadeType, playMusic, cancelTasks] call BIS_fnc_endMission

Parameters:
:   endName (Optional, default "end1"):

    * [String](String "String") - end type from <configFile> [>>](config_greater_greater_name) "CfgDebriefing". Same as with [endMission](endMission "endMission") and [failMission](failMission "failMission")
    * [Array](Array "Array") - in format [endName, ID], will be composed to "endName_ID" string
:   isVictory: [Boolean](Boolean "Boolean") - (Optional, default [true](true "true")) [true](true "true") for successful end, false for failed end
:   fadeType: [Boolean](Boolean "Boolean") or [Number](Number "Number") - (Optional, default [true](true "true")) true for signature [closing shot](Debriefing "Debriefing"). When number, simple fade to black of given duration is used
:   playMusic: [Boolean](Boolean "Boolean") - (Optional, default [true](true "true")) [false](false "false") to disable automatic music during [closing shot](Debriefing "Debriefing")
:   cancelTasks: [Boolean](Boolean "Boolean") - (Optional, default [false](false "false")) [true](true "true") to cancel all pending tasks

Return Value:
:   [Boolean](Boolean "Boolean")

### Examples

Example 1:
:   "end1" <call> BIS_fnc_endMission;

Example 2:
:   ["epicFail", <false>, 2] <call> BIS_fnc_endMission;

### Additional Information

See also:
:   [BIS_fnc_endMissionServer](BIS_fnc_endMissionServer "BIS fnc endMissionServer") [Debriefing](Debriefing "Debriefing") [endMission](endMission "endMission") [markAsFinishedOnSteam](markAsFinishedOnSteam "markAsFinishedOnSteam")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_endMission&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[R3vo](offline_stub "User:R3vo") - [c](offline_stub "Special:Contributions/R3vo")
:   Posted on Mar 21, 2016 - 11:12 (UTC)
:   To end a multiplayer mission one can use ["end1", <true>] <remoteExecCall> ["BIS_fnc_endMission"]; - see also [BIS_fnc_endMissionServer](BIS_fnc_endMissionServer "BIS fnc endMissionServer").

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_endMission&oldid=341330>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Take On Helicopters version 1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")
* [Take On Helicopters: New Functions](offline_stub "Category:Take On Helicopters: New Functions")
* [Take On Helicopters: Functions](offline_stub "Category:Take On Helicopters: Functions")
* [Function Group: Missions](offline_stub "Category:Function Group: Missions")
* [Functions: Local Effect](offline_stub "Category:Functions: Local Effect")
* [Introduced with Arma 3 version 0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")