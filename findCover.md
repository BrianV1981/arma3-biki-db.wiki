From Bohemia Interactive Community

[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Returns the object around where the unit finds cover. The minDist, visibilityPosition and ignoreObject parameters are optional.

    ⚠

    Not implemented in Arma 2 and later titles (always returns [objNull](objNull "objNull")).

Groups:
:   [Broken Commands](offline_stub "Category:Command Group: Broken Commands")

### Syntax

Syntax:
:   object findCover [position, hidePosition, maxDist, minDist, visibilityPosition, ignoreObject]

Parameters:
:   object: [Object](Object "Object")
:   position: [Position](Position "Position")
:   hidePosition: [PositionATL](Position#PositionATL "Position") - [getHideFrom](getHideFrom "getHideFrom")-like position from which the unit should hide
:   maxDist: [Number](Number "Number")
:   minDist: [Number](Number "Number") - (Optional)
:   visibilityPosition: [Position](Position "Position") - (Optional) used to select cover that unit can see in that direction from
:   ignoreObject: [Object](Object "Object") - (Optional) ignore this object in visibility check

Return Value:
:   [Object](Object "Object") - always [objNull](objNull "objNull")

### Examples

Example 1:
:   unit1 findCover [<ASLToATL> <aimPos> unit2, 30];

### Additional Information

See also:
:   [getHideFrom](getHideFrom "getHideFrom") [setHideBehind](setHideBehind "setHideBehind") [isHidden](isHidden "isHidden")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=findCover&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[SnowSky](offline_stub "User:SnowSky") - [c](offline_stub "Special:Contributions/SnowSky")
:   Posted on Jul 04, 2015 - 22:01 (UTC)
:   An alternative function in Arma 3 might be [BIS_fnc_findSafePos](BIS_fnc_findSafePos "BIS fnc findSafePos").

Retrieved from "<https://community.bistudio.com/wiki?title=findCover&oldid=377600>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Armed Assault version 1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")
* [ArmA: Armed Assault: New Scripting Commands](offline_stub "Category:ArmA: Armed Assault: New Scripting Commands")
* [ArmA: Armed Assault: Scripting Commands](offline_stub "Category:ArmA: Armed Assault: Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Broken Commands](offline_stub "Category:Command Group: Broken Commands")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")