From Bohemia Interactive Community

[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.09") [1.09](offline_stub "Category:Introduced with Armed Assault version 1.09")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   [![Vectordirandup.jpg](/wikidata/images/thumb/8/80/Vectordirandup.jpg/300px-Vectordirandup.jpg)](offline_stub)

    Sets orientation of an object.

    The command takes 2 vector arrays, one for [vectorDir](vectorDir "vectorDir") and one for [vectorUp](vectorUp "vectorUp").
    Default object orientation will always have [vectorDir](vectorDir "vectorDir") pointing forward (North) along Y axis and [vectorUp](vectorUp "vectorUp") pointing up along Z axis - [[0,1,0],[0,0,1]], as shown on the diagram below (see also [BIS_fnc_transformVectorDirAndUp](BIS_fnc_transformVectorDirAndUp "BIS fnc transformVectorDirAndUp")).

    When attaching object to an object the axes are relative to the object that gets the attachment.
    If it is player object for example, then X goes from left to right, Y goes from back to front, and Z goes from down up.

    The [setDir](setDir "setDir") command is incompatible with setVectorDirAndUp and should not be used together on the same object.

    Using setVectorDirAndUp alone should be sufficient for any orientation.

Groups:
:   [Math - Vectors](offline_stub "Category:Command Group: Math - Vectors")

### Syntax

Syntax:
:   vehicle setVectorDirAndUp [vectorDir, vectorUp]

Parameters:
:   vehicle: [Object](Object "Object")
:   vectorDir: [Array](Array "Array") format [Vector3D](Vector3D "Vector3D") - [vectorDir](vectorDir "vectorDir")
:   vectorUp: [Array](Array "Array") format [Vector3D](Vector3D "Vector3D") - [vectorUp](vectorUp "vectorUp")

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   // set exact yaw, pitch, and roll
    _yaw [=](a___b) 45; _pitch [=](a___b) -80; _roll [=](a___b) 0;
    _myObject setVectorDirAndUp [
    [<sin> _yaw [*](a___b) <cos> _pitch, <cos> _yaw [*](a___b) <cos> _pitch, <sin> _pitch],
    [[<sin> _roll, <-><sin> _pitch, <cos> _roll [*](a___b) <cos> _pitch], <->_yaw] <call> <BIS_fnc_rotateVector2D>
    ];

Example 2:
:   To rotate _myObject on Z axis 90 degrees clockwise, change its [vectorDir](vectorDir "vectorDir") but leave [vectorUp](vectorUp "vectorUp") unchanged.

    _myObject setVectorDirAndUp [[1,0,0], [0,0,1]];

Example 3:
:   To rotate _myObject on Y axis 90 degrees clockwise, change its [vectorUp](vectorUp "vectorUp") but leave [vectorDir](vectorDir "vectorDir") unchanged.

    _myObject setVectorDirAndUp [[0,1,0], [1,0,0]];

Example 4:
:   To rotate _myObject on X axis 90 degrees (tilt forward), change both [vectorDir](vectorDir "vectorDir") and [vectorUp](vectorUp "vectorUp") accordingly.

    _myObject setVectorDirAndUp [[0,0,-1], [0,1,0]];

Example 5:
:   More complex orientations

    // tilt forward 90 + rotate left 90
    _myObject setVectorDirAndUp [[1,0,0], [0,1,0]];
    // tilt backward 45 degrees
    _myObject setVectorDirAndUp [[0,0.5,0.5], [0,-0.5,0.5]];
    // tilt forward 30 degrees
    _myObject setVectorDirAndUp [[0,0.66,-0.33], [0,0.33,0.66]];

### Additional Information

See also:
:   [vectorDir](vectorDir "vectorDir") [vectorUp](vectorUp "vectorUp") [setVectorDir](setVectorDir "setVectorDir") [setVectorUp](setVectorUp "setVectorUp") [vectorDiff](vectorDiff "vectorDiff") [vectorAdd](vectorAdd "vectorAdd") [vectorMultiply](vectorMultiply "vectorMultiply") [vectorCrossProduct](vectorCrossProduct "vectorCrossProduct") [vectorDistance](vectorDistance "vectorDistance") [vectorMagnitudeSqr](vectorMagnitudeSqr "vectorMagnitudeSqr") [vectorDistanceSqr](vectorDistanceSqr "vectorDistanceSqr") [vectorCos](vectorCos "vectorCos") [vectorMagnitude](vectorMagnitude "vectorMagnitude") [vectorDotProduct](vectorDotProduct "vectorDotProduct") [vectorNormalized](vectorNormalized "vectorNormalized") [vectorFromTo](vectorFromTo "vectorFromTo") [BIS_fnc_transformVectorDirAndUp](BIS_fnc_transformVectorDirAndUp "BIS fnc transformVectorDirAndUp")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=setVectorDirAndUp&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Str](offline_stub "User:Str") - [c](offline_stub "Special:Contributions/Str")
:   Posted on Mar 16, 2008 - 09:50 (UTC)
:   Command can be also used to rotate camera in all three axis (which also mean it is possible to set camera bank).

[General Barron](offline_stub "User:General Barron") - [c](offline_stub "Special:Contributions/General Barron")
:   Posted on May 09, 2008 - 09:32 (UTC)
:   The object's vectorDir can only control its pitch, while its vectorUp can only control its bank. To set an object's yaw (direction), use the setdir command, before using this command.
    You would think vectorUp would control pitch as well, but any pitch that would be set due to vectorUp is ignored. The same is true with vectorDir and yaw; any vectorDir that would adjust yaw is also ignored. If this doesn't make sense, try to visualize it with a box or soda can.
    This command does NOT work with values relative to a unit, but rather it works with world vectors (think world coordinates as opposed to model coordinates). As a result, this command can be difficult to use in many situations, because the input values needed to get a certain pitch / bank for an object vary, depending on what direction the object is facing (yaw).
    A function to set an object's pitch / bank can be found *here* (dead link)

[Chris330](offline_stub "User:Chris330 (page does not exist)") - [c](offline_stub "Special:Contributions/Chris330")
:   Posted on Oct 23, 2009 - 18:39 (UTC)
:   Note this odd command may now be better understood. There's a thread about it here:
    [BI Studios Forum Thread](http://forums.bistudio.com/showthread.php?p=1470985#post1470985)

[ffur2007slx2_5](offline_stub "User:Ffur2007slx2 5") - [c](offline_stub "Special:Contributions/ffur2007slx2 5")
:   Posted on Jun 01, 2014 - 18:45 (UTC)
:   [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.20") [1.20](offline_stub "Category:Introduced with Arma 3 version 1.20") [setDir](setDir "setDir") overwrites setVectorDirAndUp (P.S. setVectorDirAndUp also affects [setVelocity](setVelocity "setVelocity").), so use [setDir](setDir "setDir") before [BIS_fnc_setPitchBank](BIS_fnc_setPitchBank "BIS fnc setPitchBank"), which is an easier workaround on vector, if changing yaw, pitch and bank are needed. setVectorDirAndUp is CCW, so if we wanna to set an obj 40 degrees CW, 170 degrees pitch and 85 degrees bank:

    _obj <setDir> (40 <-> 180); [_obj, 170, 85] <call> <BIS_fnc_setPitchBank>;

    Same as:

    _obj setVectorDirAndUp [[0.63,0.75,0.17],[-0.75,0.65,-0.084]];

    Be aware that [attachTo](attachTo "attachTo") may flip [vectorDir](vectorDir "vectorDir") if pitch beyond 90 degrees and cause unexpected behavior to [BIS_fnc_setPitchBank](BIS_fnc_setPitchBank "BIS fnc setPitchBank"), e.g.

    [_obj, 100, 0] <call> <BIS_fnc_setPitchBank>; // vector: [-0.14,-0.09,0.98],[-0.83,-0.51,-0.17]

    _obj <attachTo> [_logic,[0,0,2]];
    [_obj, 100, 0] <call> <BIS_fnc_setPitchBank>; // vector: [0.11,0.33,0.93],[-0.06,0.94,-0.32]

    compass direction algorithm failed if obj was attached at present.
    To overcome such limitation we can use fallowing function for a better workaround. (code originated from '*bapedibupa*, remodified)

    _obj <attachTo> [_logic,[0,0,2]];
    [_obj,[120,-78,37]] <call> fnc_SetPitchBankYaw; // pitch: 120, bank: -78, yaw: 37

    fnc_SetPitchBankYaw [=](a___b) {
    <private> ["_object", "_rotations", "_aroundX", "_aroundY", "_aroundZ", "_dirX", "_dirY",
    "_dirZ", "_upX", "_upY", "_upZ", "_dir", "_up", "_dirXTemp", "_upXTemp"];
    _object [=](a___b) [_this](Magic_Variables#this) <select> 0;
    _rotations [=](a___b) [_this](Magic_Variables#this) <select> 1;
    _aroundX [=](a___b) _rotations <select> 0;
    _aroundY [=](a___b) _rotations <select> 1;
    _aroundZ [=](a___b) (360 <-> (_rotations <select> 2)) <-> 360;
    _dirX [=](a___b) 0;
    _dirY [=](a___b) 1;
    _dirZ [=](a___b) 0;
    _upX [=](a___b) 0;
    _upY [=](a___b) 0;
    _upZ [=](a___b) 1;
    <if> (_aroundX [!=](a____b) 0) <then> {
    _dirY [=](a___b) <cos> _aroundX;
    _dirZ [=](a___b) <sin> _aroundX;
    _upY [=](a___b) <-><sin> _aroundX;
    _upZ [=](a___b) <cos> _aroundX;
    };
    <if> (_aroundY [!=](a____b) 0) <then> {
    _dirX [=](a___b) _dirZ [*](a___b) <sin> _aroundY;
    _dirZ [=](a___b) _dirZ [*](a___b) <cos> _aroundY;
    _upX [=](a___b) _upZ [*](a___b) <sin> _aroundY;
    _upZ [=](a___b) _upZ [*](a___b) <cos> _aroundY;
    };
    <if> (_aroundZ [!=](a____b) 0) <then> {
    _dirXTemp [=](a___b) _dirX;
    _dirX [=](a___b) (_dirXTemp[*](a___b) <cos> _aroundZ) <-> (_dirY [*](a___b) <sin> _aroundZ);
    _dirY [=](a___b) (_dirY [*](a___b) <cos> _aroundZ) [+](_) (_dirXTemp [*](a___b) <sin> _aroundZ);
    _upXTemp [=](a___b) _upX;
    _upX [=](a___b) (_upXTemp [*](a___b) <cos> _aroundZ) <-> (_upY [*](a___b) <sin> _aroundZ);
    _upY [=](a___b) (_upY [*](a___b) <cos> _aroundZ) [+](_) (_upXTemp [*](a___b) <sin> _aroundZ);
    };
    _dir [=](a___b) [_dirX,_dirY,_dirZ];
    _up [=](a___b) [_upX,_upY,_upZ];
    _object setVectorDirAndUp [_dir,_up];
    };

Retrieved from "<https://community.bistudio.com/wiki?title=setVectorDirAndUp&oldid=369421>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Armed Assault version 1.09](offline_stub "Category:Introduced with Armed Assault version 1.09")
* [ArmA: Armed Assault: New Scripting Commands](offline_stub "Category:ArmA: Armed Assault: New Scripting Commands")
* [ArmA: Armed Assault: Scripting Commands](offline_stub "Category:ArmA: Armed Assault: Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Math - Vectors](offline_stub "Category:Command Group: Math - Vectors")
* [Scripting Commands: Global Effect](offline_stub "Category:Scripting Commands: Global Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")