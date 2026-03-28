From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.16") [1.16](offline_stub "Category:Introduced with Arma 3 version 1.16")

Hover & click on the images for description

### Description

Description:
:   Loop stacked code/function with timing and conditional control. Code and conditions are executed in [non-scheduled environment](Scheduler#Unscheduled_Environment "Scheduler").

Execution:
:   [call](call "call")

Groups:
:   [Program Flow](offline_stub "Category:Function Group: Program Flow")

### Syntax

Syntax:
:   [action, parameters] call BIS_fnc_loop

Parameters:
:   action: [String](String "String") - can be one of:

    * "initialize" - Initializes game loop (not required as internal AUTO_INITIALIZE variable is set to true)
    * "terminate" - Terminates game loop (required as internal AUTO_TERMINATE variable is *not* set to true)
    * "itemAdd" - Adds an item to loop
    * "itemRemove" - Remove item from loop with id "uniqueId"
    * *"onEachFrame" - internally used by "initialize"*
    * *"itemExecute" - internally used by "onEachFrame"*
:   parameters: [Array](Array "Array") - used with "itemAdd" and "itemRemove" *action* ("itemRemove" only takes id):

    * id: [String](String "String") - loop unique id
    * code: [Code](Code "Code") or [String](String "String") - code to be executed
    * timer: [Number](Number "Number") - (Optional, default 0) delay between executions
    * timerType: [String](String "String") - (Optional, default "seconds") can be "seconds" or "frames"
    * conditionStart: [Code](Code "Code") - (Optional, default { <true> }) will *wait* until the condition is met to start the code
    * conditionEnd: [Code](Code "Code") - (Optional, default { <false> }) stops the loop as soon as the ending condition is met (after the end of *code*)
    * executeOnce: [Boolean](Boolean "Boolean") - (Optional, default [false](false "false"))

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   // hints time every five seconds
    ["itemAdd", ["uniqueId", { <hint> <str> <time>; }, 5]] <call> BIS_fnc_loop;

Example 2:
:   // removes stacked loop with id of uniqueId
    ["itemRemove", ["uniqueId"]] <call> BIS_fnc_loop;

Example 3:
:   // hints time every frame after BIS_variable is assigned
    ["itemAdd", ["uniqueId", { <hint> <str> <time>; }, <nil>, <nil>, { [!](__a)<isNil> { BIS_variable } }]] <call> BIS_fnc_loop;

Example 4:
:   // hints time every five seconds after BIS_variable is assigned
    ["itemAdd", ["uniqueId", { <hint> <str> <time>; }, 5, "seconds", { [!](__a)<isNil> { BIS_variable } }]] <call> BIS_fnc_loop;

Example 5:
:   // hints time every frame
    ["itemAdd", ["uniqueId", { <hint> <str> <time>; }]] <call> BIS_fnc_loop;

Example 6:
:   // remove item from loop with id "uniqueId"
    ["itemRemove", ["uniqueId"]] <call> BIS_fnc_loop;

### Additional Information

See also:
:   [for](for "for") [forEach](forEach "forEach") [while](while "while")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_loop&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_loop&oldid=328958>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.16](offline_stub "Category:Introduced with Arma 3 version 1.16")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Program Flow](offline_stub "Category:Function Group: Program Flow")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")