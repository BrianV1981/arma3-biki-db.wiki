From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.78") [1.78](offline_stub "Category:Introduced with Arma 3 version 1.78")

Hover & click on the images for description

### Description

Description:
:   Function that executes code when a key has been held down for a long enough time - "Hold X to Advance" text is displayed when any key is pressed.  
    All other keys (but `Esc`) are deactivated until the conditions are met - only mouse controls work (character rotation and fire).

Execution:
:   **[spawn](spawn "spawn")**

Groups:
:   [Interaction](offline_stub "Category:Function Group: Interaction")

### Syntax

Syntax:
:   [display, key, time, code, control] call BIS_fnc_holdKey

Parameters:
:   display: [Display](Display "Display") - (Optional, default <findDisplay> 12 for map display) display the event is attached to. By default it is the map display
:   key: [Number](Number "Number") - (Optional, default 57 for `Space`) what key to press - see [DIK KeyCodes](DIK_KeyCodes "DIK KeyCodes")
:   time: [Number](Number "Number") - (Optional, default 3) how long the key has to be held down in seconds
:   code: [Code](Code "Code") - (Optional, default {}) [scheduled](Scheduler#Scheduled_Environment "Scheduler") code to be executed when key is held down for long enough
:   control: [Control](Control "Control") - (Optional, default [controlNull](controlNull "controlNull")) text control to be used in place of the default "Press X to skip" control.

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   [<findDisplay> 46, 36, 5, { <hint> "Key 'J' pressed for 5 seconds" }] <spawn> BIS_fnc_holdKey; // action is added to the mission display

### Additional Information

See also:
:   [BIS_fnc_holdActionAdd](BIS_fnc_holdActionAdd "BIS fnc holdActionAdd") [addAction](addAction "addAction") [BIS_fnc_keyHold](BIS_fnc_keyHold "BIS fnc keyHold")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_holdKey&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_holdKey&oldid=341505>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.78](offline_stub "Category:Introduced with Arma 3 version 1.78")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Interaction](offline_stub "Category:Function Group: Interaction")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")