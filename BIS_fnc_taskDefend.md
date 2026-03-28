From Bohemia Interactive Community

[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Group will man nearby static defenses within a 100 metre radius of the defense position and guard the position. Some units will man weapons, others will patrol and the remainder will sit on the ground.

Execution:
:   [call](call "call")

Groups:
:   [Tasks](offline_stub "Category:Function Group: Tasks")

### Syntax

Syntax:
:   [group, position] call BIS_fnc_taskDefend

Parameters:
:   group: [Group](Group "Group")
:   position: [Array](Array "Array") in format [Position](Position "Position")

Return Value:
:   [Boolean](Boolean "Boolean")

### Examples

Example 1:
:   [<group> <player>, <getPosATL> <leader> <player>] <call> BIS_fnc_taskDefend;

### Additional Information

See also:
:   [Functions Library](Functions_Library "Functions Library") [BIS_fnc_taskAttack](BIS_fnc_taskAttack "BIS fnc taskAttack") [BIS_fnc_taskPatrol](BIS_fnc_taskPatrol "BIS fnc taskPatrol")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_taskDefend&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Preacher](offline_stub "User:Preacher (page does not exist)") - [c](offline_stub "Special:Contributions/Preacher")
:   Posted on Dec 20, 2009 - 12:00 (UTC)
:   The easiest way to use this function is to create a group, then add the following code to the group leader's init field:

    [<group> [this](Magic_Variables#this_2), <getPosATL> [this](Magic_Variables#this_2)] <call> BIS_fnc_taskDefend;

[McHide](offline_stub "User:McHide") - [c](offline_stub "Special:Contributions/McHide")
:   Posted on Dec 09, 2009 - 01:59 (UTC)
:   The **more correct way** is to:

    1. Place function module on map (Arma 2 only)
    2. Make one waypoint for group and put this code in Waypoints On.Act. field

       [<group> [this](Magic_Variables#this_2), <getPosATL> [this](Magic_Variables#this_2)] <call> BIS_fnc_taskDefend;

       * You can use triggers for this function too, but your groups must be named

         { [[_x](Magic_Variables#x), <getPosATL> <leader> [_x](Magic_Variables#x)] <call> BIS_fnc_taskDefend } <forEach> [grpName1, grpName2];

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_taskDefend&oldid=325114>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 2 version 1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")
* [Arma 2: New Functions](offline_stub "Category:Arma 2: New Functions")
* [Arma 2: Functions](offline_stub "Category:Arma 2: Functions")
* [Arma 2: Operation Arrowhead: Functions](offline_stub "Category:Arma 2: Operation Arrowhead: Functions")
* [Take On Helicopters: Functions](offline_stub "Category:Take On Helicopters: Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Tasks](offline_stub "Category:Function Group: Tasks")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")