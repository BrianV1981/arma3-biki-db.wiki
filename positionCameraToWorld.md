From Bohemia Interactive Community

[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   [![PositionCameraToWorld.jpg](/wikidata/images/e/e6/PositionCameraToWorld.jpg)](offline_stub)

    Get the world coordinate space ([AGL](Position#PositionAGL "Position")) from a camera-relative position.

Groups:
:   [Camera Control](offline_stub "Category:Command Group: Camera Control")[Positions](offline_stub "Category:Command Group: Positions")

### Syntax

Syntax:
:   positionCameraToWorld cameraPos

Parameters:
:   cameraPos: [PositionRelative](Position#PositionRelative "Position") - relative camera position, format **[x, z, y]** (X = left-right, Z = below-above, Y = back-front)

    ⚠

    This command has Y and Z axes swapped around, which is different from the usual model space coordinates format ([[x, y, z]](Position "Position")).

Return Value:
:   [Array](Array "Array") - camera world position, format [PositionAGL](Position#PositionAGL "Position")

### Examples

Example 1:
:   _worldPos [=](a___b) positionCameraToWorld _cameraPos;

Example 2:
:   Example demonstrating reversed Y and Z:

    <player> <setDir> 0; // assuming player is looking forward
    <hint> <str> [positionCameraToWorld [0,0,0], positionCameraToWorld [0,0,1]];
    /*
    [
    [2481.35, 5671.21, 1.51395],
    [2481.35, 5672.21, 1.46955]
    ]
    */

Example 3:
:   _cameraAGLPosition [=](a___b) positionCameraToWorld [0,0,0];

### Additional Information

See also:
:   [modelToWorld](modelToWorld "modelToWorld") [modelToWorldVisual](modelToWorldVisual "modelToWorldVisual") [getCameraViewDirection](getCameraViewDirection "getCameraViewDirection") [weaponDirection](weaponDirection "weaponDirection") [eyeDirection](eyeDirection "eyeDirection") [vectorDir](vectorDir "vectorDir") [vectorDirVisual](vectorDirVisual "vectorDirVisual")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=positionCameraToWorld&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Kronzky](offline_stub "User:Kronzky") - [c](offline_stub "Special:Contributions/Kronzky")
:   Posted on Oct 17, 2008 - 11:25 (UTC)
:   By measuring the distance between the camera and the player one can determine whether 1st-person or 3rd-person view is being used:

    <if> ((positionCameraToWorld [0,0,0] <distance> <player>)[>](a_greater_b)2) <then> { <hint> "3rd person" } <else> { <hint> "1st person" };

[Worldeater](offline_stub "User:Worldeater") - [c](offline_stub "Special:Contributions/Worldeater")
:   Posted on Oct 17, 2010 - 22:45 (UTC)
:   The camera coordinate system is different from the model coordinate system: when [modelToWorld](modelToWorld "modelToWorld") uses [x, y, z] then positionCameraToWorld uses [x, z, y]. So for a steady camera the following is true:

    positionCameraToWorld [5,10,15] [==](a____b) _camera <modelToWorld> [5,15,10];

Retrieved from "<https://community.bistudio.com/wiki?title=positionCameraToWorld&oldid=363170>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Armed Assault version 1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")
* [ArmA: Armed Assault: New Scripting Commands](offline_stub "Category:ArmA: Armed Assault: New Scripting Commands")
* [ArmA: Armed Assault: Scripting Commands](offline_stub "Category:ArmA: Armed Assault: Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Camera Control](offline_stub "Category:Command Group: Camera Control")
* [Command Group: Positions](offline_stub "Category:Command Group: Positions")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")