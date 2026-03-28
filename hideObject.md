From Bohemia Interactive Community

[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.06") [1.06](offline_stub "Category:Introduced with Arma 2 version 1.06")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Hide entity. Can be used on soldiers and vehicles, also on static objects.

Groups:
:   [Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")

### Syntax

Syntax:
:   hideObject object

Parameters:
:   object: [Object](Object "Object")

Return Value:
:   [Nothing](Nothing "Nothing")

### Alternative Syntax

Syntax:
:   object hideObject hidden

Parameters:
:   object: [Object](Object "Object")
:   hidden: [Boolean](Boolean "Boolean") - [true](true "true")->hidden; [false](false "false")->visible

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   hideObject unitName;

Example 2:
:   objectName hideObject <true>;

### Additional Information

See also:
:   [isObjectHidden](isObjectHidden "isObjectHidden") [hideObjectGlobal](hideObjectGlobal "hideObjectGlobal") [deleteCollection](deleteCollection "deleteCollection")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=hideObject&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Shuko](offline_stub "User:Shuko") - [c](offline_stub "Special:Contributions/Shuko")
:   Posted on Jul 15, 2010 - 20:00 (UTC)
:   This command will hide a unit, but he will still shoot enemies. Unit will be invisible, but weapon muzzle are visible.

[McHide](offline_stub "User:McHide") - [c](offline_stub "Special:Contributions/McHide")
:   Posted on Feb 04, 2011 - 08:13 (UTC)
:   Use MP framework to activate this command on all players from server or any other maschine

    _nic [=](a___b) [<nil>, mantohide, "per", rHideObject, <true>] <call> [RE](Arma_2__Multiplayer_Framework); // In A3 use hideObjectGlobal instead.

[DamonDaemon](offline_stub "User:DamonDaemon") - [c](offline_stub "Special:Contributions/DamonDaemon")
:   Posted on Feb 10, 2012 - 06:36 (UTC)
:   Hidden Vehicles still emit smoke/rotor blade dust and (probably) still emit engine sounds.
    Useful for creating objects the mission maker doesn't want to be seen, like Units that protect a certain Area (like a safe-zone) against teamkillers or enemy units.

[Benargee](offline_stub "User:Benargee") - [c](offline_stub "Special:Contributions/Benargee")
:   Posted on Oct 30, 2014 - 05:54 (UTC)
:   [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.33") [1.33](offline_stub "Category:Introduced with Arma 3 version 1.33 (page does not exist)")

    When used on player, it only has an effect on third person mode. First person [LOD](LOD "LOD") is still visible.

[DreadedEntity](offline_stub "User:DreadedEntity") - [c](offline_stub "Special:Contributions/DreadedEntity")
:   Posted on Jun 27, 2015 - 18:14 (UTC)
:   [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.45") [1.45](offline_stub "Category:Introduced with Arma 3 version 1.45 (page does not exist)")

    hideObject and [hideObjectGlobal](hideObjectGlobal "hideObjectGlobal") disable object collision in addition to rendering.
    (tested by hiding buildings and running through, driving through, flying through, and shooting through where the building used to be)

Retrieved from "<https://community.bistudio.com/wiki?title=hideObject&oldid=349468>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 2 version 1.06](offline_stub "Category:Introduced with Arma 2 version 1.06")
* [Arma 2: New Scripting Commands](offline_stub "Category:Arma 2: New Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")
* [Scripting Commands: Local Effect](offline_stub "Category:Scripting Commands: Local Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")