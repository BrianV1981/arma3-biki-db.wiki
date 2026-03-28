From Bohemia Interactive Community

[![Logo A0.png](/wikidata/images/thumb/0/04/Logo_A0.png/30px-Logo_A0.png)](offline_stub "Category:Introduced with Operation Flashpoint version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint version 1.00")[![ofpe logo.png](/wikidata/images/thumb/b/b3/ofpe_logo.png/30px-ofpe_logo.png)](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00")[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Sets object heading. Angles are measured in degrees clockwise from north; the regular range goes from 0 to 360 (0° = N, 90° = E, 180° = S, 270° = W). Negative angles represent counter-clockwise angles.

    ⚠

    This command resets the object's [velocity](velocity "velocity") and [vectorUp](vectorUp "vectorUp")!

    ⓘ

    In *some* earlier titles (Operation Flashpoint?), this command was [LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting").

Multiplayer:
:   See the [Notes](#Notes) below

Problems:
:   * The effect is [LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting") when using setDir on a mine. Use a position modification to broadcast setDir's change (see [Example 4](#Example_4))
    * setting direction *after* position may lead to weird behaviours - see [Notes](#Notes)

Groups:
:   [Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")

### Syntax

Syntax:
:   object setDir heading

Parameters:
:   object: [Object](Object "Object")
:   heading: [Number](Number "Number")

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   myUnit setDir 45; // will set myUnit to face North-East

Example 2:
:   myUnit setDir -675; // will also set myUnit to face North-East (= 45-360-360)

Example 3:
:   MyUnit setDir 30;
    MyUnit <setFormDir> 30; // needed for AI to keep the given direction

Example 4:
:   // provided _myMine is local
    _myMine setDir 45;
    _myMine <setPosWorld> <getPosWorld> _myMine;
    // or
    [_myMine, 45] <remoteExec> ["setDir"];

Example 5:
:   // sets the direction of an object relative to a parent object's direction
    _child setDir (_parentDir [+](_) (_childDir <-> _parentDir));

### Additional Information

See also:
:   [getDir](getDir "getDir") [direction](direction "direction") [setFormDir](setFormDir "setFormDir") [setVectorDir](setVectorDir "setVectorDir") [setVectorDirAndUp](setVectorDirAndUp "setVectorDirAndUp")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=setDir&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Manny](offline_stub "User:Manny") - [c](offline_stub "Special:Contributions/Manny")
:   Posted on May 09, 2007 - 20:43 (UTC)
:   [![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")

    Though effects of this command remain local, you can do a [setPos*](setPosASL "setPosASL") afterwards to synchronize the direction on all machines in MP.

    myObj setDir 90;
    myObj <setPosASL> <getPosASL> myObj;

[.kju](offline_stub "User:.kju") - [c](offline_stub "Special:Contributions/.kju")
:   Posted on Apr 05, 2001 - 10:54 (UTC)
:   In Arma 2: Operation Arrowhead 1.59 the comment of Manny still holds true for [createVehicle](createVehicle "createVehicle")'d empty vehicles by the server.
    For the player object a local setDir alone is enough.

[Killzone_Kid](offline_stub "User:Killzone Kid") - [c](offline_stub "Special:Contributions/Killzone Kid")
:   Posted on Nov 25, 2013 - 11:47 (UTC)
:   In Arma 3, setDir affects [vectorUp](vectorUp "vectorUp"), [vectorDir](vectorDir "vectorDir") and [velocity](velocity "velocity") of the object it applied to. While this is not noticeable with stationary objects, a moving objects will have its orientation and velocity reset. So if you are planning on using setDir on a moving object, make sure you read the velocity value before and restore it after if you want the object to continue to move.

    _vel [=](a___b) <velocity> _object;
    _object setDir 45;
    _object <setVelocity> _vel;

    With orientation it is a bit more complicated. setDir resets [vectorUp](vectorUp "vectorUp") to [0,0,1] and changes [vectorDir](vectorDir "vectorDir") accordingly to accommodate set direction. If your object's [vectorUp](vectorUp "vectorUp") is not [0,0,1] and you want to keep it this way, then you have to use [setVectorDirAndUp](setVectorDirAndUp "setVectorDirAndUp") to change object's direction not setDir. This is also the reason why it is better to use [setVectorDirAndUp](setVectorDirAndUp "setVectorDirAndUp") instead of setDir on attached objects for a better control of object's orientation.

[Killzone_Kid](offline_stub "User:Killzone Kid") - [c](offline_stub "Special:Contributions/Killzone Kid")
:   Posted on Nov 27, 2013 - 23:09 (UTC)
:   Make sure you setDir BEFORE you set position. **Setting direction after set position could lead to unpredictable behaviour**. For example main part of the hospital building in Arma 3 can lose collision detection near both side entrances. AI will also get confused and will stop detecting obstacles if setDir is called after [setPos](setPos "setPos").

Retrieved from "<https://community.bistudio.com/wiki?title=setDir&oldid=373376>"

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
* [Command Group: Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")
* [Scripting Commands: Global Effect](offline_stub "Category:Scripting Commands: Global Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")