From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")

Hover & click on the images for description

### Description

Description:
:   Fill an **AAR** (After Action Review) display with data and Event Handlers.  

    ⚠

    [BIS_fnc_diagAARrecord](BIS_fnc_diagAARrecord "BIS fnc diagAARrecord") **must** have been previously executed to have data to display.

Execution:
:   [call](call "call")

Groups:
:   [Diagnostic](offline_stub "Category:Function Group: Diagnostic")

### Syntax

Syntax:
:   [mode, arguments] call BIS_fnc_diagAAR

Parameters:
:   mode: [String](String "String") - can be one of:

    * "Init" - Fill display with AAR data
    * "Init_List" - *internal function usage*
    * "Display_keydown" - *internal function usage*
    * "Timeline_sliderposchanged" - *internal function usage*
    * "ListMissions_lbselchanged" - *internal function usage*
    * "ListSessions_lbselchanged" - *internal function usage*
    * "draw" - *internal function usage*
:   arguments:

    * "Init" arguments: [display]: [Display](Display "Display")
    * "Init_List" arguments: [display]: [Display](Display "Display")
    * "Display_keydown" arguments: see [onKeyDown](User_Interface_Event_Handlers#onKeyDown "User Interface Event Handlers") event
    * "Timeline_sliderposchanged" arguments: see [onSliderPosChanged](User_Interface_Event_Handlers#onSliderPosChanged "User Interface Event Handlers") event
    * "ListMissions_lbselchanged" arguments: see [onLBSelChanged](User_Interface_Event_Handlers#onLbSelChanged "User Interface Event Handlers") event
    * "ListSessions_lbselchanged" arguments: see [onLBSelChanged](User_Interface_Event_Handlers#onLbSelChanged "User Interface Event Handlers") event
    * "draw" arguments: see [onDraw](User_Interface_Event_Handlers#onDraw "User Interface Event Handlers") event

Return Value:
:   [Script Handle](Script_Handle "Script Handle")

### Examples

Example 1:
:   ["Init", [_anAARDisplay]] <call> BIS_fnc_diagAAR;

### Additional Information

See also:
:   [BIS_fnc_diagAARrecord](BIS_fnc_diagAARrecord "BIS fnc diagAARrecord")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_diagAAR&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_diagAAR&oldid=329963>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Diagnostic](offline_stub "Category:Function Group: Diagnostic")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")