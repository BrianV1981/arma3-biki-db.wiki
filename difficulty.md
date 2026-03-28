From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.56") [0.56](offline_stub "Category:Introduced with Arma 3 version 0.56")

Hover & click on the images for description

### Description

Description:
:   Returns high-level selected difficulty mode.

Groups:
:   [Difficulty](offline_stub "Category:Command Group: Difficulty")

### Syntax

Syntax:
:   difficulty

Return Value:
:   [Number](Number "Number") - Can be one of:

    * 0 (Recruit)
    * 1 (Regular)
    * 2 (Veteran)
    * 3 (Elite)

### Examples

Example 1:
:   <if> (difficulty [==](a____b) 0) <then>
    {
    <hint> "You will need to follow my lead - read the Field Manual!";
    };

Example 2:
:   [![](/wikidata/images/thumb/f/f0/Difficulty.jpg/400px-Difficulty.jpg)](offline_stub)

    Note: "Insane" is a modded difficulty

    The command returns the index of selected difficulty as they appear in *CfgDifficulties*:

    <hint> <str> difficulty; //Result: 4

### Additional Information

See also:
:   [difficultyOption](difficultyOption "difficultyOption") [Arma 3: Difficulty Settings](Arma_3__Difficulty_Settings "Arma 3: Difficulty Settings") [missionDifficulty](missionDifficulty "missionDifficulty")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=difficulty&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[POLPOX](offline_stub "User:POLPOX") - [c](offline_stub "Special:Contributions/POLPOX")
:   Posted on Aug 22, 2023 - 06:31 (UTC)
:   The return value can be overwritten by the [forcedDifficulty](Arma_3__Server_Config_File "Arma 3: Server Config File") by the server if it is a MP session.

Retrieved from "<https://community.bistudio.com/wiki?title=difficulty&oldid=353045>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 0.56](offline_stub "Category:Introduced with Arma 3 version 0.56")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Difficulty](offline_stub "Category:Command Group: Difficulty")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")