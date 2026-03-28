From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Make a speaker say a message.

Execution:
:   [call](call "call")

Groups:
:   [Sound](offline_stub "Category:Function Group: Sound")

### Syntax

Syntax:
:   [speaker, message, channel] call BIS_fnc_sayMessage

Parameters:
:   speaker: [Object](Object "Object") or [Side](Side "Side")
:   message: [String](String "String") - must be defined in either [CfgSounds](Description.ext#CfgSounds "Description.ext") or [CfgRadio](Description.ext#CfgRadio "Description.ext")
:   channel: [String](String "String") or [Number](Number "Number") - (Optional, default "side") can be "say3D", "direct", "group", "vehicle", "side", "command", "global", or custom channel ID

Return Value:
:   [Boolean](Boolean "Boolean") - [true](true "true") when done

### Examples

Example 1:
:   [<leader> <player>, "to_c01_m01_brief_001_br_briefing_a_CENTAUR_0", "say3D"] <call> BIS_fnc_sayMessage;

### Additional Information

See also:
:   [say](say "say") [say3D](say3D "say3D") [directSay](directSay "directSay") [groupRadio](groupRadio "groupRadio") [vehicleRadio](vehicleRadio "vehicleRadio") [sideRadio](sideRadio "sideRadio") [commandRadio](commandRadio "commandRadio") [globalRadio](globalRadio "globalRadio") [customRadio](customRadio "customRadio")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_sayMessage&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_sayMessage&oldid=328363>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Sound](offline_stub "Category:Function Group: Sound")
* [Functions: Local Effect](offline_stub "Category:Functions: Local Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")