From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.58") [1.58](offline_stub "Category:Introduced with Arma 3 version 1.58")

[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Shows notification banner with given text, animated or not, at the top of the screen in the [Eden Editor](offline_stub "Category:Eden Editor").  
    Since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.10") [2.10](offline_stub "Category:Introduced with Arma 3 version 2.10") this function will no longer throw an error outside of [Eden Editor](offline_stub "Category:Eden Editor"). Because Display3DEN (<findDisplay> 313) is not available, it will only play the sound according to the message type.
    The sound is played through the UI channel with [playSoundUI](playSoundUI "playSoundUI").

Execution:
:   [call](call "call")

Groups:
:   [Eden Editor](offline_stub "Category:Function Group: Eden Editor")

### Syntax

Syntax:
:   [text, type, duration, animate] call BIS_fnc_3DENNotification

Parameters:
:   text: [String](String "String") or [Structured Text](Structured_Text "Structured Text") - either text or class from "Cfg3DEN" [>>](config_greater_greater_name) "Notifications"
:   type: [Number](Number "Number") - (Optional, default 0) 0: Notification (Green) 1: Warning (Red)
:   duration: [Number](Number "Number") - (Optional, default 2) duration in seconds (+ 1 sec for each new line)
:   animate: [Boolean](Boolean "Boolean") - (Optional, default [true](true "true")) toggle animation

since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/25px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.10") [2.10](offline_stub "Category:Introduced with Arma 3 version 2.10")
:   volume: [Number](Number "Number") - (Optional, default 1) volume adjustment

Return Value:
:   [Number](Number "Number") - selected Mode

### Examples

Example 1:
:   ["This is an animated notification", 0] <call> BIS_fnc_3DENNotification;

Example 2:
:   ["This is a warning that is not animated", 1, 2, <false>] <call> BIS_fnc_3DENNotification;

Example 3:
:   ["For more information visit <t colorLink='#E69710'><a href='https://community.bistudio.com/wiki/BIS_fnc_3DENNotification'>Community Wiki</a></t>"] <call> BIS_fnc_3DENNotification;

### Additional Information

See also:
:   [Eden Editor](offline_stub "Category:Eden Editor") [BIS_fnc_3DENShowMessage](BIS_fnc_3DENShowMessage "BIS fnc 3DENShowMessage")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_3DENNotification&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_3DENNotification&oldid=352420>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.58](offline_stub "Category:Introduced with Arma 3 version 1.58")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Eden Editor](offline_stub "Category:Function Group: Eden Editor")
* [Functions: Local Effect](offline_stub "Category:Functions: Local Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")