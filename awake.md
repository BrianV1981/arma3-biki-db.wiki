From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.08") [2.08](offline_stub "Category:Introduced with Arma 3 version 2.08")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Wakes up sleeping PhysX object or puts a PhysX object to sleep. In 2.10 this command can be used on corpses of type Man and has no effect on [alive](alive "alive") units. When unit gets killed it goes into ragdoll state for a short while, then the units get frozen and any simulation and collision is removed to save system resources. As a result, corpses do not react to their surrounding any more. Using this command will temporarily re-enable ragdoll state of a corpse to the same state it was when unit died. If this command is used in "enable/disable" sequence on a dead body, it gives the corpse a visible nudge (See example 3).

    ⓘ

    This command won't have lasting effect on vehicles as vehicles are actively simulated, but it works rather well on smaller PhysX enabled objects.

Groups:
:   [PhysX](offline_stub "Category:Command Group: PhysX")

### Syntax

Syntax:
:   object awake awake

Parameters:
:   object: [Object](Object "Object") - PhysX object or dead unit
:   awake: [Boolean](Boolean "Boolean") - [true](true "true") to awake the object, [false](false "false") - to put it to sleep

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   _object awake <false>;

Example 2:
:   Since 2.10:

    _deadUnit awake <true>;

Example 3:
:   Make corpse react to explosion (since 2.10):

    _deadUnit <addEventHandler> ["Explosion",
    {
    <params> ["_unit", "_damage"];
    <if> (_damage [<](a_less_b) 0.01) <exitWith> {};
    _unit awake <true>;
    _unit awake <false>;
    }];

### Additional Information

See also:
:   [isAwake](isAwake "isAwake") [addTorque](addTorque "addTorque") [addForce](addForce "addForce") [vectorModelToWorld](vectorModelToWorld "vectorModelToWorld") [vectorModelToWorldVisual](vectorModelToWorldVisual "vectorModelToWorldVisual") [selectionPosition](selectionPosition "selectionPosition")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=awake&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=awake&oldid=373886>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 2.08](offline_stub "Category:Introduced with Arma 3 version 2.08")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: PhysX](offline_stub "Category:Command Group: PhysX")
* [Scripting Commands: Local Effect](offline_stub "Category:Scripting Commands: Local Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")