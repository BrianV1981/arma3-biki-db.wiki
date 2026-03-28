From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.02") [2.02](offline_stub "Category:Introduced with Arma 3 version 2.02")

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Scales an [attached object](attachTo "attachTo") or a [Simple Object](Arma_3__Simple_Objects "Arma 3: Simple Objects")'s model - see [Example 3](#Example_3) for various configurations' examples.

Problems:
:   The Arma 3 [LOD](LOD "LOD") limits still apply, meaning walkable surfaces can only be (~70?)m in size, and collision in general will only work up to (?)m from object center.
    This command works on all objects in [Eden Editor](offline_stub "Category:Eden Editor") or scenario preview, but it will not save and will reset when objects get moved. [Eden Editor](offline_stub "Category:Eden Editor") support is only intended for artists.

    ⓘ

    Setting the scale of non-simple objects, such as vehicles with players/AI in them, static objects (`simulation = "house"` in config), etc. might be possible,
    but not officially supported. You may encounter issues.

    ⚠

    Changing the direction of the object (e.g. using [setDir](setDir "setDir"), [setVectorDir](setVectorDir "setVectorDir"), etc.) will reset the object back to its original size (probably because the engine normalises the directions,
    thus the scale in the transformation matrix becomes 1), so those commands should be run **before** resizing the object.

Groups:
:   [Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")

### Syntax

Syntax:
:   object setObjectScale scale

Parameters:
:   object: [Object](Object "Object") - must be either an [attached object](attachTo "attachTo") or [Simple Object](Arma_3__Simple_Objects "Arma 3: Simple Objects") - see [Example 3](#Example_3)
:   scale: [Number](Number "Number") - in range 0.0001..65504, relative to the object model's normal scale

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   _vehicle <attachTo> [<player>, [0,0,0]];
    _vehicle setObjectScale 0.1;

Example 2:
:   // select an object in Eden Editor and execute the following code in the Debug Console. When moving the object, the effect is reset!
    <private> _object [=](a___b) <get3DENSelected> "Object" <select> 0;
    _object setObjectScale 0.1;

Example 3:
:   // multiple MP-compatible options
    // global simple object
    <private> _globalSimpleObject [=](a___b) <createSimpleObject> ["C_Offroad_01_F", <getPosASL> <player>, <false>];
    _globalSimpleObject setObjectScale 0.1; // once is enough as long as it is not moved
    // local normal object
    <private> _localNormalObject [=](a___b) "C_Offroad_01_F" <createVehicleLocal> <getPosATL> <player>;
    _localNormalObject <attachTo> [<player>, [0, 2, 1.5]]; // normal object must be attached
    _localNormalObject setObjectScale 0.1; // once is enough as long as it is not moved
    // local simple object
    <private> _localSimpleObject [=](a___b) <createSimpleObject> ["C_Offroad_01_F", <getPosASL> <player>, <true>];
    _localSimpleObject setObjectScale 0.1; // once is enough as long as it is not moved

Example 4:
:   // a not-so-great EachFrame workaround for a non-attached object
    // a normal object that is not attached must be scaled each frame
    // make sure the object is LOCAL in order to not saturate the network!
    <private> _localNormalObject [=](a___b) "C_Offroad_01_F" <createVehicleLocal> <getPosATL> <player>;
    // the object is not attached to anything
    <addMissionEventHandler> [
    "EachFrame",
    { [_thisArgs](Magic_Variables#thisArgs) <params> ["_obj", "_scale"]; _obj setObjectScale _scale; },
    [_localNormalObject, 0.1]
    ];

Example 5:
:   // only do the following in single player;
    // NEVER do such EachFrame in multiplayer!!
    // the performance will be terrible, the network will be saturated, the scaling may desync and not be perfect
    <private> _globalNormalObject [=](a___b) "C_Offroad_01_F" <createVehicle> <getPosATL> <player>;
    <addMissionEventHandler> [
    "EachFrame",
    { [_thisArgs](Magic_Variables#thisArgs) <params> ["_obj", "_scale"]; _obj setObjectScale _scale; },
    [_globalNormalObject, 0.1]
    ];

### Additional Information

See also:
:   [getObjectScale](getObjectScale "getObjectScale") [createVehicleLocal](createVehicleLocal "createVehicleLocal")[createSimpleObject](createSimpleObject "createSimpleObject") [BIS_fnc_createSimpleObject](BIS_fnc_createSimpleObject "BIS fnc createSimpleObject") [Multiplayer Scripting](Multiplayer_Scripting "Multiplayer Scripting")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=setObjectScale&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[P1ker1](offline_stub "User:P1ker1") - [c](offline_stub "Special:Contributions/P1ker1")
:   Posted on Jan 04, 2022 - 22:17 (UTC)
:   Note that

    _obj setObjectScale 2;

    doubles the scale factor of an object, not the volume. In the case of a cube this would be the length of an edge.  
    If you want to multiply the volume, raise the *scale* to the power of 1/3.  

    // Example with 1x1x1 m^3 helper objects
    // vectorAdds elevate the cubes so they touch the ground after scaling.
    _cube1 [=](a___b) <createSimpleObject> ["Land_VR_Shape_01_cube_1m_F", <getPosASL> <player> <vectorAdd> [1,3,0.5]];
    _cube2 [=](a___b) <createSimpleObject> ["Land_VR_Shape_01_cube_1m_F", <getPosASL> <player> <vectorAdd> [3,1,0.5]];
    _cube3 [=](a___b) <createSimpleObject> ["Land_VR_Shape_01_cube_1m_F", <getPosASL> <player> <vectorAdd> [1.35,1.35,0.13]];
    // Double the side length. V=2^3=8
    _cube1 setObjectScale 2;
    // Octuple(8x) the volume. V=(8^(1/3))^3=8
    _cube2 setObjectScale 8[^](a___b)(1[/](a___b)3);
    // Double the volume. V=(2^(1/3))^3=2
    _cube3 setObjectScale 2[^](a___b)(1[/](a___b)3);

Retrieved from "<https://community.bistudio.com/wiki?title=setObjectScale&oldid=364325>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 2.02](offline_stub "Category:Introduced with Arma 3 version 2.02")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")
* [Scripting Commands: Global Effect](offline_stub "Category:Scripting Commands: Global Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")