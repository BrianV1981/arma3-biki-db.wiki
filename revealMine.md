From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Sets given mine as known to the side. (Knowledge about a mine is always shared across all units in a side.)

Groups:
:   [Mines](offline_stub "Category:Command Group: Mines")

### Syntax

Syntax:
:   side revealMine mine

Parameters:
:   side: [Side](Side "Side")
:   mine: [Object](Object "Object")

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   <west> revealMine _mine;

### Additional Information

See also:
:   [allMines](allMines "allMines") [detectedMines](detectedMines "detectedMines") [mineDetectedBy](mineDetectedBy "mineDetectedBy") [createMine](createMine "createMine") [mineActive](mineActive "mineActive")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=revealMine&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

:   Posted on 2017-09-10 - 21:59 (UTC)

[AgentRev](offline_stub "User:AgentRev")
:   Manual mine detection introduced in A3 v1.76 can be overridden with something like this:

    0 <spawn>
    {
    <while> {<true>} <do>
    {
    <if> ("MineDetector" <in> <items> <player>) <then>
    {
    {
    <if> (<mineActive> [_x](Magic_Variables#x) [&&](a____b) [!](__a)([_x](Magic_Variables#x) <mineDetectedBy> <playerSide>)) <then>
    {
    <playerSide> revealMine [_x](Magic_Variables#x);
    };
    } <forEach> (<player> <nearObjects> ["MineBase", 10]);
    <uiSleep> 0.1;
    }
    <else>
    {
    <uiSleep> 3;
    };
    };
    };

Retrieved from "<https://community.bistudio.com/wiki?title=revealMine&oldid=369185>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Mines](offline_stub "Category:Command Group: Mines")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")