From Bohemia Interactive Community

[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Finds named selections in object which are in specified LOD, intersected by given section of a line. Return value is in the form of [selection, distance]. Multiple returned arrays are nested within a single array. No intersection returns []. *lodName* could be one of the following:

    * "FIRE"
    * "VIEW"
    * "GEOM"
    * "IFIRE" - ("I" stands for Indirect, almost the same as FIRE)
    * [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.02") [2.02](offline_stub "Category:Introduced with Arma 3 version 2.02") "PHYSX" - PhysX geometry LOD

Groups:
:   [Math - Geometry](offline_stub "Category:Command Group: Math - Geometry")

### Syntax

Syntax:
:   [object, lodName] intersect [begPos, endPos]

Parameters:
:   object: [Object](Object "Object")
:   lodName: [String](String "String")
:   begPos: [PositionAGL](Position#PositionAGL "Position")
:   endPos: [PositionAGL](Position#PositionAGL "Position")

Return Value:
:   [Array](Array "Array") with [selection, distance]

    * selection: [String](String "String") - name of intersected selection
    * distance: [Number](Number "Number") - distance from begPos

    The results are also sorted, closest selection first

### Examples

Example 1:
:   [_tank, "VIEW"] intersect [[1500, 1500, 2], [1550, 1500, 2]];

Example 2:
:   sphere [=](a___b) "Sign_Sphere10cm_F" <createVehicle> [0,0,0];
    <onEachFrame> {
    _begPos [=](a___b) <positionCameraToWorld> [0,0,0];
    _begPosASL [=](a___b) <AGLToASL> _begPos;
    _endPos [=](a___b) <positionCameraToWorld> [0,0,1000];
    _endPosASL [=](a___b) <AGLToASL> _endPos;
    _ins [=](a___b) <lineIntersectsSurfaces> [_begPosASL, _endPosASL, <player>, <objNull>, <true>, 1, "FIRE", "NONE"];
    <if> (_ins <isEqualTo> []) <exitWith> {sphere <setPosASL> [0,0,0]};
    _ins <select> 0 <params> ["_pos", "_norm", "_obj", "_parent"];
    <if> [!](__a)(<getModelInfo> _parent <select> 2) <exitWith> {sphere <setPosASL> [0,0,0]};
    _ins2 [=](a___b) [_parent, "FIRE"] intersect [_begPos, _endPos];
    <if> (_ins2 <isEqualTo> []) <exitWith> {sphere <setPosASL> [0,0,0]};
    _ins2 <select> 0 <params> ["_name", "_dist"];
    _posASL [=](a___b) _begPosASL <vectorAdd> ((_begPosASL <vectorFromTo> _endPosASL) <vectorMultiply> _dist);
    <drawIcon3D> ["", [1,1,1,1], <ASLToAGL> _posASL, 0, 0, 0, _name, 1, 0.03, "PuristaMedium"];
    sphere <setPosASL> _posASL;
    };

### Additional Information

See also:
:   [lineIntersectsSurfaces](lineIntersectsSurfaces "lineIntersectsSurfaces") [terrainIntersect](terrainIntersect "terrainIntersect") [terrainIntersectASL](terrainIntersectASL "terrainIntersectASL") [terrainIntersectAtASL](terrainIntersectAtASL "terrainIntersectAtASL") [lineIntersects](lineIntersects "lineIntersects") [lineIntersectsWith](lineIntersectsWith "lineIntersectsWith") [lineIntersectsObjs](lineIntersectsObjs "lineIntersectsObjs") [cursorObject](cursorObject "cursorObject") [cursorTarget](cursorTarget "cursorTarget") [checkVisibility](checkVisibility "checkVisibility")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=intersect&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[ManDay](offline_stub "User:ManDay (page does not exist)") - [c](offline_stub "Special:Contributions/ManDay")
:   Posted on Jul 25, 2007 - 08:37 (UTC)
:   The most common [LOD](LOD "LOD") is "*FIRE*", which identifies the most detailled hitbox used for ammunition.

[ffur2007slx2_5](offline_stub "User:Ffur2007slx2 5") - [c](offline_stub "Special:Contributions/ffur2007slx2 5")
:   Posted on Mar 27, 2014 - 14:52 (UTC)
:   Example (In Arma 3 ver 1.14) display returned arrays on cursor entities:

    Sto [=](a___b) [];
    Fn [=](a___b) {
    {
    Sto <set> [_foreachindex,[<cursorTarget>, [_x](Magic_Variables#x)] intersect [<ASLToAGL> <eyePos> <player>, <screenToWorld> [0.5,0.5]]];
    } foreach ["FIRE", "VIEW", "GEOM", "IFIRE"];
    <hintSilent> <format> ["FIRE: %1, VIEW: %2, GEOM: %3, IFIRE: %4", Sto <select> 0, Sto <select> 1, Sto <select> 2, Sto <select> 3];
    };
    ["sample_id", "onEachFrame", "Fn"] <call> <BIS_fnc_addStackedEventHandler>;

    Return FIRE: [something], VIEW: [something], GEOM: [something], IFIRE: [something].

[Killzone_Kid](offline_stub "User:Killzone Kid") - [c](offline_stub "Special:Contributions/Killzone Kid")
:   Posted on Aug 20, 2015 - 18:34 (UTC)
:   intersect will spam .rpt if passed to it object has no skeleton. Use [getModelInfo](getModelInfo "getModelInfo") to filter out those objects.

Retrieved from "<https://community.bistudio.com/wiki?title=intersect&oldid=377413>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Armed Assault version 1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")
* [ArmA: Armed Assault: New Scripting Commands](offline_stub "Category:ArmA: Armed Assault: New Scripting Commands")
* [ArmA: Armed Assault: Scripting Commands](offline_stub "Category:ArmA: Armed Assault: Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Math - Geometry](offline_stub "Category:Command Group: Math - Geometry")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")