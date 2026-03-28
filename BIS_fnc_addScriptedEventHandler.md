From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")

Hover & click on the images for description

### Description

Description:
:   Adds a Scripted Event Handler and returns its ID. Additionally, the "ScriptedEventHandlerAdded" Scripted EH is called. For the full list of all available Scripted EHs see [Arma 3: Scripted Event Handlers](Arma_3__Scripted_Event_Handlers "Arma 3: Scripted Event Handlers").

Execution:
:   [call](call "call")

Groups:
:   [Event Handlers](offline_stub "Category:Function Group: Event Handlers")

### Syntax

Syntax:
:   [namespace, name, code] call BIS_fnc_addScriptedEventHandler

Parameters:
:   namespace: [Namespace](Namespace "Namespace"), [Object](Object "Object"), [Group](Group "Group"), [Location](Location "Location"), [Boolean](Boolean "Boolean"), [Control](Control "Control") or [Display](Display "Display") - namespace in which the EH is stored
:   name: [String](String "String") - event name
:   code: [Code](Code "Code") or [String](String "String") - the code that is executed when the EH fires. The magic variable [_thisScriptedEventHandler](Magic_Variables#thisScriptedEventHandler "Magic Variables") can be used to access the event handler ID within the code.

Return Value:
:   [Number](Number "Number") - the ID of the new Event Handler

### Examples

Example 1:
:   [<missionNamespace>, "event", { <hint> "Hello World" }] <call> BIS_fnc_addScriptedEventHandler;

Example 2:
:   [<true>, "event", { <hint> "Hello World" }] <call> BIS_fnc_addScriptedEventHandler;

    Boolean will default to [missionNamespace](missionNamespace "missionNamespace").

### Additional Information

See also:
:   [BIS_fnc_callScriptedEventHandler](BIS_fnc_callScriptedEventHandler "BIS fnc callScriptedEventHandler") [BIS_fnc_removeScriptedEventHandler](BIS_fnc_removeScriptedEventHandler "BIS fnc removeScriptedEventHandler") [BIS_fnc_removeAllScriptedEventHandlers](BIS_fnc_removeAllScriptedEventHandlers "BIS fnc removeAllScriptedEventHandlers")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_addScriptedEventHandler&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_addScriptedEventHandler&oldid=349191>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Event Handlers](offline_stub "Category:Function Group: Event Handlers")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")