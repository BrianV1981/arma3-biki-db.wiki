From Bohemia Interactive Community

[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Rotate an object, giving it the specified pitch and bank, in degrees.  
    **Pitch** is 0 when the object is level; 90 when pointing straight up; and -90 when pointing straight down.  
    **Bank** is 0 when level; 90 when the object is rolled to the right, -90 when rolled to the left, and 180 when rolled upside down.  
    Note that the object's **yaw** can be set with the [setDir](setDir "setDir") command, which should be issued before using this function, if required.  
    The pitch/bank can be leveled out (set to 0) by using the [setDir](setDir "setDir") command.

Execution:
:   [call](call "call")

Groups:
:   [Object Manipulation](offline_stub "Category:Function Group: Object Manipulation")

### Syntax

Syntax:
:   [object, pitch, bank] call BIS_fnc_setPitchBank

Parameters:
:   object: [Object](Object "Object")
:   pitch: [Number](Number "Number")
:   bank: [Number](Number "Number")

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   [<player>, 45, -45] <call> BIS_fnc_setPitchBank;

### Additional Information

See also:
:   [BIS_fnc_getPitchBank](BIS_fnc_getPitchBank "BIS fnc getPitchBank") [vectorDir](vectorDir "vectorDir") [vectorUp](vectorUp "vectorUp") [setVectorDirAndUp](setVectorDirAndUp "setVectorDirAndUp")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_setPitchBank&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[ffur2007slx2_5](offline_stub "User:Ffur2007slx2 5") - [c](offline_stub "Special:Contributions/ffur2007slx2 5")
:   Posted on Aug 04, 2014 - 13:35 (UTC)
:   ⓘ

    See also [BIS_fnc_setObjectRotation](BIS_fnc_setObjectRotation "BIS fnc setObjectRotation").

    (A3 1.24) [attachTo](attachTo "attachTo") limits BIS_fnc_setPitchBank, here’s an alternative function to break that limitation (code originated from [bapedibupa](offline_stub "bapedibupa (page does not exist)")):

    _obj <attachTo> [_logic,[0,0,2]];
    [_obj,[120,-78,37]] <call> fnc_SetPitchBankYaw; // pitch: 120, bank: -78, yaw: 37

    fnc_SetPitchBankYaw [=](a___b) {
    <private> ["_object","_rotations","_aroundX","_aroundY","_aroundZ","_dirX","_dirY","_dirZ","_upX","_upY","_upZ","_dir","_up","_dirXTemp",
    "_upXTemp"];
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
    _object <setVectorDirAndUp> [_dir,_up];
    };

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_setPitchBank&oldid=328367>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 2 version 1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")
* [Arma 2: New Functions](offline_stub "Category:Arma 2: New Functions")
* [Arma 2: Functions](offline_stub "Category:Arma 2: Functions")
* [Arma 2: Operation Arrowhead: Functions](offline_stub "Category:Arma 2: Operation Arrowhead: Functions")
* [Take On Helicopters: Functions](offline_stub "Category:Take On Helicopters: Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Object Manipulation](offline_stub "Category:Function Group: Object Manipulation")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")