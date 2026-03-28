From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")

Hover & click on the images for description

### Description

Description:
:   Return config side number.

    * 0 = [opfor](opfor "opfor") ([east](east "east"))
    * 1 = [blufor](blufor "blufor") ([west](west "west"))
    * 2 = [independent](independent "independent") ([resistance](resistance "resistance"))
    * 3 = [civilian](civilian "civilian")
    * 4 = [sideUnknown](sideUnknown "sideUnknown")
    * 5 = [sideEnemy](sideEnemy "sideEnemy")
    * 6 = [sideFriendly](sideFriendly "sideFriendly")
    * 7 = [sideLogic](sideLogic "sideLogic")
    * 8 = [sideEmpty](sideEmpty "sideEmpty")
    * 9 = [sideAmbientLife](sideAmbientLife "sideAmbientLife")

Execution:
:   [call](call "call")

Groups:
:   [Sides](offline_stub "Category:Function Group: Sides")

### Syntax

Syntax:
:   testedSide call BIS_fnc_sideID

Parameters:
:   testedSide: [Side](Side "Side") - the tested side (west, east, etc.)

Return Value:
:   [Number](Number "Number")

### Examples

Example 1:
:   <west> <call> BIS_fnc_sideID; // returns 1

Example 2:
:   <hint> <format> ["Your side (%1) ID is %2", <playerSide>, <playerSide> <call> BIS_fnc_sideID];

### Additional Information

See also:
:   [BIS_fnc_sideType](BIS_fnc_sideType "BIS fnc sideType") [side](side "side") [countSide](countSide "countSide") [CfgVehicles side value](CfgVehicles_Config_Reference#side "CfgVehicles Config Reference") [Side](Side "Side") [playerSide](playerSide "playerSide") [west](west "west") [east](east "east") [resistance](resistance "resistance") [civilian](civilian "civilian") [sideLogic](sideLogic "sideLogic") [sideFriendly](sideFriendly "sideFriendly") [sideEnemy](sideEnemy "sideEnemy") [sideUnknown](sideUnknown "sideUnknown") [sideEmpty](sideEmpty "sideEmpty") [sideAmbientLife](sideAmbientLife "sideAmbientLife") [Side Relations](Side_Relations "Side Relations")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_sideID&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_sideID&oldid=341625>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Sides](offline_stub "Category:Function Group: Sides")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")