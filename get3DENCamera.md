From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.56") [1.56](offline_stub "Category:Introduced with Arma 3 version 1.56")

Hover & click on the images for description

### Description

Description:
:   Returns the camera [Object](Object "Object") used by the [Eden Editor](offline_stub "Category:Eden Editor").

Groups:
:   [Eden Editor](offline_stub "Category:Command Group: Eden Editor")

### Syntax

Syntax:
:   get3DENCamera

Return Value:
:   [Object](Object "Object") - [Eden Editor](offline_stub "Category:Eden Editor") camera

### Examples

Example 1:
:   // set exact yaw, pitch, and roll
    [_y](Magic_Variables#y) [=](a___b) 45; _p [=](a___b) -80; _r [=](a___b) 0;
    get3DENCamera <setVectorDirAndUp> [
    [<sin> [_y](Magic_Variables#y) [*](a___b) <cos> _p,<cos> [_y](Magic_Variables#y) [*](a___b) <cos> _p,<sin> _p],
    [[<sin> _r,<-><sin> _p,<cos> _r [*](a___b) <cos> _p],<->[_y](Magic_Variables#y)] <call> <BIS_fnc_rotateVector2D>
    ];

Example 2:
:   //Look at player
    _a [=](a___b) <positionCameraToWorld> [0,0,0] <vectorFromTo> (<getPosATL> <player>);
    [_y](Magic_Variables#y) [=](a___b) <asin>(_a <select> 0);
    _b [=](a___b) [_a,[_y](Magic_Variables#y)] <call> <BIS_fnc_rotateVector2D>;
    _z [=](a___b) _b <select> 2;
    _p [=](a___b) <asin>(_z [/](a___b) <sqrt>((_b <select> 1)[^](a___b)2 [+](_) _z[^](a___b)2));
    get3DENCamera <setVectorDirAndUp> [
    _a,
    [[0,<-><sin> _p,<cos> _p],<->[_y](Magic_Variables#y)] <call> <BIS_fnc_rotateVector2D>
    ];

### Additional Information

See also:
:   [move3DENCamera](move3DENCamera "move3DENCamera") [set3DENAttributes](set3DENAttributes "set3DENAttributes")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=get3DENCamera&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=get3DENCamera&oldid=369318>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.56](offline_stub "Category:Introduced with Arma 3 version 1.56")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Eden Editor](offline_stub "Category:Command Group: Eden Editor")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")