From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.20") [2.20](offline_stub "Category:Introduced with Arma 3 version 2.20")

Hover & click on the images for description

### Description

Description:
:   Returns UI time elapsed since mission started (in seconds). Unlike [time](time "time") the uiTime does not stop when game is  [paused](isGamePaused "isGamePaused").

Groups:
:   [Time](offline_stub "Category:Command Group: Time")[Mission Information](offline_stub "Category:Command Group: Mission Information")

### Syntax

Syntax:
:   uiTime

Return Value:
:   [Number](Number "Number")

### Examples

Example 1:
:   <private> _future [=](a___b) uiTime [+](_) 30;
    <waitUntil> { uiTime [>=](a_greater__b) _future }; // continue after 30 seconds

### Additional Information

See also:
:   [uiSleep](uiSleep "uiSleep") [time](time "time") [date](date "date") [dayTime](dayTime "dayTime") [serverTime](serverTime "serverTime") [skipTime](skipTime "skipTime") [accTime](accTime "accTime") [dateToNumber](dateToNumber "dateToNumber") [timeMultiplier](timeMultiplier "timeMultiplier") [setTimeMultiplier](setTimeMultiplier "setTimeMultiplier") [missionStart](missionStart "missionStart") [diag_tickTime](diag_tickTime "diag tickTime") [diag_deltaTime](diag_deltaTime "diag deltaTime") [systemTime](systemTime "systemTime") [systemTimeUTC](systemTimeUTC "systemTimeUTC") [BIS_fnc_timeToString](BIS_fnc_timeToString "BIS fnc timeToString")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=uiTime&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=uiTime&oldid=370498>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 2.20](offline_stub "Category:Introduced with Arma 3 version 2.20")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Time](offline_stub "Category:Command Group: Time")
* [Command Group: Mission Information](offline_stub "Category:Command Group: Mission Information")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")