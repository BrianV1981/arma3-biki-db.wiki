From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.18") [2.18](offline_stub "Category:Introduced with Arma 3 version 2.18")

Hover & click on the images for description

### Description

Description:
:   Returns various properties for the given shot.

Groups:
:   [Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")

### Syntax

Syntax:
:   getShotInfo shot

Parameters:
:   shot: [Object](Object "Object") - shot projectile

Return Value:
:   [Array](Array "Array") with [effectiveTimeToLive, fuseDistanceLeft, timeToExplosion, triggerIsForced, shownTracer, isReal, isSubmunitionTriggered, isSetForDeletion, shotParent, shotInstigator]

    * 0 - effectiveTimeToLive: [Number](Number "Number") - how much more shot has to live.
    * 1 - fuseDistanceLeft: [Number](Number "Number") - how long shot has to travel more to get fused (undebarrel grenade for example).
    * 2 - timeToExplosion: [Number](Number "Number") - how long before shot fuse explodes (hand grenade for example) [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.20") [2.20](offline_stub "Category:Introduced with Arma 3 version 2.20") works on mines too.
    * 3 - triggerIsForced: [Boolean](Boolean "Boolean") - [true](true "true") if shot ammo was triggered with [triggerAmmo](triggerAmmo "triggerAmmo").
    * 4 - shownTracer: [Boolean](Boolean "Boolean") - [true](true "true") if the shot shown as tracer.
    * 5 - isReal: [Boolean](Boolean "Boolean") - [true](true "true") if the shot is considered in damage events.
    * 6 - isSubmunitionTriggered: [Boolean](Boolean "Boolean") - [true](true "true") if the shot contains submunition and it is triggered.
    * 7 - isSetForDeletion: [Boolean](Boolean "Boolean") - [true](true "true") if the shot is already set for deletion but not yet removed from the scene.
    * 8 - [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.22") [2.22](offline_stub "Category:Introduced with Arma 3 version 2.22") shotParent: [Object](Object "Object") - the vehicle that produced shot.
    * 9 - [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.22") [2.22](offline_stub "Category:Introduced with Arma 3 version 2.22") shotInstigator: [Object](Object "Object") - the person who pulled the trigger.

### Alternative Syntax

Syntax:
:   shot getShotInfo index

Parameters:
:   shot: [Object](Object "Object") - shot projectile
:   index: [Number](Number "Number") - property index (see main syntax, for example 1 for fuseDistanceLeft)

Return Value:
:   [Anything](Anything "Anything") - depends on the requested property, or [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   <private> _shotInfo [=](a___b) getShotInfo shot1;

Example 2:
:   <private> _fuseDistanceLeft [=](a___b) shot1 getShotInfo 1;

### Additional Information

See also:
:   [getShotParents](getShotParents "getShotParents") [missileTarget](missileTarget "missileTarget") [triggerAmmo](triggerAmmo "triggerAmmo") [getObjectType](getObjectType "getObjectType") [getObjectTextures](getObjectTextures "getObjectTextures") [objectParent](objectParent "objectParent") [setVelocityTransformation](setVelocityTransformation "setVelocityTransformation") [getUnitFreefallInfo](getUnitFreefallInfo "getUnitFreefallInfo") [getEntityInfo](getEntityInfo "getEntityInfo") [getModelInfo](getModelInfo "getModelInfo")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=getShotInfo&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=getShotInfo&oldid=377707>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 2.18](offline_stub "Category:Introduced with Arma 3 version 2.18")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")