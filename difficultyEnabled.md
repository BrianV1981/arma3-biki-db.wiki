From Bohemia Interactive Community

[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.05") [1.05](offline_stub "Category:Introduced with Armed Assault version 1.05")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Checks specific difficulty settings of the current user. Difficulty flag names can be found in the [ArmA profile](server.armaprofile "server.armaprofile") file under class Difficulties/xxx/Flags (xxx being regular or veteran).

Multiplayer:
:   This command checks the difficulty flags of the computer (client/server) where it is executed.

    [![Arma 3](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/48px-Arma_3_logo_black.png)](offline_stub "Arma 3")

    This command is **deprecated since Arma 3 v1.58**. Since this version it always returns false. Use [difficultyOption](difficultyOption "difficultyOption") instead.

    See [Arma 3 Difficulty Overhaul](Arma_3__Difficulty_Settings#Difficulty_Overhaul "Arma 3: Difficulty Settings") for further details.

    * Stress damage is a separate difficulty setting. There are two dedicated commands for it:
      + [enableStressDamage](enableStressDamage "enableStressDamage")
      + [isStressDamageEnabled](isStressDamageEnabled "isStressDamageEnabled")
    * Auto trim is also a separate difficulty setting. There are also two dedicated commands for it:
      + [enableAutoTrimRTD](enableAutoTrimRTD "enableAutoTrimRTD")
      + [isAutoTrimOnRTD](isAutoTrimOnRTD "isAutoTrimOnRTD")

Groups:
:   [Difficulty](offline_stub "Category:Command Group: Difficulty")

### Syntax

Syntax:
:   difficultyEnabled flagName

Parameters:
:   flagName: [String](String "String") - difficulty flag name. Following values are available:  
    Arma 3 Flags

    * 3rdPersonView
    * armor
    * autoAim
    * autoGuideAT
    * autoSpot
    * autoTrimEnabled
    * cameraShake
    * clockIndicator
    * deathMessages
    * enemyTag
    * extendetInfoType
    * friendlyTag
    * hud
    * hudGroupInfo
    * hudPerm
    * hudWp
    * hudWpPerm
    * map
    * mineTag
    * netStats
    * roughLanding
    * stanceIndicator
    * stressDamageEnabled
    * unlimitedSaves
    * vonID
    * weaponCursor
    * windEnabled

    Arma 2 Flags

    * 3rdPersonView
    * armor
    * autoSpot
    * autoGuideAT
    * autoAim
    * allowSeagull
    * clockIndicator
    * deathMessages
    * enemyTag
    * friendlyTag
    * hud
    * hudPerm
    * hudWp
    * hudWpPerm
    * map
    * netStats
    * suppressPlayer
    * tracers
    * realisticFatigue
    * ultraAI
    * unlimitedSaves
    * weaponCursor

Return Value:
:   [Boolean](Boolean "Boolean")

### Examples

Example 1:
:   <hint> <str> (difficultyEnabled "armor");

Example 2:
:   List current difficulty settings:

    <call> {
    <private> ["_diff", "_cfg", "_flags", "_res"];
    _diff [=](a___b) [];
    _cfg [=](a___b) <configFile> [>>](config_greater_greater_name) "CfgDifficulties";
    {
    _flags [=](a___b) _cfg [>>](config_greater_greater_name) <configName> [_x](Magic_Variables#x) [>>](config_greater_greater_name) "Flags";
    <for> "_i" <from> 0 <to> <count> _flags <-> 1 <do> {
    _diff <pushBack> <configName> (_flags <select> _i);
    };
    } <forEach> ("true" <configClasses> _cfg);
    _diff [=](a___b) _diff <arrayIntersect> _diff;
    _diff <sort> <true>;
    _res [=](a___b) <text> "";
    {
    _res [=](a___b) <composeText> [_res, <parseText> <format> [
    "<t align='left'>%1 - %2</t>",
    [_x](Magic_Variables#x),
    [0, 1] <select> difficultyEnabled [_x](Magic_Variables#x)
    ], <lineBreak>];
    } <forEach> _diff;
    <hint> _res;
    };

### Additional Information

See also:
:   [difficultyOption](difficultyOption "difficultyOption") [difficulty](difficulty "difficulty") [difficultyEnabledRTD](difficultyEnabledRTD "difficultyEnabledRTD") [Arma 3: Difficulty Settings](Arma_3__Difficulty_Settings "Arma 3: Difficulty Settings")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=difficultyEnabled&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=difficultyEnabled&oldid=348496>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Armed Assault version 1.05](offline_stub "Category:Introduced with Armed Assault version 1.05")
* [ArmA: Armed Assault: New Scripting Commands](offline_stub "Category:ArmA: Armed Assault: New Scripting Commands")
* [ArmA: Armed Assault: Scripting Commands](offline_stub "Category:ArmA: Armed Assault: Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Difficulty](offline_stub "Category:Command Group: Difficulty")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")