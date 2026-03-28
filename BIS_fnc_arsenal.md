From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.24") [1.24](offline_stub "Category:Introduced with Arma 3 version 1.24")

Hover & click on the images for description

### Description

Description:
:   Function used for the [Virtual Arsenal](Arma_3__Arsenal "Arma 3: Arsenal"). The function features four different modes, each mode comes with its own parameters.

    ⓘ

    If Arsenal is launched within the first second from the mission start, the unit loadout will be randomised.

Execution:
:   [call](call "call")

Groups:
:   [Inventory](offline_stub "Category:Function Group: Inventory")

### Syntax

Syntax:
:   [mode, params] call BIS_fnc_arsenal

Parameters:
:   mode: [String](String "String") - mode, can be one of:

    * "Open" - opens the [Arsenal](Arsenal "Arsenal")
    * "Preload" - preloads item configs, without preloading the configs are parsed the first time it is opened
    * "AmmoboxInit" - adds a virtual ammobox. Action to access the [Arsenal](Arsenal "Arsenal") will be added automatically to all clients
    * "AmmoboxExit" - remove virtual ammobox
:   params: [Anything](Anything "Anything") - mode parameters:

    * **"Open"**: [full, cargo, center]
      + full: [Boolean](Boolean "Boolean") - (Optional, default [false](false "false")) [true](true "true") to open full [Arsenal](Arsenal "Arsenal") with all items available
      + cargo: Object to use as the cargo carrier (cargo is added with the [BIS_fnc_addVirtualItemCargo](BIS_fnc_addVirtualItemCargo "BIS fnc addVirtualItemCargo") functions)
      + center: Object whose arsenal will be modified
    * **"Preload"**: no parameters
    * **"AmmoboxInit"**: [ammobox, allItems, condition]
      + ammobox: [Object](Object "Object") - Object which should get a virtual ammobox
      + allItems: [Boolean](Boolean "Boolean") - (Optional, default [false](false "false")) [true](true "true") to make all items available
      + condition: [Code](Code "Code") - (Optional, default { <true> }) condition for the [Arsenal](Arsenal "Arsenal") to be accessible. Available arguments are the same as in [addAction](addAction "addAction")'s *condition* parameter:
        - _target: [Object](Object "Object") - object to which the action is attached or, if the object is a unit inside of vehicle, the vehicle
        - _this: [Object](Object "Object") - caller person to whom the action is shown (or not depending on *condition*)
        - _originalTarget: [Object](Object "Object") - original object to which the action is attached, regardless if the object/unit is in a vehicle or not
    * **"AmmoboxExit"**: [ammobox]
      + ammobox: [Object](Object "Object") - the object to which the [Arsenal](Arma_3__Arsenal "Arma 3: Arsenal") was added

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   Opens [Arsenal](Arma_3__Arsenal "Arma 3: Arsenal") with all items:

    ["Open", [<true>]] <call> BIS_fnc_arsenal;

Example 2:
:   Preloads [Arsenal](Arma_3__Arsenal "Arma 3: Arsenal")'s config:

    ["Preload"] <call> BIS_fnc_arsenal;

Example 3:
:   Adds full [Arsenal](Arsenal "Arsenal") to the [player](player "player") object and makes the [action](addAction "addAction") available when the player is closer than 10 meters from ammoBox:

    ["AmmoboxInit", [ammoBox, <true>, { [_this](Magic_Variables#this) <distance> _target [<](a_less_b) 10 }]] <call> BIS_fnc_arsenal;

Example 4:
:   Removes Arsenal from player object:

    ["AmmoboxExit", <player>] <call> BIS_fnc_arsenal;

### Additional Information

See also:
:   [Arma 3: Arsenal](Arma_3__Arsenal "Arma 3: Arsenal") [BIS_fnc_garage](BIS_fnc_garage "BIS fnc garage")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_arsenal&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_arsenal&oldid=364490>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.24](offline_stub "Category:Introduced with Arma 3 version 1.24")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Inventory](offline_stub "Category:Function Group: Inventory")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")