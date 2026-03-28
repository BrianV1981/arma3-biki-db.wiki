From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")

[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Easily carry out complex fading. Default values will be used if parameters are not defined or set to nil.

Execution:
:   **[spawn](spawn "spawn")**

Groups:
:   [GUI](offline_stub "Category:Function Group: GUI")

### Syntax

Syntax:
:   [fadeInOrOut, blackOrWhite, duration, blur, music, ending, success] spawn BIS_fnc_fadeEffect

Parameters:
:   fadeInOrOut: [Number](Number "Number") - (Optional, default 1) 0 to fade out, 1 to fade in
:   fadeColor: [String](String "String") - (Optional, default "BLACK") **case-sensitive** can be "BLACK" or "WHITE"
:   duration: [Number](Number "Number") - (Optional, default 3) fade duration in seconds
:   blur: [Number](Number "Number") - (Optional, default 0) 0 to not blur, 1 to blur (blur-in for fade-in, blur-out for fade-out)
:   music: [String](String "String") - (Optional, default "") **only for fade-out** music class name defined in [CfgMusic](Description.ext#CfgMusic "Description.ext")
:   ending: [String](String "String") - (Optional, default "") "" to not end the mission, else a value compatible with [endMission](endMission "endMission") or [failMission](failMission "failMission"). **Will end mission only for the local player**
:   success: [Number](Number "Number") - (Optional, default 1) **if *ending* != ""** 1 to end mission with success, 0 to fail mission

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   [1, "WHITE", 5, 1] <spawn> BIS_fnc_fadeEffect;

### Additional Information

See also:
:   [endMission](endMission "endMission") [failMission](failMission "failMission") [BIS_fnc_endMission](BIS_fnc_endMission "BIS fnc endMission") [BIS_fnc_endMissionServer](BIS_fnc_endMissionServer "BIS fnc endMissionServer") [titleCut](titleCut "titleCut")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_fadeEffect&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_fadeEffect&oldid=324311>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: GUI](offline_stub "Category:Function Group: GUI")
* [Functions: Local Effect](offline_stub "Category:Functions: Local Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")