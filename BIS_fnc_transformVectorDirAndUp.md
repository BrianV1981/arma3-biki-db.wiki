From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.98") [1.98](offline_stub "Category:Introduced with Arma 3 version 1.98")

Hover & click on the images for description

### Description

Description:
:   [![transformVectorUpAndDir.jpg](/wikidata/images/thumb/f/f0/transformVectorUpAndDir.jpg/300px-transformVectorUpAndDir.jpg)](offline_stub)

    Rotates both [vectorDir](vectorDir "vectorDir") and [vectorUp](vectorUp "vectorUp") on 3 axes: z (yaw), x (pitch) and y (roll). Positive angle direction is according to the [right hand rule](https://en.wikipedia.org/wiki/Right-hand_rule).

    ⓘ

    The vectors are rotated first on **z** axis then on **x** axis then on **y** axis. For example standard [[0,1,0],[0,0,1]] pair rotated 90 degrees on every axis will result in [[0,0,1],[0,-1,0]]

Execution:
:   [call](call "call")

Groups:
:   [Vectors](offline_stub "Category:Function Group: Vectors")

### Syntax

Syntax:
:   [vectorDirAndUp, yaw, pitch, roll] call BIS_fnc_transformVectorDirAndUp

Parameters:
:   vectorDirAndUp: [Array](Array "Array") in format [vectorDir, vectorUp] -(Optional, default [[0,1,0],[0,0,1]])
:   yaw: [Number](Number "Number") - (Optional, default 0) yaw angle
:   pitch: [Number](Number "Number") - (Optional, default 0) pitch angle
:   roll: [Number](Number "Number") - (Optional, default 0) roll angle

Return Value:
:   [Array](Array "Array") in format [vectorDir, vectorUp]

### Examples

Example 1:
:   <private> _vDirUp [=](a___b) [[<vectorDirVisual> uav, <vectorUpVisual> uav], 0, 0, 90] <call> BIS_fnc_transformVectorDirAndUp;

Example 2:
:   Create UAV object and make it pitch with mouse up/down and roll with mouse left/right:

    uav [=](a___b) "B_UAV_05_F" <createVehicle> [0,0,0];
    uav <attachTo> [<player>, [0,30,10]];
    <findDisplay> 46 <displayAddEventHandler> ["MouseMoving",
    {
    uav <setVectorDirAndUp>
    (
    [
    [<vectorDirVisual> uav, <vectorUpVisual> uav],
    <getDirVisual> uav,
    [_this](Magic_Variables#this) <select> 2,
    [_this](Magic_Variables#this) <select> 1
    ]
    <call> BIS_fnc_transformVectorDirAndUp
    );
    }];

### Additional Information

See also:
:   [vectorDir](vectorDir "vectorDir") [vectorUp](vectorUp "vectorUp") [setVectorDirAndUp](setVectorDirAndUp "setVectorDirAndUp")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_transformVectorDirAndUp&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_transformVectorDirAndUp&oldid=352125>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.98](offline_stub "Category:Introduced with Arma 3 version 1.98")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Vectors](offline_stub "Category:Function Group: Vectors")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")