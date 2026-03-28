From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.62") [1.62](offline_stub "Category:Introduced with Arma 3 version 1.62")

Hover & click on the images for description

### Description

Description:
:   Get complete data needed for simple object creation.

Execution:
:   [call](call "call")

Groups:
:   [Object Manipulation](offline_stub "Category:Function Group: Object Manipulation")

### Syntax

Syntax:
:   [classname] call BIS_fnc_simpleObjectData

Parameters:
:   classname: [Object](Object "Object") or [String](String "String"):

    * [Object](Object "Object") - existing object or simple object that will be scanned; if it is a simple object '_reversed' attribute cannot be retrieved
    * [String](String "String") - Can be either:
      + Classname of the object; data are retrieved from the config definition.
      + Path to the p3d; verifies and fixes model path format and returns it in an array (index 1).  
        It has very limited functionality in this mode as no data can actually be retrieved from model path.

Return Value:
:   [Array](Array "Array") in format [class, model, reversed, verticalOffset, animationAdjustments, selectionsToHide, verticalOffsetWorld, textures, randomizeAnims, randomizeTexs]:

    * class: [String](String "String") - (Default "") class name from CfgVehicles
    * model: [String](String "String") - (Default "") path to the vehicle p3d mode
    * reversed: [Number](Number "Number") - (Default 0) reverse value, to fix orientation. 0: no change, 1: reverse
    * verticalOffset: [Array](Array "Array") - (Default 0) vertical offset
    * animationAdjustments: [Array](Array "Array") - (Default []) animation to animate, every element has this format: [_animationName:string, _animationState:scalar]
    * hiddenSelections: [Array](Array "Array") - (Default []) all listed selection will be hidden
    * verticalOffsetWorld: [Number](Number "Number") - vertical offset in World coordinates; similar to [ASL](offline_stub "ASL (page does not exist)") but refers to object at [0, 0, 0], not its land contacts
    * textures: [Array](Array "Array") - textures currently applied to the object
    * randomizeAnims: [Boolean](Boolean "Boolean") - (Default false) true if vehicle supports randomization through animations
    * randomizeTexs: [Boolean](Boolean "Boolean") - (Default false) true if vehicle supports randomization of textures

    ⓘ

    Return values can directly be used with [BIS_fnc_adjustSimpleObject](BIS_fnc_adjustSimpleObject "BIS fnc adjustSimpleObject").

### Examples

Example 1:
:   ["B_Boat_Armed_01_minigun_F"] <call> BIS_fnc_simpleObjectData;
    /*
    [
    "B_Boat_Armed_01_minigun_F",
    "A3\Boat_F\Boat_Armed_01\Boat_Armed_01_minigun_F.p3d",
    1,
    3.323,
    [
    ["damagehide", 0],
    ["turret_shake", 0],
    ["turret_shake_aside", 0],
    ["magazine_hide", 0],
    ["mainturret", 0],
    ["damagehideotocvez", 0],
    ["maingun", 0.09],
    ["damagehideotochlaven", 0],
    ["rearturret", -3.16],
    ["reargun", 0.09],
    ["muzzleflash", 0],
    ["zaslehrot", 79],
    ["zasleh2rot", 600],
    ["fuel", 1],
    ["mph", 0],
    ["rpm", 0],
    ["amps_random", 0],
    ["oil_random", 0],
    ["trim_random", 0],
    ["tmp_random", 0],
    ["volt_random", 0],
    ["drivingwheel", 0],
    ["ammobelt_hide", 0],
    ["bullet001_2_hide", 0.33],
    ["bullet002_2_hide", 0.33],
    ["bullet003_2_hide", 0.33],
    ["bullet004_2_hide", 0.33],
    ["bullet005_2_hide", 0.33],
    ["bullet006_2_hide", 0.33],
    ["positionlights", 0],
    ["gun_revolving", 0.33],
    ["muzzleflash2", 0],
    ["reargunner", 0.09]
    ],
    ["zasleh", "p svetlo", "zadni svetlo", "brzdove svetlo", "clan", "podsvit pristroju", "poskozeni"],
    -0.148,
    [
    "\A3\boat_f\Boat_Armed_01\data\Boat_Armed_01_ext_co.paa",
    "\A3\boat_f\Boat_Armed_01\data\Boat_Armed_01_int_co.paa",
    "\A3\boat_f\Boat_Armed_01\data\Boat_Armed_01_crows_blufor_co.paa"
    ],
    false,
    false
    ]
    */

Example 2:
:   [BIS_boat] <call> BIS_fnc_simpleObjectData;

### Additional Information

See also:
:   [createSimpleObject](createSimpleObject "createSimpleObject") [BIS_fnc_adjustSimpleObject](BIS_fnc_adjustSimpleObject "BIS fnc adjustSimpleObject") [BIS_fnc_createSimpleObject](BIS_fnc_createSimpleObject "BIS fnc createSimpleObject")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_simpleObjectData&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_simpleObjectData&oldid=348543>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.62](offline_stub "Category:Introduced with Arma 3 version 1.62")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Object Manipulation](offline_stub "Category:Function Group: Object Manipulation")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")