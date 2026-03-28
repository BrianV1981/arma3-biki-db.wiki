From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.50") [1.50](offline_stub "Category:Introduced with Arma 3 version 1.50")

Hover & click on the images for description

### Description

Description:
:   Returns unit's knowledge about target.

Groups:
:   [Object Detection](offline_stub "Category:Command Group: Object Detection")

### Syntax

Syntax:
:   unit targetKnowledge target

Parameters:
:   unit: [Object](Object "Object")
:   target: [Object](Object "Object")

Return Value:
:   [Array](Array "Array") with [knownByGroup, knownByUnit, lastSeen, lastThreat, side, errorMargin, position, ignoreTarget]

    * knownByGroup: [Boolean](Boolean "Boolean") - target known by group
    * knownByUnit: [Boolean](Boolean "Boolean") - target known by the unit
    * lastSeen: [Number](Number "Number") - last time the target was seen by the unit
    * lastThreat: [Number](Number "Number") - last time the target endangered the unit
    * side: [Side](Side "Side") - target side
    * errorMargin: [Number](Number "Number") - position error
    * position: [Position](Position "Position") - target position
    * [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.18") [2.18](offline_stub "Category:Introduced with Arma 3 version 2.18") ignoreTarget: [Boolean](Boolean "Boolean") - target is ignored ([ignoreTarget](ignoreTarget "ignoreTarget"))

### Examples

Example 1:
:   <private> _allInfo [=](a___b) _soldierOne targetKnowledge _jeepOne;
    _allInfo <params> ["_knownByGroup", "_knownByUnit", "_lastSeen", "_lastThreat", "_side", "_errorMargin", "_position", "_ignoreTarget"];

Example 2:
:   <private> _posError [=](a___b) (_soldierOne targetKnowledge _jeepOne) <select> 5;

### Additional Information

See also:
:   [knowsAbout](knowsAbout "knowsAbout") [targets](targets "targets") [targetsQuery](targetsQuery "targetsQuery") [nearTargets](nearTargets "nearTargets") [targetsAggregate](targetsAggregate "targetsAggregate") [reveal](reveal "reveal") [forgetTarget](forgetTarget "forgetTarget") [setTargetAge](setTargetAge "setTargetAge") [getHideFrom](getHideFrom "getHideFrom") [ignoreTarget](ignoreTarget "ignoreTarget")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=targetKnowledge&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=targetKnowledge&oldid=377833>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.50](offline_stub "Category:Introduced with Arma 3 version 1.50")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Object Detection](offline_stub "Category:Command Group: Object Detection")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")