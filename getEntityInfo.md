From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.18") [2.18](offline_stub "Category:Introduced with Arma 3 version 2.18")

Hover & click on the images for description

### Description

Description:
:   Returns various properties for the given entity. Most properties should be checked where entity is [local](local "local")

Groups:
:   [Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")

### Syntax

Syntax:
:   getEntityInfo entity

Parameters:
:   entity: [Object](Object "Object")

Return Value:
:   [Array](Array "Array") with [isMan, isAnimal, isDeadSet, deadSetTime, lastEntityCausingDamage, lastDamageTime, isUpsideDown, upsideDownTime, isStopped, canFloat, hasTerminalOpened, isWeaponholder, isWreck, isSmoking, isSetForDeletion]

    * 0 - isMan: [Boolean](Boolean "Boolean") - [true](true "true") if the entity is a man
    * 1 - isAnimal: [Boolean](Boolean "Boolean") - [true](true "true") if the entity is an animal
    * 2 - isDeadSet: [Boolean](Boolean "Boolean") - [true](true "true") if the entity has dead flag set. Often has the same value as ![alive](alive "alive"), but is not the same, as [alive](alive "alive") checks the total damage.
    * 3 - deadSetTime: [Number](Number "Number") - for how long the entity was dead
    * 4 - lastEntityCausingDamage: [Object](Object "Object") - [objNull](objNull "objNull") or the entity that last caused damage to this entity. Is not the same as the killer but could be the same. Killed entity might not have this set either. The entity does not have to be dead in order to have last entity that caused damage assigned.
    * 5 - lastDamageTime: [Number](Number "Number") - how long ago was *lastEntityCausingDamage* assigned
    * 6 - isUpsideDown: [Boolean](Boolean "Boolean") - [true](true "true") if the entity is upside down. The engine considers this to be <vectorUp> ent <select> 2 [<](a_less_b) 0.3
    * 7 - upsideDownTime: [Number](Number "Number") - how long the entity was upside down.
    * 8 - isStopped: [Boolean](Boolean "Boolean") - [true](true "true") when the entity does not need to be actively simulated.
    * 9 - canFloat: [Boolean](Boolean "Boolean") - [true](true "true") if the entity is able to float on water.
    * 10 - hasTerminalOpened: [Boolean](Boolean "Boolean") - [true](true "true") if the UAV terminal is opened for the given entity.
    * 11 - isWeaponholder: [Boolean](Boolean "Boolean") - [true](true "true") if the entity is weaponholder.
    * 12 - isWreck: [Boolean](Boolean "Boolean") - [true](true "true") if the entity is wreck.
    * 13 - isSmoking: [Boolean](Boolean "Boolean") - [true](true "true") if the entity has smoke and fire destruction effect active.
    * 14 - isSetForDeletion: [Boolean](Boolean "Boolean") - [true](true "true") if the entity was set for deletion, but is not yet removed from the simulation. Simple Object is supported.

    ⓘ

    In multiplayer, following values update properly only when entity is [local](local "local"):

    * lastEntityCausingDamage
    * lastDamageTime
    * isStopped

    Other values are either static or update depending on how your client sees the entity right now.

    Timer values are never exact between clients and vary slightly depending on latency, JIP clients end up with large timer values close to game's [time](time "time") but get normal once associated value changes again:

    * deadSetTime
    * lastDamageTime
    * upsideDownTime

### Alternative Syntax

Syntax:
:   entity getEntityInfo index

Parameters:
:   entity: [Object](Object "Object")
:   index: [Number](Number "Number") - property index (see [main syntax](offline_stub "Syntax 1 (page does not exist)"))

Return Value:
:   [Anything](Anything "Anything") - depends on the requested property, or [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   <private> _entityInfo [=](a___b) getEntityInfo ent1;
    _entityInfo <params> [
    "_isMan",
    "_isAnimal",
    "_isDeadSet",
    "_deadSetTime",
    "_lastEntityCausingDamage",
    "_lastDamageTime",
    "_isUpsideDown",
    "_upsideDownTime",
    "_isStopped",
    "_canFloat",
    "_hasTerminalOpened",
    "_isWeaponholder",
    "_isWreck",
    "_isSmoking",
    "_isSetForDeletion"
    ];

Example 2:
:   <private> _isMan [=](a___b) ent1 getEntityInfo 0;

### Additional Information

See also:
:   [cursorObject](cursorObject "cursorObject") [cursorTarget](cursorTarget "cursorTarget") [createSimpleObject](createSimpleObject "createSimpleObject") [getObjectType](getObjectType "getObjectType") [getObjectTextures](getObjectTextures "getObjectTextures") [objectParent](objectParent "objectParent") [setVelocityTransformation](setVelocityTransformation "setVelocityTransformation") [getUnitFreefallInfo](getUnitFreefallInfo "getUnitFreefallInfo") [getModelInfo](getModelInfo "getModelInfo") [getShotInfo](getShotInfo "getShotInfo") [getRespawnVehicleInfo](getRespawnVehicleInfo "getRespawnVehicleInfo")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=getEntityInfo&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=getEntityInfo&oldid=377880>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 2.18](offline_stub "Category:Introduced with Arma 3 version 2.18")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")