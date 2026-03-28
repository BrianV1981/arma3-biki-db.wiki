From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.16") [1.16](offline_stub "Category:Introduced with Arma 3 version 1.16")

Hover & click on the images for description

### Description

Description:
:   Handle repeated curator challenges.
    When rewards defined in the argument are exceeded, refilling points bar fill be offered instead. Number of challenges can be retrieved by

Execution:
:   [call](call "call")

Groups:
:   [CuratorChallenges](offline_stub "Category:Function Group: CuratorChallenges")

### Syntax

Syntax:
:   [curator,input,taskState]] call BIS_fnc_finishCuratorChallenge

Parameters:
:   curator [Object](Object "Object") - curator
:   input [Array](Array "Array") - array in format:

    * 0: [String](String "String") - Challenge class name
    * 1: [Object](Object "Object") - Curator
:   taskState [String](String "String") - task state, can be:

    * "SUCCEEDED"
    * "FAILED"
    * "CANCELED"
    * "ASSIGNED"

Return Value:
:   [Boolean](Boolean "Boolean")

### Examples

Example 1:
:   [BIS_curator,["DestroyVehicle",BIS_curator],"SUCCEEDED"] <call> BIS_fnc_finishCuratorChallenge;
    _number [=](a___b) BIS_curator <getVariable> "DestroyVehicle";

### Additional Information

See also:
:   [Arma 3: Curator](Arma_3__Curator "Arma 3: Curator") [BIS_fnc_formatCuratorChallengeObjects](BIS_fnc_formatCuratorChallengeObjects "BIS fnc formatCuratorChallengeObjects") [BIS_fnc_manageCuratorChallenges](BIS_fnc_manageCuratorChallenges "BIS fnc manageCuratorChallenges") [BIS_fnc_addCuratorChallenge](BIS_fnc_addCuratorChallenge "BIS fnc addCuratorChallenge")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_finishCuratorChallenge&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_finishCuratorChallenge&oldid=349249>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.16](offline_stub "Category:Introduced with Arma 3 version 1.16")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: CuratorChallenges](offline_stub "Category:Function Group: CuratorChallenges")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")