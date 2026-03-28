From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.58") [1.58](offline_stub "Category:Introduced with Arma 3 version 1.58")

Hover & click on the images for description

### Description

Description:
:   Checks specific difficulty settings of the current user.
    Difficulty flag names can be found in the CfgDifficultyPresets config class or in [ArmA profile](server.armaprofile "server.armaprofile") file under class DifficultyPresets/xxx/Options (xxx being Recruit, Regular or Veteran).
    This command replaces [difficultyEnabled](difficultyEnabled "difficultyEnabled") as many options have multiple values and former command only provided [Boolean](Boolean "Boolean") return.

Groups:
:   [Difficulty](offline_stub "Category:Command Group: Difficulty")

### Syntax

Syntax:
:   difficultyOption optionName

Parameters:
:   optionName: [String](String "String") - difficulty option name; one of:

    * reducedDamage
    * groupIndicators
    * friendlyTags
    * enemyTags
    * detectedMines
    * commands
    * waypoints
    * weaponInfo
    * stanceIndicator
    * staminaBar
    * weaponCrosshair
    * visionAid
    * thirdPersonView
    * cameraShake
    * scoreTable
    * deathMessages
    * vonID
    * mapContent
    * autoReport
    * multipleSaves

Return Value:
:   [Number](Number "Number")

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.14") [2.14](offline_stub "Category:Introduced with Arma 3 version 2.14")

### Alternative Syntax

Syntax:
:   difficultyOption array

Parameters:
:   array: [Array](Array "Array") - any array, could be empty array []

Return Value:
:   [Array](Array "Array") - array of all options and current values in format [["Option1", value1], ...["OptionN", valueN]]

### Examples

Example 1:
:   <hint> <str> (difficultyOption "friendlyTags");

Example 2:
:   Remember last [cameraView](cameraView "cameraView") per vehicle:

    <player> <addEventHandler> ["GetOutMan", {
    <params> ["_unit", "", "_vehicle"];
    _unit <setVariable> [_vehicle <call> <BIS_fnc_netId>, <cameraView>];
    }];
    <player> <addEventHandler> ["GetInMan", {
    <if> (difficultyOption "thirdPersonView" [==](a____b) 2) <then> {
    <params> ["_unit", "", "_vehicle"];
    _unit <switchCamera> (_unit <getVariable> [_vehicle <call> <BIS_fnc_netId>, "INTERNAL"]);
    };
    }];

### Additional Information

See also:
:   [difficulty](difficulty "difficulty") [difficultyEnabledRTD](difficultyEnabledRTD "difficultyEnabledRTD") [Arma 3: Difficulty Settings](Arma_3__Difficulty_Settings "Arma 3: Difficulty Settings") [missionDifficulty](missionDifficulty "missionDifficulty")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=difficultyOption&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=difficultyOption&oldid=369140>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.58](offline_stub "Category:Introduced with Arma 3 version 1.58")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Difficulty](offline_stub "Category:Command Group: Difficulty")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")