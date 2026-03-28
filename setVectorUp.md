From Bohemia Interactive Community

[![ofpe logo.png](/wikidata/images/thumb/b/b3/ofpe_logo.png/30px-ofpe_logo.png)](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00")[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Set object's up vector. Direction of the object remain unchanged. Default object's [vectorUp](vectorUp "vectorUp") is [0,0,1].

Groups:
:   [Math - Vectors](offline_stub "Category:Command Group: Math - Vectors")

### Syntax

Syntax:
:   object setVectorUp vectorUp

Parameters:
:   object: [Object](Object "Object")
:   vectorUp: [Vector3D](Vector3D "Vector3D") (normalised)

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   Turn object upside down:

    _obj setVectorUp [0, 0, -1];

Example 2:
:   Align object with the terrain underneath:

    _obj setVectorUp <surfaceNormal> <getPosASL> _obj;

### Additional Information

See also:
:   [vectorDir](vectorDir "vectorDir") [vectorUp](vectorUp "vectorUp") [setVectorDir](setVectorDir "setVectorDir") [setVectorDirAndUp](setVectorDirAndUp "setVectorDirAndUp") [vectorDiff](vectorDiff "vectorDiff") [vectorAdd](vectorAdd "vectorAdd") [vectorMultiply](vectorMultiply "vectorMultiply") [vectorCrossProduct](vectorCrossProduct "vectorCrossProduct") [vectorDistance](vectorDistance "vectorDistance") [vectorMagnitudeSqr](vectorMagnitudeSqr "vectorMagnitudeSqr") [vectorDistanceSqr](vectorDistanceSqr "vectorDistanceSqr") [vectorCos](vectorCos "vectorCos") [vectorMagnitude](vectorMagnitude "vectorMagnitude") [vectorDotProduct](vectorDotProduct "vectorDotProduct") [vectorNormalized](vectorNormalized "vectorNormalized") [vectorFromTo](vectorFromTo "vectorFromTo")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=setVectorUp&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[General Barron](offline_stub "User:General Barron") - [c](offline_stub "Special:Contributions/General Barron")
:   Posted on Mar 03, 2009 - 21:07 (UTC)
:   setVectorUp can only influence an object's bank. It can not influence pitch. Example:

    <player> setVectorUp [0, 1, 0]

    If the player is facing 0 degrees (north), then this will do NOTHING.  
    If the player is facing 90 degrees (east), then this will make him bank 90 degrees to his left.

[Kronzky](offline_stub "User:Kronzky") - [c](offline_stub "Special:Contributions/Kronzky")
:   Posted on Mar 22, 2007 - 05:07 (UTC)
:   An in-depth discussion on the concept of vectors is available [here](http://forums.bistudio.com/showthread.php?t=50914).

[Str](offline_stub "User:Str") - [c](offline_stub "Special:Contributions/Str")
:   Posted on Mar 16, 2008 - 09:49 (UTC)
:   Command can be also used to rotate camera in all three axis (which also mean it is possible to set camera bank).

[Killzone_Kid](offline_stub "User:Killzone Kid") - [c](offline_stub "Special:Contributions/Killzone Kid")
:   Posted on Oct 03, 2013 - 09:04 (UTC)
:   It is possible to change both pitch and bank of an object ([surfaceNormal](surfaceNormal "surfaceNormal") application for instance).
    Assuming an ammo box in the following example is facing North (default direction is 0):

    _ammobox setVectorUp [0, 1, 0]; // box is pitched 90 degrees forward
    _ammobox setVectorUp [1, 0, 0]; // box is banked 90 degrees to the right

    However the above will stop working as soon as you attach the box to something. The following trick however will work in this case:

    _ammobox <attachTo> [<player>, [0, 2, 1]];
    _ammobox setVectorUp [0, 0.99, 0.01]; // box is pitched ~90 degrees forward
    _ammobox setVectorUp [0.99, 0, 0.01]; // box is banked ~90 degrees to the right

Retrieved from "<https://community.bistudio.com/wiki?title=setVectorUp&oldid=377596>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Operation Flashpoint: Elite version 1.00](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00")
* [Operation Flashpoint: Elite: New Scripting Commands](offline_stub "Category:Operation Flashpoint: Elite: New Scripting Commands")
* [Operation Flashpoint: Elite: Scripting Commands](offline_stub "Category:Operation Flashpoint: Elite: Scripting Commands")
* [ArmA: Armed Assault: Scripting Commands](offline_stub "Category:ArmA: Armed Assault: Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Math - Vectors](offline_stub "Category:Command Group: Math - Vectors")
* [Scripting Commands: Global Effect](offline_stub "Category:Scripting Commands: Global Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")