From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.76") [1.76](offline_stub "Category:Introduced with Arma 3 version 1.76")

Hover & click on the images for description

### Description

Description:
:   Returns [true](true "true") if the script originated from some UI control event, for example from "onButtonDown" EH. Exists within parent scope and immediate child scopes.

Groups:
:   [GUI Control](offline_stub "Category:Command Group: GUI Control")[Program Flow](offline_stub "Category:Command Group: Program Flow")

### Syntax

Syntax:
:   isUIContext

Return Value:
:   [Boolean](Boolean "Boolean")

### Examples

Example 1:
:   <if> (isUIContext) <then> { <hint> "UI control event" };

Example 2:
:   _button <ctrlSetEventHandler> ["ButtonDown", "call { diag_log isUIContext }"]; // outputs true

Example 3:
:   _button <ctrlSetEventHandler> ["ButtonDown", "0 spawn { diag_log isUIContext }"]; // outputs false

### Additional Information

See also:
:   [canSuspend](canSuspend "canSuspend") [isRemoteExecuted](isRemoteExecuted "isRemoteExecuted") [isRemoteExecutedJIP](isRemoteExecutedJIP "isRemoteExecutedJIP") [isGamePaused](isGamePaused "isGamePaused") [isGameFocused](isGameFocused "isGameFocused") [serverCommand](serverCommand "serverCommand")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=isUIContext&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=isUIContext&oldid=310464>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.76](offline_stub "Category:Introduced with Arma 3 version 1.76")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: GUI Control](offline_stub "Category:Command Group: GUI Control")
* [Command Group: Program Flow](offline_stub "Category:Command Group: Program Flow")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")