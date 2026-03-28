From Bohemia Interactive Community

[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Changes the default cursor that appears when interacting with a map control to a custom one. Use an empty string to restore the default cursor.

    ⚠

    Before Arma 3, if the specified cursor does not exist the default is used and no error is produced.  
    In Arma 3, this would result in the following error: "No entry 'bin\config.bin/CfgWrapperUI/Cursors'".

    The cursor is the name of a config entry from *CfgWrapperUI / Cursors*. This command has the following specifics:

    * When used on the Main Map (<findDisplay> 12 <displayCtrl> 51), it is possible to override multiple default cursors. For example, while leaving default "Arrow" intact, it is possible to just override "Scroll" with e.g "Wait" (See [Example 3](#Example_3))
    * When used on a custom map, for example user made Mini Map, there is only one single cursor "" for everything, therefore only this cursor can be overridden (see [Example 4](#Example_4) on how to override it)

    Some possible class names (See [ctrlMapCursor/cursors](ctrlMapCursor_cursors "ctrlMapCursor/cursors") for the whole list):

    * Arrow
    * Track
    * Move
    * Scroll
    * Rotate
    * Track3D
    * Move3D
    * Rotate3D
    * Raise3D
    * Wait
    * HC_move
    * HC_overFriendly
    * HC_overEnemy
    * HC_overMission
    * HC_unsel

Groups:
:   [GUI Control - Map](offline_stub "Category:Command Group: GUI Control - Map")

### Syntax

Syntax:
:   control ctrlMapCursor [defaultCursor, newCursor]

Parameters:
:   control: [Control](Control "Control") - map control
:   defaultCursor: [String](String "String") - cursor class name, **case-sensitive**
:   newCursor: [String](String "String") - cursor class name, **case-sensitive**

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   _map ctrlMapCursor ["Track", "Arrow"];

Example 2:
:   <uiNamespace> <setVariable> ["_map", <findDisplay> 12 <displayCtrl> 51];
    (<uiNamespace> <getVariable> "_map") ctrlMapCursor ["Track", "HC_overFriendly"];

Example 3:
:   <findDisplay> 12 <displayCtrl> 51 ctrlMapCursor ["Scroll", "Wait"];

Example 4:
:   Cycle through all available cursors over custom map:

    0 <spawn>
    {
    <disableSerialization>;
    _map [=](a___b) <findDisplay> 46 <createDisplay> "RscCredits" <ctrlCreate> ["RscMapControl", -1];
    _map <ctrlSetPosition> [0,0,1,1];
    _map <ctrlCommit> 0;
    {
    _map ctrlMapCursor ["", <configName> [_x](Magic_Variables#x)]; //<-- the actual usage
    <hint> <format> ["Current cursor: %1", <configName> [_x](Magic_Variables#x)];
    <sleep> 1;
    }
    <forEach> ("true" <configClasses> (<configFile> [>>](config_greater_greater_name) "CfgWrapperUI" [>>](config_greater_greater_name) "Cursors"));
    };

### Additional Information

See also:
:   [setMousePosition](setMousePosition "setMousePosition") [getMousePosition](getMousePosition "getMousePosition")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=ctrlMapCursor&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Bull A](offline_stub "User:Bull A") - [c](offline_stub "Special:Contributions/Bull A")
:   Posted on Feb 08, 2016 - 22:43 (UTC)
:   When using this command, the cursor will change for the whole display, resulting in visual glitches. Adding the onMouseMoving event handler can help solve this problem:

    _control <ctrlAddEventHandler> ["MouseMoving", {
    <params> [
    ["_mapCtrl",<controlNull>, [<controlNull>]],
    ["_xPos",-1,[0]],
    ["_yPos",-1,[0]],
    ["_mouseIn", <false>, [<true>]]
    ];
    <if> (_mouseIn) <then> {
    // Mouse is in control area
    _mapCtrl ctrlMapCursor ["", "Track"];
    } <else> {
    // Mouse is out of control area, goes back to arrow
    _mapCtrl ctrlMapCursor ["", "Arrow"];
    };
    }];

Retrieved from "<https://community.bistudio.com/wiki?title=ctrlMapCursor&oldid=369056>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 2 version 1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")
* [Arma 2: New Scripting Commands](offline_stub "Category:Arma 2: New Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: GUI Control - Map](offline_stub "Category:Command Group: GUI Control - Map")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")