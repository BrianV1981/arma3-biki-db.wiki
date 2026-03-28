From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.50") [1.50](offline_stub "Category:Introduced with Arma 3 version 1.50")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Returns a list of intersections with surfaces and ground from *begPosASL* to *endPosASL*. Doesn't return intersection with sea surface. Works underwater, unlike [lineIntersects](lineIntersects "lineIntersects"). Hardcoded max distance: 5000m.

    ⚠

    * if *begPosASL* is under the ground and *endPosASL* is above it, the command will only return intersection with the ground, this is an engine limitation and none of the intersectXXX commands will work when initiated from under the ground.
    * only a single LOD is checked for intersection. LOD2 will only be checked if LOD1 is unavailable.

    Since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.20") [2.20](offline_stub "Category:Introduced with Arma 3 version 2.20"), there is an alternative syntax that does multiple checks in parallel, faster than multiple calls.

Groups:
:   [Math - Geometry](offline_stub "Category:Command Group: Math - Geometry")

### Syntax

Syntax:
:   lineIntersectsSurfaces [begPosASL, endPosASL, ignoreObj1, ignoreObj2, sortMode, maxResults, LOD1, LOD2, returnUnique]

Parameters:
:   begPosASL: [PositionASL](Position#PositionASL "Position") - virtual line start
:   endPosASL: [PositionASL](Position#PositionASL "Position") - virtual line end
:   ignoreObj1: [Object](Object "Object") - (Optional, default [objNull](objNull "objNull")) first object to ignore
:   ignoreObj2: [Object](Object "Object") - (Optional, default [objNull](objNull "objNull")) second object to ignore
:   sortMode: [Boolean](Boolean "Boolean") - (Optional, default [true](true "true")) [true](true "true"): closest to furthest, [false](false "false"): furthest to closest
:   maxResults: [Number](Number "Number") - (Optional, default 1) max results to return. -1 to return every result

since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/25px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.52") [1.52](offline_stub "Category:Introduced with Arma 3 version 1.52")
:   LOD1: [String](String "String") - (Optional, default "VIEW") primary [LOD](LOD "LOD") to look for intersection. Can be one of:

    * "FIRE"
    * "VIEW"
    * "GEOM"
    * "IFIRE" - ("I" stands for Indirect, *almost* identical to "FIRE")
    * "NONE"
    * [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.02") [2.02](offline_stub "Category:Introduced with Arma 3 version 2.02") "PHYSX" - PhysX geometry LOD
    * [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.08") [2.08](offline_stub "Category:Introduced with Arma 3 version 2.08") "ROADWAY" - only works from the top

since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/25px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.52") [1.52](offline_stub "Category:Introduced with Arma 3 version 1.52")
:   LOD2: [String](String "String") - (Optional, default "FIRE") secondary [LOD](LOD "LOD") to look for intersection. See *LOD1* for possible values

since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/25px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.70") [1.70](offline_stub "Category:Introduced with Arma 3 version 1.70")
:   returnUnique: [Boolean](Boolean "Boolean") - (Optional, default [true](true "true")) when [false](false "false"), all intersections in the same object are included, otherwise only the first one

Return Value:
:   [Array](Array "Array") of [Arrays](Array "Array") with [intersectPosASL, surfaceNormal, intersectObj, parentObject, selectionNames, pathToBisurf]

    * intersectPosASL: [PositionASL](PositionASL "PositionASL") - the actual position where line intersects surface
    * [surfaceNormal](surfaceNormal "surfaceNormal"): [Vector](Vector "Vector") - a normal to the intersected surface
    * intersectObject: [Object](Object "Object") - the object the surface belongs to (could be proxy object) - [objNull](objNull "objNull") if terrain
    * parentObject: [Object](Object "Object") - the object proxy object belongs to (not always the same as intersect object) - [objNull](objNull "objNull") if terrain
    * [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.10") [2.10](offline_stub "Category:Introduced with Arma 3 version 2.10") [selectionNames](selectionNames "selectionNames"): [Array](Array "Array") of [Strings](String "String") - Names of the intersected selections (bones). Returns [] if there is no intersection with a selection.
    * [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.10") [2.10](offline_stub "Category:Introduced with Arma 3 version 2.10") pathToBisurf: [String](String "String") - path to intersected surface properties (.bisurf) file. Returns "" if surface has no special properties. Terrain surface properties begin with #, and the surface properties are defined in CfgSurfaces. For example, if it returns #GdtVRsurface01, properties are defined in: <configFile> [>>](config_greater_greater_name) "CfgSurfaces" [>>](config_greater_greater_name) "GdtVRsurface01"

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.20") [2.20](offline_stub "Category:Introduced with Arma 3 version 2.20")

### Alternative Syntax

Syntax:
:   lineIntersectsSurfaces [[element1, element2, ...]]

Parameters:
:   elementN: [Array](Array "Array") with [begPosASL, endPosASL, ignoreObj1, ignoreObj2, sortMode, maxResults, LOD1, LOD2, returnUnique]

    * begPosASL: [PositionASL](Position#PositionASL "Position") - virtual line start
    * endPosASL: [PositionASL](Position#PositionASL "Position") - virtual line end
    * ignoreObj1: [Object](Object "Object") - (Optional, default [objNull](objNull "objNull")) first object to ignore
    * ignoreObj2: [Object](Object "Object") - (Optional, default [objNull](objNull "objNull")) second object to ignore
    * sortMode: [Boolean](Boolean "Boolean") - (Optional, default [true](true "true")) [true](true "true"): closest to furthest, [false](false "false"): furthest to closest
    * maxResults: [Number](Number "Number") - (Optional, default 1) max results to return. -1 to return every result
    * LOD1: [String](String "String") - (Optional, default "VIEW") primary [LOD](LOD "LOD") to look for intersection. Can be one of:
      + "FIRE"
      + "VIEW"
      + "GEOM"
      + "IFIRE" - ("I" stands for Indirect, *almost* identical to "FIRE")
      + "NONE"
      + "PHYSX" - PhysX geometry LOD
      + "ROADWAY" - only works from the top
    * LOD2: [String](String "String") - (Optional, default "FIRE") secondary [LOD](LOD "LOD") to look for intersection. See *LOD1* for possible values
    * returnUnique: [Boolean](Boolean "Boolean") - (Optional, default [true](true "true")) when [false](false "false"), all intersections in the same object are included, otherwise only the first one

Return Value:
:   [Array](Array "Array") of [Arrays](Array "Array") with [intersectPosASL, surfaceNormal, intersectObj, parentObject, selectionNames, pathToBisurf]

    * intersectPosASL: [PositionASL](PositionASL "PositionASL") - the actual position where line intersects surface
    * [surfaceNormal](surfaceNormal "surfaceNormal"): [Vector](Vector "Vector") - a normal to the intersected surface
    * intersectObject: [Object](Object "Object") - the object the surface belongs to (could be proxy object) - [objNull](objNull "objNull") if terrain
    * parentObject: [Object](Object "Object") - the object proxy object belongs to (not always the same as intersect object) - [objNull](objNull "objNull") if terrain
    * [selectionNames](selectionNames "selectionNames"): [Array](Array "Array") of [Strings](String "String") - Names of the intersected selections (bones). Returns [] if there is no intersection with a selection.
    * pathToBisurf: [String](String "String") - path to intersected surface properties (.bisurf) file. Returns "" if surface has no special properties. Terrain surface properties begin with #, and the surface properties are defined in CfgSurfaces. For example, if it returns #GdtVRsurface01, properties are defined in: <configFile> [>>](config_greater_greater_name) "CfgSurfaces" [>>](config_greater_greater_name) "GdtVRsurface01"

### Examples

Example 1:
:   _intersections [=](a___b) lineIntersectsSurfaces [<eyePos> <player>, <aimPos> chopper, <player>, chopper, <true>, -1];

Example 2:
:   arrow [=](a___b) "Sign_Arrow_F" <createVehicle> [0,0,0];
    <onEachFrame> {
    _ins [=](a___b) lineIntersectsSurfaces [
    <AGLToASL> <positionCameraToWorld> [0,0,0],
    <AGLToASL> <positionCameraToWorld> [0,0,1000],
    <player>
    ];
    <if> (<count> _ins [==](a____b) 0) <exitWith> { arrow <setPosASL> [0,0,0] };
    arrow <setPosASL> (_ins <select> 0 <select> 0);
    arrow <setVectorUp> (_ins <select> 0 <select> 1);
    <hintSilent> <str> _ins;
    };

Example 3:
:   This should detect glass windows and wire fences (since Arma 3 v1.52):

    wirefence [=](a___b) "Land_New_WiredFence_5m_F" <createVehicle> <position> <player>;
    arrow [=](a___b) "Sign_Arrow_F" <createVehicle> [0,0,0];
    <onEachFrame> {
    _ins [=](a___b) lineIntersectsSurfaces [
    <AGLToASL> <positionCameraToWorld> [0,0,0],
    <AGLToASL> <positionCameraToWorld> [0,0,1000],
    <player>,
    <objNull>,
    <true>,
    1,
    "GEOM",
    "NONE"
    ];
    <if> (<count> _ins [==](a____b) 0) <exitWith> { arrow <setPosASL> [0,0,0] };
    arrow <setPosASL> (_ins <select> 0 <select> 0);
    arrow <setVectorUp> (_ins <select> 0 <select> 1);
    <hintSilent> <str> _ins;
    };

Example 4:
:   Alternative syntax to check intersections in parallel. Will draw a redline to the first intersecting object between the player and unit:

    <private> _handle [=](a___b) <addMissionEventHandler> ["Draw3D", {
    <private> _enemies [=](a___b) <units> <opfor>;
    <private> _enemyDataArray [=](a___b) _enemies <apply> { [<eyePos> <player>, <eyePos> [_x](Magic_Variables#x), <player>, [_x](Magic_Variables#x)] };
    <private> _intersections [=](a___b) lineIntersectsSurfaces [_enemyDataArray];
    {
    // No intersections found, draw green '+' icon at unit
    <if> ([_x](Magic_Variables#x) <isEqualTo> []) <then> {
    <drawIcon3D> [
    "\a3\ui_f\data\gui\cfg\cursors\add_gs.paa",
    [0, 1, 0, 1],
    <ASLToAGL> (<eyePos> (_enemies[#](a_hash_b)[_forEachIndex](Magic_Variables#forEachIndex))),
    0.5, 0.5, 0,
    <str> (_enemies[#](a_hash_b)[_forEachIndex](Magic_Variables#forEachIndex))
    ];
    } <else> {
    <private> _firstIntersection [=](a___b) [_x](Magic_Variables#x)[#](a_hash_b)0;
    // Draw red line and '+' icon to first intersecting object
    <drawIcon3D> [
    "\a3\ui_f\data\gui\cfg\cursors\add_gs.paa",
    [1, 0, 0, 1],
    <ASLToAGL> (_firstIntersection[#](a_hash_b)0),
    0.5, 0.5, 0,
    <str> (_enemies[#](a_hash_b)[_forEachIndex](Magic_Variables#forEachIndex)) [+](_) "- Blocked by " [+](_) <str> (_firstIntersection[#](a_hash_b)2)
    ];
    <drawLine3D> [
    <ASLToAGL> (<eyePos> <player>),
    <ASLToAGL> (_firstIntersection[#](a_hash_b)0),
    [1, 0, 0, 1],
    5
    ];
    };
    } <forEach> _intersections;
    }];

### Additional Information

See also:
:   [lineIntersectsObjs](lineIntersectsObjs "lineIntersectsObjs") [lineIntersectsWith](lineIntersectsWith "lineIntersectsWith") [lineIntersects](lineIntersects "lineIntersects") [terrainIntersectASL](terrainIntersectASL "terrainIntersectASL") [terrainIntersectAtASL](terrainIntersectAtASL "terrainIntersectAtASL") [terrainIntersect](terrainIntersect "terrainIntersect") [intersect](intersect "intersect") [cursorObject](cursorObject "cursorObject") [cursorTarget](cursorTarget "cursorTarget") [checkVisibility](checkVisibility "checkVisibility")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=lineIntersectsSurfaces&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Killzone_Kid](offline_stub "User:Killzone Kid") - [c](offline_stub "Special:Contributions/Killzone Kid")
:   Posted on Aug 27, 2015 - 12:44 (UTC)
:   Fast check if the player is in a house:

    KK_fnc_inHouse [=](a___b) {
    lineIntersectsSurfaces [
    <getPosWorld> [_this](Magic_Variables#this),
    <getPosWorld> [_this](Magic_Variables#this) <vectorAdd> [0, 0, 50],
    [_this](Magic_Variables#this), <objNull>, <true>, 1, "GEOM", "NONE"
    ] <select> 0 <params> ["","","","_house"];
    <if> (_house <isKindOf> "House") <exitWith> { <true> };
    <false>
    };
    <onEachFrame> { <hintSilent> <str> (<player> <call> KK_fnc_inHouse) };

[Pierre MGI](offline_stub "User:Pierre MGI") - [c](offline_stub "Special:Contributions/Pierre MGI")
:   Posted on Jan 30, 2016 - 20:10 (UTC)
:   This command is useful to place weaponholder (and then spawned weapons) on floor of houses, correcting the spawn position (can_collide) to intersect with floor:

    MGI_fnc_setPosAGLS [=](a___b) {
    <params> ["_obj", "_pos"];
    _wh_pos [=](a___b) <getPosASL> _obj;
    _pos <set> [2, (<ATLToASL> _pos <select> 2) <-> 10];
    _ins [=](a___b) lineIntersectsSurfaces [_wh_pos, _pos,_obj, <objNull>, <true>, 1, "VIEW", "FIRE"];
    _surface_distance [=](a___b) <if> (<count> _ins [>](a_greater_b) 0) <then> [{ (_ins <select> 0 <select> 0) <distance> _wh_pos }, { 0 }];
    _wh_pos <set> [2, (<getPosASL> _obj <select> 2) <-> (_surface_distance)];
    _weaponholder <setPosASL> _wh_pos;
    };

    After the position (_pos) obtained in BIS_fnc_buidingPositions array:

    <private> _weaponHolder [=](a___b) <createVehicle> ["groundWeaponHolder", _pos, [], 0, "CAN_COLLIDE"];
    [_weaponHolder, _pos] <call> MGI_fnc_setPosAGLS;

    Then fill your weapon holder.

[Tankbuster](offline_stub "User:Tankbuster") - [c](offline_stub "Special:Contributions/Tankbuster")
:   Posted on Jan 06, 2024 - 15:41 (UTC)
:   Note that dome_big and dome_small objects have glass roof panels which this function can't see if it intersects those windows

Retrieved from "<https://community.bistudio.com/wiki?title=lineIntersectsSurfaces&oldid=377700>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.50](offline_stub "Category:Introduced with Arma 3 version 1.50")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Math - Geometry](offline_stub "Category:Command Group: Math - Geometry")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")