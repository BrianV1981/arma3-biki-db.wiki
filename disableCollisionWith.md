From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Disable collision between provided objects. The collision is always disabled for both objects in the arguments.

    ⚠

    * this command does not disable collision between PhysX objects
    * this command has to be executed where objects are [local](Multiplayer_Scripting#Locality "Multiplayer Scripting"), and as long as they do not change locality, the effect of this command will be global:
      + if the two objects are not local to the same computer, then it has to be executed on both computers to achieve the desired effect
      + if one or both objects change locality, the command needs to be executed again on the new [owner](owner "owner")'s machine(s) to maintain the effect
    * the feature works by having an object registering a reference to the other object; this command stores such reference on both objects - see [Example 3](#Example_3)

Groups:
:   [Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")

### Syntax

Syntax:
:   vehicle1 disableCollisionWith vehicle2

Parameters:
:   vehicle1: [Object](Object "Object")
:   vehicle2: [Object](Object "Object")

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   <player> disableCollisionWith myWall;

Example 2:
:   [_veh1, _veh2] <remoteExecCall> ["disableCollisionWith", 0, _veh1];

Example 3:
:   // this command stores a reference to the other object on both arguments:
    _obj1 disableCollisionWith _obj2; // _obj1 has a reference to _obj2, disabling collision with it
    // _obj2 has a reference to _obj1, disabling collision with it
    // only one reference is required to disable collision, allowing more than one disabled collision
    _obj1 disableCollisionWith _obj3; // _obj1 has a reference to _obj3, disabling collision with it
    // _obj2 has a reference to _obj1, disabling collision with it
    // _obj3 has a reference to _obj1, disabling collision with it
    // factually, _obj1 has collisions disabled with _obj2 and _obj3
    // note that _obj1 collision can be changed without using the command on it directly
    _obj2 disableCollisionWith _obj3; // _obj1 has no more reference to _obj3 and can collide with it
    // _obj2 has a reference to _obj3, disabling collision with it
    // _obj3 has a reference to _obj2, disabling collision with it

### Additional Information

See also:
:   [collisionDisabledWith](collisionDisabledWith "collisionDisabledWith") [enableCollisionWith](enableCollisionWith "enableCollisionWith") [setPhysicsCollisionFlag](setPhysicsCollisionFlag "setPhysicsCollisionFlag")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=disableCollisionWith&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Ranwer](offline_stub "User:Ranwer (page does not exist)") - [c](offline_stub "Special:Contributions/Ranwer")
:   Posted on Apr 04, 2015 - 12:03 (UTC)
:   disableCollisionWith is basically a script that when you apply it to an object, and your unit can go through it like a ghost. However, if you wish the object to be solid again, you may wish to use [enableCollisionWith](enableCollisionWith "enableCollisionWith").
      
    An example for this is:

    // name of unit in editor such as player1
    // name of object in editor such as barrel1
    barrel1 disableCollisionWith player1;
    // to make the barrel solid again, do this as vice versa if you know what you are doing!
    barrel1 <enableCollisionWith> player1;

    On a side note: this can come in handy a lot if you want a unit to sit on the back of a car or on top of a container

[bloodwyn1756](offline_stub "User:Bloodwyn1756") - [c](offline_stub "Special:Contributions/bloodwyn1756")
:   Posted on May 29, 2018 - 06:58 (UTC)
:   This command does not disable the roadway LOD.

Retrieved from "<https://community.bistudio.com/wiki?title=disableCollisionWith&oldid=370442>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")
* [Scripting Commands: Global Effect](offline_stub "Category:Scripting Commands: Global Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")