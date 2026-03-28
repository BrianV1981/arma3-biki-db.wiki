From Bohemia Interactive Community

[![ofpe logo.png](/wikidata/images/thumb/b/b3/ofpe_logo.png/30px-ofpe_logo.png)](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00")[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Set object's direction vector. Up vector will remain unchanged.

Problems:
:   The effect is [LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting") when using setVectorDir on a mine. Use a position modification to broadcast setVectorDir's change (see [Example 2](#Example_2)).

Groups:
:   [Math - Vectors](offline_stub "Category:Command Group: Math - Vectors")

### Syntax

Syntax:
:   object setVectorDir vectorDir

Parameters:
:   object: [Object](Object "Object")
:   vectorDir: [Vector3D](Vector3D "Vector3D")

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   <player> setVectorDir [5,6,1];

Example 2:
:   // provided _myMine is local
    _myMine setVectorDir [0.3, 1, 0];
    _myMine <setPosWorld> <getPosWorld> _myMine; // synchronises the mine's direction over the network (special case)

### Additional Information

See also:
:   [vectorDir](vectorDir "vectorDir") [vectorUp](vectorUp "vectorUp") [setVectorUp](setVectorUp "setVectorUp") [setVectorDirAndUp](setVectorDirAndUp "setVectorDirAndUp") [vectorDiff](vectorDiff "vectorDiff") [vectorAdd](vectorAdd "vectorAdd") [vectorMultiply](vectorMultiply "vectorMultiply") [vectorCrossProduct](vectorCrossProduct "vectorCrossProduct") [vectorDistance](vectorDistance "vectorDistance") [vectorMagnitudeSqr](vectorMagnitudeSqr "vectorMagnitudeSqr") [vectorDistanceSqr](vectorDistanceSqr "vectorDistanceSqr") [vectorCos](vectorCos "vectorCos") [vectorMagnitude](vectorMagnitude "vectorMagnitude") [vectorDotProduct](vectorDotProduct "vectorDotProduct") [vectorNormalized](vectorNormalized "vectorNormalized") [vectorFromTo](vectorFromTo "vectorFromTo")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=setVectorDir&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Str](offline_stub "User:Str") - [c](offline_stub "Special:Contributions/Str")
:   Posted on Mar 16, 2008 - 09:50 (UTC)
:   Command can be also used to rotate camera in all three axis.

[General Barron](offline_stub "User:General Barron") - [c](offline_stub "Special:Contributions/General Barron")
:   Posted on Mar 03, 2009 - 21:06 (UTC)
:   setVectorDir can only influence an object's pitch. It can not influence bank. Example:

    <player> setVectorDir [0,0,1];

    * If the player is facing 0 degrees (north), then this will do NOTHING.
    * If the player is facing 90 degrees (east), then this will make him pitch 90 degrees up.

    You can't directly pitch an object beyond 90 degrees, because this would change its facing direction. You must first flip it is direction using setDir, then you must bank the object 180 degrees, THEN you pitch the object appropriately.

[DreadedEntity](offline_stub "User:DreadedEntity") - [c](offline_stub "Special:Contributions/DreadedEntity")
:   Posted on Aug 17, 2015 - 03:27 (UTC)
:   In Arma 3, setVectorDir does not control an object's pitch or bank, in fact, it is not possible to change either of those solely using setVectorDir. This command can only affect horizontal rotation along the x-plane, unless an object first has it is [vectorUp](vectorUp "vectorUp") changed to something other than [0,0,1]. Correct input to setVectorDir should be calculated using the trigonometric functions [sin](sin "sin") and [cos](cos "cos").
    examples:

    // 0 degrees (north)
    <player> setVectorDir
    [
    <sin> 0, // equals 0
    <cos> 0, // equals 1
    1
    ];
    // 45 degrees (north-east)
    <player> setVectorDir
    [
    <sin> 45, // equals 0.707
    <cos> 45, // equals 0.707
    1
    ];

    If you are doing trigonometric calculations, it may be better to use setVectorDir rather than [setDir](setDir "setDir"), since sine and cosine have already been calculated and will not need to be re-calculated
    (also, [setDir](setDir "setDir") probably uses setVectorDir anyway.)

Retrieved from "<https://community.bistudio.com/wiki?title=setVectorDir&oldid=377248>"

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