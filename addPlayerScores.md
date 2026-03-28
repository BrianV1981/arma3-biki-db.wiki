From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.62") [1.62](offline_stub "Category:Introduced with Arma 3 version 1.62")

[SEServer](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   MP server only: Adds player score.

    |  |  |  |  |  |  |
    | --- | --- | --- | --- | --- | --- |
    | Kill Type | infantry | soft | armor | air | killed |
    | Score Points | 1 | 2 | 3 | 5 | -1 |

Groups:
:   [Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")[Multiplayer](offline_stub "Category:Command Group: Multiplayer")

### Syntax

Syntax:
:   unit addPlayerScores values

Parameters:
:   unit: [Object](Object "Object")
:   values: [Array](Array "Array") with [killsInfantry, killsSoft, killsArmor, killsAir, score]

    * killsInfantry: [Number](Number "Number") - number of infantry units killed
    * killsSoft: [Number](Number "Number") - number of soft vehicles killed
    * killsArmor: [Number](Number "Number") - number of armored vehicles killed
    * killsAir: [Number](Number "Number") - number of air vehicles killed
    * score: [Number](Number "Number") - total score

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   <player> addPlayerScores [0, 1, 0, 0, 1];

### Additional Information

See also:
:   [addScore](addScore "addScore") [addScoreSide](addScoreSide "addScoreSide") [getPlayerScores](getPlayerScores "getPlayerScores") [score](score "score") [scoreSide](scoreSide "scoreSide")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=addPlayerScores&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Beno 83au](offline_stub "User:Beno 83au") - [c](offline_stub "Special:Contributions/Beno 83au")
:   Posted on May 02, 2017 - 01:48 (UTC)
:   As this command will add the given number to a player's score, a little bit of thought needs to be given to friendly-fire if it is for something like a deathmatch or a FFA, due to friendly-fire incurring negative points.
    So to counter this just add 2 points every time a player kills a unit from the same side:

    <player> addPlayerScores [2, 0, 0, 0, 0];

    The 2 points will add 1 point to counter the negative friendly-fire point and 1 point to add correctly to the score.

Retrieved from "<https://community.bistudio.com/wiki?title=addPlayerScores&oldid=376997>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.62](offline_stub "Category:Introduced with Arma 3 version 1.62")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")
* [Command Group: Multiplayer](offline_stub "Category:Command Group: Multiplayer")
* [Scripting Commands: Server Execution](offline_stub "Category:Scripting Commands: Server Execution")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")