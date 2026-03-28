From Bohemia Interactive Community

[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Load the given world, launch an empty mission, and execute the given expression.
    If provided, *config* can reference to the config entry, replacing [Description.ext](Description.ext "Description.ext") for this mission.

Groups:
:   [System](offline_stub "Category:Command Group: System")

### Syntax

Syntax:
:   playScriptedMission [world, expression, config, ignoreChildWindow]

Parameters:
:   world: [String](String "String")
:   expression: [Code](Code "Code")
:   config: [Config](Config "Config") - (Optional)
:   ignoreChildWindow: [Boolean](Boolean "Boolean") - (Optional)

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   playScriptedMission
    [
    "desert_e",
    {
    <execVM> "\ca\missions_e\data\scenes\credits1\init.sqf";
    },
    <configFile> [/](a___b) "CfgMissions" [/](a___b) "Cutscenes" [/](a___b) "Credits"
    ];

### Additional Information

See also:
:   [hostMission](hostMission "hostMission") [playMission](playMission "playMission") [createMissionDisplay](createMissionDisplay "createMissionDisplay") [createMPCampaignDisplay](createMPCampaignDisplay "createMPCampaignDisplay")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=playScriptedMission&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[SkaceKachna](offline_stub "User:SkaceKachna") - [c](offline_stub "Special:Contributions/SkaceKachna")
:   Posted on Dec 31, 2015 - 17:55 (UTC)
:   For this command to work, you will need to:

    1. call command with ignoreChildWindow param set to true (in VBS docs its called fromMission)
    2. close any opened display (not sure about this part, but closing every display (but #0) seems to work):
       * if mission is run from 2D editor, you can just close RscDisplayArcadeMap display (idd 26) (because this was done from 2D editor, so RscDisplayArcadeMap is still active in background -- [benargee](offline_stub "User:Benargee"))
       * if mission is run from single mission browser, you can just close RscDisplaySingleMission (idd 2)
    3. end mission

    Debriefing will show and player will be moved to new mission after clicking on Continue.  
      
    Command is a bit bugged:

    * third (config) param doesn't seem to work
    * if you run this command in mission loaded from pbo, said pbo won't be writable until you close the game (you can't update it)

    Following code will change change island to Stratis and spawns player as basic soldier at [0,0,0] coordinates.

    <disableSerialization>;
    playScriptedMission ['Stratis', {
    <private> _grp [=](a___b) <createGroup> <west>;
    <private> _player [=](a___b) _grp <createUnit> ["B_Soldier_F", [0,0,0], [], 0, "NONE"];
    <selectPlayer> _player;
    }, <missionConfigFile>, <true>];
    // Close all displays that could be the background display ... this is essentially forceEnd command
    // Closing #0 will cause game to fail
    _zero [=](a___b) <findDisplay> 0;
    {
    <if> ([_x](Magic_Variables#x) [!=](a____b) _zero) <then> {
    [_x](Magic_Variables#x) <closeDisplay> 1;
    };
    } foreach <allDisplays>;
    <failMission> "END1";

    (tested in Arma 3 1.54.133741)

Retrieved from "<https://community.bistudio.com/wiki?title=playScriptedMission&oldid=369272>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 2 version 1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")
* [Arma 2: New Scripting Commands](offline_stub "Category:Arma 2: New Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: System](offline_stub "Category:Command Group: System")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")