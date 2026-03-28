From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.70") [1.70](offline_stub "Category:Introduced with Arma 3 version 1.70")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Retrieves list of given unit targets matching specified filter. If the filter is not specified, all targets are returned.

    ⓘ

    If a unit is provided, the unit itself will be excluded from results. If a group is provided, its units will be excluded (even if renegades).

Groups:
:   [Object Detection](offline_stub "Category:Command Group: Object Detection")

### Syntax

Syntax:
:   unitOrGroup targets [enemyOnly, maxDistance, sides, maxAge, alternateCenter]

Parameters:
:   unitOrGroup: [Object](Object "Object") or [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.12") [2.12](offline_stub "Category:Introduced with Arma 3 version 2.12") [Group](Group "Group") - unit or group which target knowledge is retrieved
:   enemyOnly: [Boolean](Boolean "Boolean") - (Optional, default [false](false "false")) [true](true "true") to include only enemy targets, [false](false "false") to include all targets
:   maxDistance: [Number](Number "Number") - (Optional, default -1) maximum **2D** distance based on target's expected position; use 0 to ignore the filter
:   sides: [Array](Array "Array") of [Sides](Side "Side") - (Optional, default []) array of accepted sides; use [] to ignore the side filter
:   maxAge: [Number](Number "Number") - (Optional, default 0) max. target age, targets that are known to unit for longer than maxAge are ignored; use 0 to ignore the maxAge filter
:   alternateCenter: [Array](Array "Array") - (Optional, default *unitOrGroup*'s position) alternate (2D or 3D) position used for **2D** distance check

Return Value:
:   [Array](Array "Array") - *unitOrGroup*'s targets matching the criteria

### Examples

Example 1:
:   <private> _targets [=](a___b) _unit targets [<false>, 300, [<east>, <sideEnemy>]]; // all targets of east or renegade side in 300m

Example 2:
:   <private> _targets [=](a___b) _unit targets [<true>, 300]; // enemy targets in 300m

Example 3:
:   <private> _targets [=](a___b) _unit targets []; // all targets

### Additional Information

See also:
:   [targetsQuery](targetsQuery "targetsQuery") [nearTargets](nearTargets "nearTargets") [targetsAggregate](targetsAggregate "targetsAggregate") [targetKnowledge](targetKnowledge "targetKnowledge") [knowsAbout](knowsAbout "knowsAbout") [reveal](reveal "reveal") [forgetTarget](forgetTarget "forgetTarget") [setTargetAge](setTargetAge "setTargetAge") [getHideFrom](getHideFrom "getHideFrom") [side](side "side")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=targets&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=targets&oldid=377208>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.70](offline_stub "Category:Introduced with Arma 3 version 1.70")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Object Detection](offline_stub "Category:Command Group: Object Detection")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")