From Bohemia Interactive Community

[![Logo A0.png](/wikidata/images/thumb/0/04/Logo_A0.png/30px-Logo_A0.png)](offline_stub "Category:Introduced with Operation Flashpoint version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint version 1.00")[![ofpe logo.png](/wikidata/images/thumb/b/b3/ofpe_logo.png/30px-ofpe_logo.png)](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00")[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Sets camera dive angle. Does not commit changes.

    ⚠

    This command is **non-functional**!

Groups:
:   [Broken Commands](offline_stub "Category:Command Group: Broken Commands")[Camera Control](offline_stub "Category:Command Group: Camera Control")

### Syntax

Syntax:
:   camera camSetDive dive

Parameters:
:   camera: [Object](Object "Object")
:   dive: [Number](Number "Number")

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   _camera camSetDive -0.1;

### Additional Information

See also:
:   [camSetBank](camSetBank "camSetBank") [setVectorUp](setVectorUp "setVectorUp")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=camSetDive&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Kronzky](offline_stub "User:Kronzky") - [c](offline_stub "Special:Contributions/Kronzky")
:   Posted on Apr 15, 2010 - 18:29 (UTC)
:   Command is non-functional.  
    Instead use [setVectorUp](setVectorUp "setVectorUp") or [this user function](http://forums.bistudio.com/showthread.php?t=67384) in Armed Assault.
    Function backup

    // Get Pitch and Bank
    // By General Barron (aw_barron@hotmail.com) and vektorboson
    // Parameters: object
    // Returns: [pitch, bank]
    // Returns the pitch and bank of an object, in degrees.
    // Yaw can be found using the getdir command.
    // Pitch is 0 when the object is level; 90 when pointing straight
    // up; and -90 when pointing straight down.
    // Bank is 0 when level; 90 when the object is rolled to the right,
    // -90 when rolled to the left, and 180 when rolled upside down.
    // extract parameters
    <private> ["_obj", "_pitch", "_bank", "_yaw", "_vdir", "_vup", "_sign", "_rotate"];
    _obj [=](a___b) [_this](Magic_Variables#this);
    // find the yaw (direction) of the object
    // note that map compass directions go CW, while coordinate (vector) directions go CCW
    // so when we rotate vectors by this much (below), we are actually adjusting the vector as though the object were pointing north
    _yaw [=](a___b) <getDir> _obj;
    //----------------------------
    // function to rotate a 2d vector around the origin
    //----------------------------
    _rotate [=](a___b)
    {
    <private> ["_v", "_d", "_x", "_y"];
    // extract parameters
    _v [=](a___b) [+](_)([_this](Magic_Variables#this) <select> 0); // we don't want to modify the originally passed vector
    _d [=](a___b) [_this](Magic_Variables#this) <select> 1;
    // extract old x/y values
    [_x](Magic_Variables#x) [=](a___b) _v <select> 0;
    [_y](Magic_Variables#y) [=](a___b) _v <select> 1;
    // if vector is 3d, we don't want to mess up the last element
    _v <set> [0, (<cos> _d)[*](a___b)[_x](Magic_Variables#x) <-> (<sin> _d)[*](a___b)[_y](Magic_Variables#y)];
    _v <set> [1, (<sin> _d)[*](a___b)[_x](Magic_Variables#x) [+](_) (<cos> _d)[*](a___b)[_y](Magic_Variables#y)];
    // return new vector
    _v;
    };
    //----------------------------
    // find pitch
    //----------------------------
    // get vector dir (pitch)
    _vdir [=](a___b) <vectorDir> _obj;
    // rotate X & Y around the origin according to the object's yaw (direction)
    // we will then be left with the objects vectordir if it were facing north
    _vdir [=](a___b) [_vdir, _yaw] <call> _rotate;
    // if we reverse the process we used to set pitch when facing north, we can now get pitch
    <if> ((_vdir <select> 1) [!=](a____b) 0) <then>
    {
    _pitch [=](a___b) <atan> ((_vdir <select> 2) [/](a___b) (_vdir <select> 1));
    }
    <else>
    {
    // we need a fail-safe here to prevent divide-by-zero errors
    // if X is zero, that means pitch is +/-90, we just need to figure out which one
    <if> ((_vdir <select> 2) [>=](a_greater__b) 0) <then> { _pitch [=](a___b) 90 } <else> { _pitch [=](a___b) -90 };
    };
    //----------------------------
    // find bank
    //----------------------------
    // get vector up (bank)
    _vup [=](a___b) <vectorUp> _obj;
    // rotate X & Y around the origin according to the object's yaw (direction)
    // we will then be left with the objects vectorup if it were facing north
    _vup [=](a___b) [_vup, _yaw] <call> _rotate;
    // rotate Y & Z around according to the object's pitch
    _vup [=](a___b) [_vup <select> 0] [+](_) ([[_vup <select> 1, _vup <select> 2], 360 <-> _pitch] <call> _rotate);
    // if we reverse the process we used to set bank when facing north, we can now get bank
    <if> ((_vup <select> 2) [!=](a____b) 0) <then>
    {
    _bank [=](a___b) <atan> ((_vup <select> 0) [/](a___b) (_vup <select> 2));
    }
    <else>
    {
    // we need a fail-safe here to prevent divide-by-zero errors
    // if Z is zero, that means bank is +/-90, we just need to figure out which one
    <if> ((_vdir <select> 2) [>=](a_greater__b) 0) <then> { _bank [=](a___b) 90 } <else> { _bank [=](a___b) -90 };
    };
    // if we are rolled over (abs bank > 90), we need to adjust our result
    <if> ((_vup <select> 2) [<](a_less_b) 0) <then>
    {
    _sign [=](a___b) [1, -1] <select> (_bank [<](a_less_b) 0);
    _bank [=](a___b) _bank <-> _sign[*](a___b)180;
    };
    //----------------------------
    // return value
    //----------------------------
    [_pitch, _bank];

    [↑ Back to spoiler's top](#bikisp69c271444ca39)

Retrieved from "<https://community.bistudio.com/wiki?title=camSetDive&oldid=352204>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Operation Flashpoint version 1.00](offline_stub "Category:Introduced with Operation Flashpoint version 1.00")
* [Operation Flashpoint: New Scripting Commands](offline_stub "Category:Operation Flashpoint: New Scripting Commands")
* [Operation Flashpoint: Scripting Commands](offline_stub "Category:Operation Flashpoint: Scripting Commands")
* [Operation Flashpoint: Elite: Scripting Commands](offline_stub "Category:Operation Flashpoint: Elite: Scripting Commands")
* [ArmA: Armed Assault: Scripting Commands](offline_stub "Category:ArmA: Armed Assault: Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Broken Commands](offline_stub "Category:Command Group: Broken Commands")
* [Command Group: Camera Control](offline_stub "Category:Command Group: Camera Control")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")