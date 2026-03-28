From Bohemia Interactive Community

(Redirected from [createObject](index "createObject"))

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.58") [1.58](offline_stub "Category:Introduced with Arma 3 version 1.58")

[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Create object with given shape defined as path to .p3d model. Supported [LODs](LOD "LOD") include [Geometry](LOD#Geometry "LOD"), [Fire Geometry](LOD#Fire_Geometry "LOD"), [Roadway](LOD#Roadway "LOD"), [View Geometry](LOD#ViewGeometry "LOD") and [ShadowVolume](LOD#ShadowVolume "LOD"). Supported features include collision, texturing, animation, penetration, AI spotting occlusion, and surface specific sounds (like footsteps). Unsupported features include PhysX, damage, AI pathfinding (causes walking through walls), and built-in lights.  
      
    Given the simulation limitations, global decorative objects can be created with very little network traffic. Objects that could be exclusively created with this command are: trees, bushes, rocks, bridges, roads, vehicle wrecks, custom models in mission, and other objects without a class in config. The height of the placement position might need to be adjusted experimentally.  

    ⓘ

    * See [Arma 3: Simple Objects](Arma_3__Simple_Objects "Arma 3: Simple Objects") to learn more about simple objects.
    * See [Arma 3: createSimpleObject/objects](Arma_3__createSimpleObject_objects "Arma 3: createSimpleObject/objects") for a p3d models' list.
    * See [Arma 3: Livonia Props](Arma_3__Livonia_Props "Arma 3: Livonia Props") for [Livonia](Livonia "Livonia") furniture.

    Please note that:

    * [addAction](addAction "addAction") does not work with simple objects.
    * objects created with [Syntax 1](#Syntax_1) cannot be textured. Some objects may also have inverted default direction.
    * objects created with [Syntax 2](#Syntax_2) can be textured. The default direction should match the direction of the object if it was created with [createVehicle](createVehicle "createVehicle").
    * only as of [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.68") [1.68](offline_stub "Category:Introduced with Arma 3 version 1.68") do simple objects support [getVariable](getVariable "getVariable") and [setVariable](setVariable "setVariable").

Groups:
:   [Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")

### Syntax

Syntax:
:   createSimpleObject [shapeName, positionWorld, local]

Parameters:
:   shapeName: [String](String "String") - path to the 3d model (can be obtained with [getModelInfo](getModelInfo "getModelInfo") command)
:   positionWorld: [PositionASL](Position#PositionASL "Position") - placement position by the **model centre**'s position (see [getPosWorld](getPosWorld "getPosWorld"))

since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/25px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.96") [1.96](offline_stub "Category:Introduced with Arma 3 version 1.96")
:   local: [Boolean](Boolean "Boolean") - (Optional, default [false](false "false")) [true](true "true") to create a local instance only

Return Value:
:   [Object](Object "Object") - created simple object

### Alternative Syntax

Syntax:
:   createSimpleObject [className, positionASL, local]

Parameters:
:   className: [String](String "String") - [CfgVehicles](CfgVehicles "CfgVehicles") class name
:   positionASL: [PositionASL](Position#PositionASL "Position") - placement position

since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/25px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.96") [1.96](offline_stub "Category:Introduced with Arma 3 version 1.96")
:   local: [Boolean](Boolean "Boolean") - (Optional, default [false](false "false")) [true](true "true") to create a local instance only

Return Value:
:   [Object](Object "Object") - created simple object

### Examples

Example 1:
:   <private> _pos [=](a___b) <player> <getRelPos> [10, 0];
    <private> _tank [=](a___b) createSimpleObject ["a3\armor_f_beta\apc_tracked_01\apc_tracked_01_rcws_f.p3d", _pos];
    _tank <setPos> (_pos <vectorAdd> (<getPosWorld> _tank <vectorDiff> (_tank <modelToWorld> [0,0,0])));
    _tank <hideSelection> ["zasleh", <true>];
    _tank <hideSelection> ["zasleh2", <true>];
    _tank <hideSelection> ["clan", <true>];
    _tank <animate> ["Wheel_podkoloL3", 0.5, <true>];
    _tank <animate> ["Wheel_podkoloL6", 0.5, <true>];

Example 2:
:   <private> _pos [=](a___b) <player> <getRelPos> [10, 0];
    <private> _tank [=](a___b) createSimpleObject ["B_APC_Tracked_01_CRV_F", <AGLToASL> _pos];
    _tank <setObjectTexture> [0, "#(rgb,8,8,3)color(0,1,0,0.01)"];
    _tank <hideSelection> ["zasleh", <true>];
    _tank <hideSelection> ["zasleh2", <true>];
    _tank <hideSelection> ["clan", <true>];
    _tank <animate> ["Wheel_podkoloL3", 0.5, <true>];
    _tank <animate> ["Wheel_podkoloL6", 0.5, <true>];

Example 3:
:   Create a pond:

    <private> _waterTileModel [=](a___b) "a3\structures_f_enoch\Water\pond_big_01.p3d"; // visual only - this pond is a hard surface
    <private> _tileSize [=](a___b) 18; // width & height
    <private> _tileX [=](a___b) 10;
    <private> _tileY [=](a___b) 5;
    <private> _bottomLeftCorner [=](a___b) <getPosWorld> <player>;
    <private> _tilePos [=](a___b) -1;
    <private> _tiles [=](a___b) [];
    <private> _tile [=](a___b) <objNull>;
    <for> "_y" <from> 0 <to> (_tileY <-> 1) <do>
    {
    <for> "_x" <from> 0 <to> (_tileX <-> 1) <do>
    {
    _tilePos [=](a___b) _bottomLeftCorner <vectorAdd> [[_x](Magic_Variables#x) [*](a___b) _tileSize, [_y](Magic_Variables#y) [*](a___b) _tileSize, 0];
    _tile [=](a___b) createSimpleObject [_waterTileModel, _tilePos];
    _tiles <pushBack> _tile;
    };
    };
    <sleep> 10;
    { <deleteVehicle> [_x](Magic_Variables#x) } <forEach> _tiles;

### Additional Information

See also:
:   [isSimpleObject](isSimpleObject "isSimpleObject") [hideSelection](hideSelection "hideSelection") [selectionPosition](selectionPosition "selectionPosition") [getModelInfo](getModelInfo "getModelInfo") [getObjectType](getObjectType "getObjectType") [cursorObject](cursorObject "cursorObject") [selectionNames](selectionNames "selectionNames") [animationNames](animationNames "animationNames") [createVehicle](createVehicle "createVehicle") [enableSimulation](enableSimulation "enableSimulation") [hideObject](hideObject "hideObject") [getMissionPath](getMissionPath "getMissionPath") [allLODs](allLODs "allLODs") [Arma 3: Simple Objects](Arma_3__Simple_Objects "Arma 3: Simple Objects") [Arma 3: createSimpleObject/objects](Arma_3__createSimpleObject_objects "Arma 3: createSimpleObject/objects")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=createSimpleObject&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Killzone_Kid](offline_stub "User:Killzone Kid") - [c](offline_stub "Special:Contributions/Killzone Kid")
:   Posted on Apr 18, 2016 - 20:03 (UTC)
:   The easiest way to correctly place simple object is to create normal object of the same shape from class (if possible), then copy [getPosWorld](getPosWorld "getPosWorld"), [vectorDir](vectorDir "vectorDir") and [vectorUp](vectorUp "vectorUp") from it. Then create the simple object and apply copied values to it, this will position simple object exactly as normal object was positioned:

    <private> _heli [=](a___b) "B_Heli_Light_01_F" <createVehicleLocal> (<player> <getRelPos> [10, 0]);
    <private> _position [=](a___b) <getPosWorld> _heli;
    <private> _vectorDirUp [=](a___b) [<vectorDir> _heli, <vectorUp> _heli];
    <private> _model [=](a___b) <getModelInfo> _heli <select> 1;
    <deleteVehicle> _heli;
    <private> _simpleHeli [=](a___b) createSimpleObject [_model, _position];
    _simpleHeli <setVectorDirAndUp> _vectorDirUp;

[Waffle SS.](offline_stub "User:Waffle SS.") - [c](offline_stub "Special:Contributions/Waffle SS.")
:   Posted on Apr 28, 2016 - 18:10 (UTC)
:   Models from within the mission file/folder can be created, but full system path is needed. See [getMissionPath](getMissionPath "getMissionPath")

[Waffle SS.](offline_stub "User:Waffle SS.") - [c](offline_stub "Special:Contributions/Waffle SS.")
:   Posted on May 11, 2016 - 01:28 (UTC)
:   [simulationEnabled](simulationEnabled "simulationEnabled") returns false.

[Warka](offline_stub "User:Warka") - [c](offline_stub "Special:Contributions/Warka")
:   Posted on Sep 05, 2016 - 15:10 (UTC)
:   There is a section in function library dedicated to simple object creation and interaction. It's purpose is to simplify the operations:

    * [BIS_fnc_createSimpleObject](BIS_fnc_createSimpleObject "BIS fnc createSimpleObject")
      + creates simple object according to the supplied data
      + you can supply p3d path, class name or data you get from scanning a non-simple object

    * [BIS_fnc_simpleObjectData](BIS_fnc_simpleObjectData "BIS fnc simpleObjectData")
      + gathers and returns data about the non-simple object
      + data can be then used to create simple object

    * [BIS_fnc_replaceWithSimpleObject](BIS_fnc_replaceWithSimpleObject "BIS fnc replaceWithSimpleObject")
      + replaces non-simple object with simple object on the scene
      + do not use it in large scale in MP missions as it is not network efficient

    * [BIS_fnc_adjustSimpleObject](BIS_fnc_adjustSimpleObject "BIS fnc adjustSimpleObject")
      + adjusts simple object to looks as close to the non-simple object as possible
      + function is internally called from the 'BIS_fnc_createSimpleObject', you won't probably need to call this function directly

    Check the function headers for more info about the input parameters and possibilities.

[POLPOX](offline_stub "User:POLPOX") - [c](offline_stub "Special:Contributions/POLPOX")
:   Posted on Jan 27, 2024 - 23:23 (UTC)
:   Before circa Arma 3 2.07: The path must **not** start with a backslash:

    |  |  |
    | --- | --- |
    | Unchecked | "**\**a3\armor_f_beta... |
    | Checked | "a3\armor_f_beta... |

Retrieved from "<https://community.bistudio.com/wiki?title=createSimpleObject&oldid=377446>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.58](offline_stub "Category:Introduced with Arma 3 version 1.58")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")
* [Scripting Commands: Global Effect](offline_stub "Category:Scripting Commands: Global Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")