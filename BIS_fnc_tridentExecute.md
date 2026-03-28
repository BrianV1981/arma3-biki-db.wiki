From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")

Hover & click on the images for description

### Description

Description:
:   Execute a code based on Trident relationship.

Execution:
:   [call](call "call")

Groups:
:   [Sides](offline_stub "Category:Function Group: Sides")

### Syntax

Syntax:
:   [side_1, side_2, codeFriendly, codeEnemy] call BIS_fnc_tridentExecute

Parameters:
:   side_1: [Side](Side "Side")
:   side_2: [Side](Side "Side")
:   codeFriendly: [Code](Code "Code") - code executed when sides are friendly. Arguments passed to the code are:

    * 0: [Side](Side "Side") - Side with higher score (when the score is even, side from param 0 is used)
    * 1: [Side](Side "Side") - Side with lower score (when the score is even, side from param 1 is used)
    * 2: [Boolean](Boolean "Boolean") - [true](true "true") when the sides are allied
:   codeEnemy: [Code](Code "Code") - code executed when sides are enemy

Return Value:
:   [Boolean](Boolean "Boolean") - [true](true "true") when the sides are allied

### Examples

Example 1:
:   [<west>, <east>, { <params> ["_higherScore", "_lowerScore", "_areAllied"] }] <call> BIS_fnc_tridentExecute;

### Additional Information

See also:
:   [BIS_fnc_tridentGetRelationship](BIS_fnc_tridentGetRelationship "BIS fnc tridentGetRelationship") [BIS_fnc_tridentHandleDamage](BIS_fnc_tridentHandleDamage "BIS fnc tridentHandleDamage") [BIS_fnc_tridentSetRelationship](BIS_fnc_tridentSetRelationship "BIS fnc tridentSetRelationship")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_tridentExecute&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_tridentExecute&oldid=348481>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.00](offline_stub "Category:Introduced with Arma 3 version 1.00")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Sides](offline_stub "Category:Function Group: Sides")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")