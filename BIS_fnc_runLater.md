From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.16") [1.16](offline_stub "Category:Introduced with Arma 3 version 1.16")

Hover & click on the images for description

### Description

Description:
:   Stack code/function that should be run later, after some time/frames or/and custom condition. Internally calls [BIS_fnc_loop](BIS_fnc_loop "BIS fnc loop").

Execution:
:   [call](call "call")

Groups:
:   [Program Flow](offline_stub "Category:Function Group: Program Flow")

### Syntax

Syntax:
:   [id, code, timer, timerType, condition] call BIS_fnc_runLater

Parameters:
:   id: [String](String "String") - unique Id
:   code: [Code](Code "Code") or [String](String "String") - code/function that is executed later
:   timer: [Number](Number "Number") - the timer value (can be in seconds or frames)
:   timerType: [String](String "String") - can be "seconds" or "frames"
:   condition: [Code](Code "Code") - the custom condition, code is only executed if timer is validated and condition is met

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   // Hints current game time in the next frame after 5 seconds have passed
    ["uniqueId", { <hint> <str> <time>; }, 5] <call> BIS_fnc_runLater;

Example 2:
:   // Hints current game time in the next frame after 120 frames have passed
    ["uniqueId", { <hint> <str> <time>; }, 120, "frames"] <call> BIS_fnc_runLater;

Example 3:
:   // Hints current game time in the next frame after BIS_variable is assigned
    ["uniqueId", { <hint> <str> <time>; }, <nil>, <nil>, { [!](__a)<isNil> { BIS_variable } }] <call> BIS_fnc_runLater;

Example 4:
:   // Hints current game time in the next frame after 5 seconds have passed and BIS_variable is assigned
    ["uniqueId", { <hint> <str> <time>; }, 5, "seconds", { [!](__a)<isNil> { BIS_variable } }] <call> BIS_fnc_runLater;

Example 5:
:   // Hints current game time in the next frame
    ["uniqueId", { <hint> <str> <time>; }] <call> BIS_fnc_runLater;

### Additional Information

See also:
:   [BIS_fnc_CPWaitUntil](BIS_fnc_CPWaitUntil "BIS fnc CPWaitUntil") [waitUntil](waitUntil "waitUntil") [BIS_fnc_loop](BIS_fnc_loop "BIS fnc loop")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_runLater&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_runLater&oldid=349313>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.16](offline_stub "Category:Introduced with Arma 3 version 1.16")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Program Flow](offline_stub "Category:Function Group: Program Flow")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")