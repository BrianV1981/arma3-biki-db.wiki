From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.06") [2.06](offline_stub "Category:Introduced with Arma 3 version 2.06")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Searches for selection in the object model's LOD level, and returns the Direction and Up vectors in model space.

Groups:
:   [Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")

### Syntax

Syntax:
:   object selectionVectorDirAndUp [selectionName, LOD]

Parameters:
:   object: [Object](Object "Object")
:   selectionName: [String](String "String") - selection name (see [selectionNames](selectionNames "selectionNames"))
:   LOD: [String](String "String") or [Number](Number "Number") - the LOD that contains the selection:

    * [String](String "String") - can be one of:
      + "Memory"
      + "Geometry"
      + "FireGeometry"
      + "LandContact"
      + "HitPoints"
      + "ViewGeometry"
    * [Number](Number "Number") - command searches for a LOD with the similar [resolution](LOD_resolutions "LOD resolutions") (see [allLODs](allLODs "allLODs")).

Return Value:
:   [Array](Array "Array") with [[vectorDir](vectorDir "vectorDir"), [vectorUp](vectorUp "vectorUp")] - vectors are in model space

    * vectorDir: [Vector3D](Vector3D "Vector3D")
    * vectorUp: [Vector3D](Vector3D "Vector3D")

### Examples

Example 1:
:   <vehicle> <player> selectionVectorDirAndUp ["drivewheel_axis", "FireGeometry"] <params> ["_axisVectorDir", "_axisVectorUp"];

Example 2:
:   Get the player's barrel end (_p1 being muzzle end's ASL position):

    <onEachFrame> {
    <private> _weapon [=](a___b) <currentWeapon> <player>;
    <if> (_weapon [==](a____b) "") <exitWith> {};
    // update weapon info upon weapon switch
    <if> (_weapon [!=](a____b) <player> <getVariable> ["last_weapon", "?"]) <then>
    {
    <private> _cfg [=](a___b) <configFile> [>>](config_greater_greater_name) "CfgWeapons" [>>](config_greater_greater_name) _weapon;
    <private> _model [=](a___b) <getText>(_cfg [>>](config_greater_greater_name) "model");
    <private> _simpleObject [=](a___b) <createSimpleObject> [_model, [0,0,0], <true>];
    <private> _offset [=](a___b) _simpleObject <selectionPosition> [<getText> (_cfg [>>](config_greater_greater_name) "muzzlePos"), "memory"];
    _offset [=](a___b) _offset <apply> { [[_x](Magic_Variables#x)] };
    <deleteVehicle> _simpleObject;
    <player> <setVariable> ["offset", _offset];
    <player> <setVariable> ["last_weapon", _weapon];
    <player> <setVariable> ["proxy",
    [
    "proxy:\a3\characters_f\proxies\pistol.001",
    "proxy:\a3\characters_f\proxies\weapon.001",
    "proxy:\a3\characters_f\proxies\launcher.001",
    "proxy:\a3\characters_f\proxies\binoculars.001"
    ] <select> (([1, 4, 4096] <find> <getNumber> (_cfg [>>](config_greater_greater_name) "type")) [+](_) 1)
    ];
    };
    _offset [=](a___b) <player> <getVariable> ["offset", []];
    <private> _proxy [=](a___b) <player> <getVariable> ["proxy", ""];
    // using LOD resolution 1 (and lod index 0) - this is not always reliable
    // you should manually check allLODs and find the most suitable LOD (smallest res LOD usually has the best accuracy, but it might be slow too)
    <player> selectionVectorDirAndUp [_proxy, 1] <params> ["_vy", "_vz"];
    <private> _pos [=](a___b) <selectionPosition> [<player>, _proxy, 0];
    <private> _vx [=](a___b) _vy <vectorCrossProduct> _vz;
    <private> _mat [=](a___b) <matrixTranspose> [_vx, _vy, _vz];
    _pos [=](a___b) _pos <vectorAdd> <flatten> (_mat <matrixMultiply> _offset);
    <private> _p1 [=](a___b) <player> <modelToWorldVisualWorld> _pos;
    <private> _p2 [=](a___b) _p1 <vectorAdd> (<player> <vectorModelToWorldVisual> (_vx <vectorMultiply> -1000));
    <drawLine3D> [<ASLToAGL> _p1, <ASLToAGL> _p2, [1,0,0,1]];
    };

### Additional Information

See also:
:   [selectionPosition](selectionPosition "selectionPosition") [selectionNames](selectionNames "selectionNames") [allLODs](allLODs "allLODs")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=selectionVectorDirAndUp&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=selectionVectorDirAndUp&oldid=377722>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 2.06](offline_stub "Category:Introduced with Arma 3 version 2.06")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")