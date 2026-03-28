From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.62") [1.62](offline_stub "Category:Introduced with Arma 3 version 1.62")

[SEServer](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Sets skill for an entire AI side. The skill will be calculated using a lerp function. Function will take player as multiplier.

Execution:
:   [call](call "call")

Groups:
:   [Campaign](offline_stub "Category:Function Group: Campaign")

### Syntax

Syntax:
:   [side,skillMin,skillAimMin,skillMax,skillAimMax] call BIS_fnc_EXP_camp_setSkill

Parameters:
:   side: [Side](Side "Side") - side of which AI skill should be changed
:   skillMin: [Number](Number "Number") - (Optional, default 0.5) minimal general skill
:   skillAimMin: [Number](Number "Number") - (Optional, default 0.3) minimal aiming skill
:   skillMax: [Number](Number "Number") - (Optional, default 0.8) maximal general skill
:   skillAimMax: [Number](Number "Number") - (Optional, default 0.5) maximal aiming skill

Return Value:
:   *[Return value needed](offline_stub "Category:Maintenance/RV/Return value needed")*

### Examples

Example 1:
:   [WEST,0.1,0.2,0.7,0.6] <call> BIS_fnc_EXP_camp_setSkill;

### Additional Information

See also:
:   [Arma 3: AI Skill](Arma_3__AI_Skill "Arma 3: AI Skill") [setSkill](setSkill "setSkill") [skillFinal](skillFinal "skillFinal") [BIS_fnc_EXP_camp_dynamicAISkill](BIS_fnc_EXP_camp_dynamicAISkill "BIS fnc EXP camp dynamicAISkill")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_EXP_camp_setSkill&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_EXP_camp_setSkill&oldid=364258>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.62](offline_stub "Category:Introduced with Arma 3 version 1.62")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Campaign](offline_stub "Category:Function Group: Campaign")
* [Functions: Server Execution](offline_stub "Category:Functions: Server Execution")

Hidden categories:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")
* [Maintenance/RV/Return value needed](offline_stub "Category:Maintenance/RV/Return value needed")