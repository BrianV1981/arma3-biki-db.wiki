From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.60") [1.60](offline_stub "Category:Introduced with Arma 3 version 1.60")

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Orders the given unit or a group of units to suppress the given position or target (without radio messages, see [commandSuppressiveFire](commandSuppressiveFire "commandSuppressiveFire") is you need messages).

    * When an [Array](Array "Array") of units is passed as param, only units from the same [Group](Group "Group") as the first unit in array are considered.
    * The unit (units) starts firing at the given target or position random amount of shots (exact formula unknown, but seems to depend on amount of ammo unit has) after which it stops.
    * [currentCommand](currentCommand "currentCommand") shows "Suppress" and there is no way of stopping unit before it completes random amount of rounds.
    * If position is passed as target param, it stays fixed.
    * If object is passed as target param, it depends on what kind of object. If it is considered a proper target by the unit, it is tracked by the unit dynamically. If it is not, the position gets obtained via [getPosWorld](getPosWorld "getPosWorld"), which could be different from [PositionASL](Position#PositionASL "Position") of the object, and it is fixed even if the target is able to change position later.

Groups:
:   [Unit Control](offline_stub "Category:Command Group: Unit Control")

### Syntax

Syntax:
:   unit doSuppressiveFire target

Parameters:
:   unit: [Object](Object "Object") or [Array](Array "Array") of [Objects](Object "Object") - a single unit or array of units
:   target: [Object](Object "Object") or [PositionASL](Position#PositionASL "Position") - actual target or position of the target

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   _soldier doSuppressiveFire [1869.508,5760.962,0.000];

Example 2:
:   <units> <player> doSuppressiveFire <cursorTarget>;

### Additional Information

See also:
:   [suppressFor](suppressFor "suppressFor") [fire](fire "fire") [doFire](doFire "doFire") [commandFire](commandFire "commandFire") [canFire](canFire "canFire") [fireAtTarget](fireAtTarget "fireAtTarget") [forceWeaponFire](forceWeaponFire "forceWeaponFire") [commandArtilleryFire](commandArtilleryFire "commandArtilleryFire") [commandSuppressiveFire](commandSuppressiveFire "commandSuppressiveFire") [doArtilleryFire](doArtilleryFire "doArtilleryFire") [isManualFire](isManualFire "isManualFire")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=doSuppressiveFire&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=doSuppressiveFire&oldid=377829>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.60](offline_stub "Category:Introduced with Arma 3 version 1.60")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Unit Control](offline_stub "Category:Command Group: Unit Control")
* [Scripting Commands: Global Effect](offline_stub "Category:Scripting Commands: Global Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")