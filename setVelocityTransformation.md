From Bohemia Interactive Community

[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   [![setVelocityTransformation.jpg](/wikidata/images/thumb/d/d3/setVelocityTransformation.jpg/300px-setVelocityTransformation.jpg)](offline_stub)

    Interpolates and applies [PositionASL](Position#PositionASL "Position"), [velocity](velocity "velocity"), [vectorDir](vectorDir "vectorDir") and [vectorUp](vectorUp "vectorUp") to the given object based on the interval value.

    When interval is 0 the "fromXXX" values are used for the beginning of the interpolation. When interval is 1, the "toXXX" values are used for the end of interpolation.
    When interval value is in between, interpolated values are used (see diagram below). The interpolation is linear and along straight line between "from" and "to" positions.
    If curve is needed, then it should be constructed from multiple straight sections or by dynamically changing value of position params during the interpolation cycle, similar to [Quadratic Curve animation](https://en.wikipedia.org/wiki/B%C3%A9zier_curve#Quadratic_curves) (see [Example 3](#Example_3)).

    The [velocity](velocity "velocity") param does not do much in SP, but in MP, provided the velocity component is set correctly, it helps the engine to figure out what the next position of the moving object should be on other clients.  
      
    The actual approximate interpolation formula for this command is:

    _vecCurrent [=](a___b) _vecFrom <vectorAdd> (_vecTo <vectorDiff> _vecFrom <vectorMultiply> _interval);

    ⓘ

    For continuous movement this command should be executed each frame while changing the interval value.

    For example to apply interpolation for 10 seconds one could use the following command to translate 10 seconds into 0..1 interval:

    t1 [=](a___b) <time>;
    t2 [=](a___b) <time> [+](_) 10;

    Later inside some on frame event...

    _interval [=](a___b) <linearConversion> [t1, t2, <time>, 0, 1];

Groups:
:   [Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")

### Syntax

Syntax:
:   object setVelocityTransformation [fromPosASL, toPosASL, fromVelocity, toVelocity, fromVectorDir, toVectorDir, fromVectorUp, toVectorUp, interval, customCenter]

Parameters:
:   object: [Object](Object "Object") - object to be interpolated
:   fromPosASL: [PositionASL](Position#PositionASL "Position") - starting [getPosASL](getPosASL "getPosASL") of the object
:   toPosASL: [PositionASL](Position#PositionASL "Position") - ending [getPosASL](getPosASL "getPosASL") of the object
:   fromVelocity: [Vector3D](Vector3D "Vector3D") - starting [velocity](velocity "velocity") of the object
:   toVelocity: [Vector3D](Vector3D "Vector3D") - ending [velocity](velocity "velocity") of the object
:   fromVectorDir: [Vector3D](Vector3D "Vector3D") - starting [vectorDir](vectorDir "vectorDir") of the object
:   toVectorDir: [Vector3D](Vector3D "Vector3D") - ending [vectorDir](vectorDir "vectorDir") of the object
:   fromVectorUp: [Vector3D](Vector3D "Vector3D") - starting [vectorUp](vectorUp "vectorUp") of the object
:   toVectorUp: [Vector3D](Vector3D "Vector3D") - ending [vectorUp](vectorUp "vectorUp") of the object
:   interval: [Number](Number "Number") - interpolation interval (variable value, normally between 0 and 1)

since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/25px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.08") [2.08](offline_stub "Category:Introduced with Arma 3 version 2.08")
:   customCenter: [PositionRelative](Position#PositionRelative "Position") - (Optional, default placing point of the model (see [getModelInfo](getModelInfo "getModelInfo"))) custom center [x, y, z] to which transformation would be applied in model coordinates

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   _tracker setVelocityTransformation
    [
    _currentPos,
    _nextPos,
    _currentVelocity,
    _nextVelocity,
    _currentVectorDir,
    _nextVectorDir,
    _currentVectorUp,
    _nextVectorUp,
    _interval
    ];

Example 2:
:   Bob on imaginary stairway to heaven:

    bob [=](a___b) <createAgent> ["C_man_1", <player> <getRelPos> [5, 0], [], 0, "CAN_COLLIDE"];
    bob <switchMove> "ladderCivilUpLoop";
    pos1 [=](a___b) <getPosASL> bob;
    pos2 [=](a___b) pos1 <vectorAdd> [0,0,0.75];
    bob <addEventHandler> ["AnimDone",
    {
    pos1 [=](a___b) pos2;
    pos2 [=](a___b) pos2 <vectorAdd> [0,0,0.75]
    }];
    <onEachFrame>
    {
    <if> ([!](__a)<alive> bob) <then>
    {
    <onEachFrame> {};
    bob <switchMove> "";
    bob <removeAllEventHandlers> "AnimDone";
    };
    bob setVelocityTransformation [
    pos1,
    pos2,
    [0,0,0],
    [0,0,0],
    [0,1,0],
    [0,1,0],
    [0,0,1],
    [0,0,1],
    <moveTime> bob
    ];
    };

Example 3:
:   Advanced trickery with curved movement. The curve is controlled with one control point (controlPointASL), just like quadratic Bézier curve:

    <disableSerialization>;
    <player> <setDir> 0;
    interval [=](a___b) 0;
    _disp [=](a___b) <findDisplay> 46 <createDisplay> "RscDisplayEmpty";
    _ctrl [=](a___b) _disp <ctrlCreate> ["RscSlider", -1];
    _ctrl <ctrlSetPosition> [<safeZoneX> [+](_) 0.1, 1, <safeZoneW> <-> 0.2, 0.1];
    _ctrl <ctrlSetActiveColor> [1,0,0,1];
    _ctrl <ctrlCommit> 0;
    _ctrl <sliderSetPosition> 0;
    _ctrl <sliderSetRange> [0,1];
    _ctrl <sliderSetSpeed> [0.1,0.5];
    _ctrl <ctrlAddEventHandler> ["SliderPosChanged", {interval [=](a___b) [_this](Magic_Variables#this) <select> 1}];
    <ctrlSetFocus> _ctrl;
    box [=](a___b) "Land_VR_Shape_01_cube_1m_F" <createVehicle> [0,0,0];
    controlPointASL [=](a___b) <AGLToASL> (<player> <getRelPos> [70, -30]) <vectorAdd> [0, 0, 30];
    fromPosASL [=](a___b) <AGLToASL> (<player> <getRelPos> [10, -45]);
    toPosASL [=](a___b) <AGLToASL> (<player> <getRelPos> [10, 45]);
    fromControlPointOffset [=](a___b) controlPointASL <vectorDiff> fromPosASL;
    toControlPointOffset [=](a___b) toPosASL <vectorDiff> controlPointASL;
    <onEachFrame>
    {
    <hintSilent> <format> ["Interval: %1", interval];
    box setVelocityTransformation
    [
    fromPosASL <vectorAdd> (fromControlPointOffset <vectorMultiply> interval),
    controlPointASL <vectorAdd> (toControlPointOffset <vectorMultiply> interval),
    [0,0,0],
    [0,0,0],
    [0,1,0],
    [1,0,0],
    [0,0,1],
    [0,1,0],
    interval
    ];
    };

### Additional Information

See also:
:   [velocity](velocity "velocity") [setVelocity](setVelocity "setVelocity") [velocityModelSpace](velocityModelSpace "velocityModelSpace") [setVelocityModelSpace](setVelocityModelSpace "setVelocityModelSpace") [speed](speed "speed") [moveTime](moveTime "moveTime") [disableBrakes](disableBrakes "disableBrakes") [brakesDisabled](brakesDisabled "brakesDisabled") [getModelInfo](getModelInfo "getModelInfo")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=setVelocityTransformation&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[ffur2007slx2_5](offline_stub "User:Ffur2007slx2 5") - [c](offline_stub "Special:Contributions/ffur2007slx2 5")
:   Posted on Aug 04, 2014 - 12:35 (UTC)
:   (A3 1.24) Generally speaking setVelocityTransformation is more likely a combination of [setPosASL](setPosASL "setPosASL"), [setVectorDirAndUp](setVectorDirAndUp "setVectorDirAndUp") (or [BIS_fnc_setPitchBank](BIS_fnc_setPitchBank "BIS fnc setPitchBank")) and time multiplier.
    It can be used as a position tracker with all necessary information collected, copied and then released within one function. Here’s a simple reproduction on how setVelocityTransformation works in game:

    <private> ["_dataOld","_dataNext","_capturedData","_obj","_fps","_startTrackingTime","_stepOld","_stepNext","_tracker","_tempTime"];
    _stepOld [=](a___b) 0;
    _tempTime [=](a___b) 0;
    _stepNext [=](a___b) 1;
    <while> {<true>} <do>
    {
    _capturedData [=](a___b) _capturedData [+](_) [[<getPosASL> _obj,<velocity> _obj,<vectorDir> _obj,<vectorUp> _obj]];
    <sleep> _fps;
    _tempTime [=](a___b) _tempTime [+](_) _fps;
    <if> (_tempTime [>=](a_greater__b) _startTrackingTime) <then>
    {
    _dataOld [=](a___b) _capturedData <select> _stepOld;
    _dataNext [=](a___b) _capturedData <select> _stepNext;
    _stepOld [=](a___b) _stepOld [+](_) 1;
    _stepNext [=](a___b) <if> (_stepNext [>=](a_greater__b) (<count> _capturedData)) <then> { _stepOld } <else> { _stepNext [+](_) 1 };
    _tracker setVelocityTransformation [
    _dataOld <select> 0,
    _dataNext <select> 0,
    _dataOld <select> 1,
    _dataNext <select> 1,
    _dataOld <select> 2,
    _dataNext <select> 2,
    _dataOld <select> 3,
    _dataNext <select> 3,
    1
    ];
    };
    };

    Tracker starts coping the route and stance from the object when time start counting. TimeDiff determines the distance multiply between the current position and the next position.

[DrSova](offline_stub "User:DrSova") - [c](offline_stub "Special:Contributions/DrSova")
:   Posted on Jul 04, 2020 - 08:11 (UTC)
:   You can't apply this command to the dead body in ragdoll.

Retrieved from "<https://community.bistudio.com/wiki?title=setVelocityTransformation&oldid=377448>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 2: Operation Arrowhead version 1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")
* [Arma 2: Operation Arrowhead: New Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: New Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")
* [Scripting Commands: Global Effect](offline_stub "Category:Scripting Commands: Global Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")