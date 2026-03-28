From Bohemia Interactive Community

[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.08") [1.08](offline_stub "Category:Introduced with Armed Assault version 1.08")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Sets a location's [side](Side "Side"). The default side is Unknown.

    ⚠

    To change a *unit*'s side, see [Notes](#Notes).

Groups:
:   [Sides](offline_stub "Category:Command Group: Sides")[Locations](offline_stub "Category:Command Group: Locations")

### Syntax

Syntax:
:   location setSide side

Parameters:
:   location: [Location](Location "Location")
:   side: [Side](Side "Side")

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   _myLocation setSide <resistance>;

### Additional Information

See also:
:   [Side](Side "Side") [side](side "side") [west](west "west") [east](east "east") [resistance](resistance "resistance") [civilian](civilian "civilian") [sideUnknown](sideUnknown "sideUnknown") [sideFriendly](sideFriendly "sideFriendly") [sideEnemy](sideEnemy "sideEnemy") [playerSide](playerSide "playerSide") [Side Relations](Side_Relations "Side Relations") [independent](independent "independent")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=setSide&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Ondřejkuzel](offline_stub "User:Ondřejkuzel (page does not exist)") - [c](offline_stub "Special:Contributions/Ondřejkuzel")
:   Posted on Dec 03, 2013 - 16:00 (UTC)
:   For units, vehicles you can use: _unitsArray <joinSilent> <createGroup> _side, e.g. in init: [[this](Magic_Variables#this_2)] <joinSilent> <createGroup> EAST; *described in the note below*

[Jtgibson](offline_stub "User:Jtgibson") - [c](offline_stub "Special:Contributions/Jtgibson")
:   Posted on Aug 06, 2009 - 19:05 (UTC)
:   This is a frequent question on OFPEC, but produced here because it was difficult to find an answer to. **setSide** does not work for men, vehicles, etc.: it is intended for locations (*i.e.*, territory). If you want to switch a unit's (*e.g.*, the player's) side in the middle of a battle, make the unit **[joinSilent](joinSilent "joinSilent")** a group on the given side instead. If you want the unit to become the group leader after joining, use **[selectLeader](selectLeader "selectLeader")**. I have not tested the idea of spawning a temporary unit of that side, assigning the player to that unit, setting the player as the leader, then deleting the original unit, but I don't see why it wouldn't work. (It begs the question why we don't have a setSide object function, though.)

Retrieved from "<https://community.bistudio.com/wiki?title=setSide&oldid=341632>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Armed Assault version 1.08](offline_stub "Category:Introduced with Armed Assault version 1.08")
* [ArmA: Armed Assault: New Scripting Commands](offline_stub "Category:ArmA: Armed Assault: New Scripting Commands")
* [ArmA: Armed Assault: Scripting Commands](offline_stub "Category:ArmA: Armed Assault: Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Sides](offline_stub "Category:Command Group: Sides")
* [Command Group: Locations](offline_stub "Category:Command Group: Locations")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")