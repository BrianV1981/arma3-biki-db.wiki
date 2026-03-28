From Bohemia Interactive Community

(Redirected from [BIS fnc Destroyer01OperateHangarDoors](index "BIS fnc Destroyer01OperateHangarDoors"))

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.84") [1.84](offline_stub "Category:Introduced with Arma 3 version 1.84")

Hover & click on the images for description

### Description

Description:
:   This function is designed to handle animations of ship hangar doors from vehicle user action (see [Examples](#Examples)).
    It calls [BIS_fnc_destroyer01AnimateHangarDoors](BIS_fnc_destroyer01AnimateHangarDoors "BIS fnc destroyer01AnimateHangarDoors").

    ⚠

    Object (ship) must have all animations correctly defined and user actions configured.

Execution:
:   [call](call "call")

Groups:
:   [Destroyer](offline_stub "Category:Function Group: Destroyer")

### Syntax

Syntax:
:   [shipPart, doorState] call BIS_fnc_destroyer01OperateHangarDoors

Parameters:
:   shipPart: [Object](Object "Object")
:   doorState: [Number](Number "Number") - doors' animation state; 1 to open, 0 to close

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   [[this](Magic_Variables#this_2), 1] <call> BIS_fnc_destroyer01OperateHangarDoors; // to open doors
    [[this](Magic_Variables#this_2), 0] <call> BIS_fnc_destroyer01OperateHangarDoors; // to close doors

    ```
    class OpenHangarDoor_1
    {
    	displayNameDefault		= "<img image='\A3\Ui_f\data\IGUI\Cfg\Actions\open_door_ca.paa' size='2.5' />";
    	displayName 			= "$STR_DN_OUT_O_DOOR";
    	position 				= "pos_Door_Hangar_1_Trigger";
    	priority 				= 0.4;
    	radius 					= 1.5;
    	onlyForPlayer 			= 0;
    	condition 				= "(((nearestObjects [this, ['Land_Destroyer_01_hull_04_F'], 50, false]) select 0) animationPhase 'Door_Hangar_1_1_open') < 0.1;";
    	statement 				= "[this, 1] call BIS_fnc_destroyer01OperateHangarDoors;";
    };

    class CloseHangarDoor_1 : OpenHangarDoor_1
    {
    	displayName 			= "$STR_DN_OUT_C_DOOR";
    	position 				= "pos_Door_Hangar_1_Trigger";
    	condition 				= "(((nearestObjects [this, ['Land_Destroyer_01_hull_04_F'], 50, false]) select 0) animationPhase 'Door_Hangar_1_1_open') >= 0.1;";
    	statement 				= "[this, 0] call BIS_fnc_destroyer01OperateHangarDoors;";
    };
    ```

### Additional Information

See also:
:   [BIS_fnc_destroyer01AnimateHangarDoors](BIS_fnc_destroyer01AnimateHangarDoors "BIS fnc destroyer01AnimateHangarDoors")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_destroyer01OperateHangarDoors&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_destroyer01OperateHangarDoors&oldid=364795>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.84](offline_stub "Category:Introduced with Arma 3 version 1.84")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Destroyer](offline_stub "Category:Function Group: Destroyer")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")