From Bohemia Interactive Community

[![Logo A0.png](/wikidata/images/thumb/0/04/Logo_A0.png/30px-Logo_A0.png)](offline_stub "Category:Introduced with Operation Flashpoint version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint version 1.00")[![ofpe logo.png](/wikidata/images/thumb/b/b3/ofpe_logo.png/30px-ofpe_logo.png)](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00")[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Disables parts of the AI behaviour to get a better control over the actions of a unit. If the unit changes locality, this command might need to be executed again at the new locality to maintain effect.

    ⚠

    This command might cause unexpected behaviour when used on a player-controlled unit.

Multiplayer:
:   ⚠

    The locality of this command is peculiar: the disabling will be stored *locally* and will apply **if** the AI is local or becomes local (e.g taking the lead, driving, etc).
    If the AI changes locality again, that machine's AI setup will prevail.

Groups:
:   [AI Behaviour](offline_stub "Category:Command Group: AI Behaviour")

### Syntax

Syntax:
:   unit disableAI feature

Parameters:
:   unit: [Object](Object "Object") - AI unit
:   feature: [String](String "String") - possible values are:

    * [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.66") [1.66](offline_stub "Category:Introduced with Arma 3 version 1.66") "ALL"
    * "AUTOTARGET"
    * "MOVE"
    * "TARGET"
    * "TEAMSWITCH"
    * "WEAPONAIM"
    * [![Logo A0.png](/wikidata/images/thumb/0/04/Logo_A0.png/22px-Logo_A0.png)](offline_stub "Category:Introduced with Operation Flashpoint version 1.99") [1.99](offline_stub "Category:Introduced with Operation Flashpoint version 1.99") "ANIM"
    * [![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/22px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.60") [1.60](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.60") "FSM"
    * [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.42") [1.42](offline_stub "Category:Introduced with Arma 3 version 1.42") "AIMINGERROR"
    * [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.42") [1.42](offline_stub "Category:Introduced with Arma 3 version 1.42") "SUPPRESSION"
    * [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.54") [1.54](offline_stub "Category:Introduced with Arma 3 version 1.54") "CHECKVISIBLE"
    * [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.56") [1.56](offline_stub "Category:Introduced with Arma 3 version 1.56") "AUTOCOMBAT"
    * [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.56") [1.56](offline_stub "Category:Introduced with Arma 3 version 1.56") "COVER"
    * [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.62") [1.62](offline_stub "Category:Introduced with Arma 3 version 1.62") "PATH"
    * [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.76") [1.76](offline_stub "Category:Introduced with Arma 3 version 1.76") "MINEDETECTION"
    * [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.92") [1.92](offline_stub "Category:Introduced with Arma 3 version 1.92") "LIGHTS"
    * [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.92") [1.92](offline_stub "Category:Introduced with Arma 3 version 1.92") "NVG"
    * [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.96") [1.96](offline_stub "Category:Introduced with Arma 3 version 1.96") "RADIOPROTOCOL"
    * [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.18") [2.18](offline_stub "Category:Introduced with Arma 3 version 2.18") "FIREWEAPON"

    Show feature details

    | Feature | Description | Since |
    | --- | --- | --- |
    | "ALL" | Disables all features. | [Arma 3 logo black.png](offline_stub "Category:Introduced with Arma 3 version 1.66") [1.66](offline_stub "Category:Introduced with Arma 3 version 1.66") |
    | "AIMINGERROR" | Prevents AI's aiming from being distracted by its shooting, moving, turning, reloading, hit, injury, fatigue, suppression or concealed / lost target. | [Arma 3 logo black.png](offline_stub "Category:Introduced with Arma 3 version 1.42") [1.42](offline_stub "Category:Introduced with Arma 3 version 1.42") |
    | "ANIM" | Disables all animations of the unit. Completely freezes the unit, including breathing and blinking. No move command works until the unit is unfrozen. | [Logo A0.png](offline_stub "Category:Introduced with Operation Flashpoint version 1.99") [1.99](offline_stub "Category:Introduced with Operation Flashpoint version 1.99") |
    | "AUTOCOMBAT" | Disables autonomous switching to "COMBAT" [AI Behaviour](AI_Behaviour "AI Behaviour") when in [danger](Arma_2__FSM_Danger_Causes "Arma 2: FSM Danger Causes"). | [Arma 3 logo black.png](offline_stub "Category:Introduced with Arma 3 version 1.56") [1.56](offline_stub "Category:Introduced with Arma 3 version 1.56") |
    | "AUTOTARGET" | Essentially makes single units without a group "deaf". The unit still goes prone and combat ready if it hears gunfire. It will not turn around when gunfire comes from behind, but if an enemy walks in front of it it will target the enemy and fire as normal. **Does not work for grouped units as the leader will assign targets to the units, effectively reenabling this feature.** | - |
    | "CHECKVISIBLE" | Disables visibility raycasts. Useful in PvP missions where these raycasts are not needed. | [Arma 3 logo black.png](offline_stub "Category:Introduced with Arma 3 version 1.54") [1.54](offline_stub "Category:Introduced with Arma 3 version 1.54") |
    | "COVER" | Disables usage of cover positions by the AI. | [Arma 3 logo black.png](offline_stub "Category:Introduced with Arma 3 version 1.56") [1.56](offline_stub "Category:Introduced with Arma 3 version 1.56") |
    | "FSM" | Disables the attached FSM scripts which are responsible for the AI behaviour. Enemies react slower to enemy fire and the enemy stops using hand signals. Disabling FSM can give the impression of untrained units as they react slower and are more disorganized compared to when FSM is enabled. | [A2 OA Logo.png](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.60") [1.60](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.60") |
    | "LIGHTS" | Stops AI from operating vehicle headlights and collision lights. | [Arma 3 logo black.png](offline_stub "Category:Introduced with Arma 3 version 1.92") [1.92](offline_stub "Category:Introduced with Arma 3 version 1.92") |
    | "MINEDETECTION" | Disable AI's mine detection. | [Arma 3 logo black.png](offline_stub "Category:Introduced with Arma 3 version 1.76") [1.76](offline_stub "Category:Introduced with Arma 3 version 1.76") |
    | "MOVE" | This will stop units from turning and moving, including vehicles. Units will still change stance and fire at the enemy if the enemy happens to walk right in front of the barrel. Units will watch enemies that are in their line of sight, but will not turn their bodies to face the enemy, only their head. Works for grouped units as well. Good for staging units and holding them completely still. Movement can not be controlled via script either, this feature has to be reenabled for that. The unit will still be able to aim within its cone of fire. | - |
    | "NVG" | Stops AI from putting on NVGs (but not from taking them off). | [Arma 3 logo black.png](offline_stub "Category:Introduced with Arma 3 version 1.92") [1.92](offline_stub "Category:Introduced with Arma 3 version 1.92") |
    | "PATH" | Stops the AI's movement but not the target alignment. | [Arma 3 logo black.png](offline_stub "Category:Introduced with Arma 3 version 1.62") [1.62](offline_stub "Category:Introduced with Arma 3 version 1.62") |
    | "RADIOPROTOCOL" | Stops AI from talking and texting while still being able to issue orders. | [Arma 3 logo black.png](offline_stub "Category:Introduced with Arma 3 version 1.96") [1.96](offline_stub "Category:Introduced with Arma 3 version 1.96") |
    | "SUPPRESSION" | Prevents AI from being suppressed. See [Arma 3: Suppression](Arma_3__Suppression "Arma 3: Suppression"). | [Arma 3 logo black.png](offline_stub "Category:Introduced with Arma 3 version 1.42") [1.42](offline_stub "Category:Introduced with Arma 3 version 1.42") |
    | "TARGET" | Prevents units from engaging targets. Units still move around for cover, but will not hunt down enemies. Works in groups as well. Excellent for keeping units inside bases or other areas without having them flank or engage anyone. They will still seek good cover if something is close by. | - |
    | "TEAMSWITCH" | This will disable AI unit when teamswitching. When used on vehicles they might no longer follow waypoints and appear stuck. | - |
    | "WEAPONAIM" | Disables weapon aiming. | - |
    | "FIREWEAPON" | Disables weapon firing. | [Arma 3 logo black.png](offline_stub "Category:Introduced with Arma 3 version 2.18") [2.18](offline_stub "Category:Introduced with Arma 3 version 2.18") |

    [↑ Back to spoiler's top](#bikisp69c281b896df4)

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   MyUnit disableAI "AUTOTARGET";

### Additional Information

See also:
:   [enableAI](enableAI "enableAI") [checkAIFeature](checkAIFeature "checkAIFeature") [enableAIFeature](enableAIFeature "enableAIFeature") [getUnitState](getUnitState "getUnitState") [disableRemoteSensors](disableRemoteSensors "disableRemoteSensors") [vehicleMoveInfo](vehicleMoveInfo "vehicleMoveInfo")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=disableAI&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Hardrock](offline_stub "User:Hardrock") - [c](offline_stub "Special:Contributions/Hardrock")
:   Posted on Aug 03, 2006 - 14:31 (UTC)
:   *Notes from before the conversion:*
    The "TARGET" section of the AI is likely different than what you would think. Normally, when an AI group is standing still and sees an enemy, the group will break formation and start moving towards the enemy. If you disable the "TARGET" AI, then the AI units will stay where they are at. Even if you disable the "MOVE" AI, the units will still move out to attack the enemy, unless you disable the "TARGET" AI. Disabling both these AI sections is useful when placing units in defensive positions. This way, you can have them stay behind their cover, and not run out into the open.
    This command has also a bug: after mission save or load the effect will be no longer active and you must set it again. It's also good way to detect number of saves and loads (loads can be recognized using [time](time "time") command).

[GeneralCarver](offline_stub "User:GeneralCarver") - [c](offline_stub "Special:Contributions/GeneralCarver")
:   Posted on Feb 07, 2009 - 14:31 (UTC)
:   *Multiplayer Use as of ArmA v1.14:*
    Contrary to the post above, using this command WILL disable A.I. movement ability if used with the "MOVE" parameter. Works even when the A.I. is grouped with other units. I use this command to set up stationary targets at objectives all the time. Works on a dedicated server.

[Kenoxite](offline_stub "User:Kenoxite") - [c](offline_stub "Special:Contributions/Kenoxite")
:   Posted on Sep 19, 2015 - 09:00 (UTC)
:   Beware that disabling "TARGET" AI to units in the player's group will disable the ability to execute engage orders issued by the player.

[James](offline_stub "User:James") - [c](offline_stub "Special:Contributions/James")
:   Posted on Sep 26, 2016 - 19:34 (UTC)
:   Command is buggy in version 1.64.138497 as it disables the ability to drive vehicles for players. Tested with <player> disableAI "move". Entering a vehicle is possible, but not starting the engine. <player> <enableAI> "move" enables the player to drive again.
    Feedback Tracker ticket: <https://feedback.bistudio.com/T120346>

[zwobot](offline_stub "User:Zwobot") - [c](offline_stub "Special:Contributions/zwobot")
:   Posted on Jun 05, 2018 - 19:29 (UTC)
:   In **Operation Flashpoint/Cold War Assault**, the disabled units are reset after a [saveGame](saveGame "saveGame") is executed or the user manually saves the mission, i. e. the units will behave as if the disableAI command was never applied to them. Also in Operation Flashpoint there is no way to undo this command.

[Sa-Matra](offline_stub "User:Sa-Matra") - [c](offline_stub "Special:Contributions/Sa-Matra")
:   Posted on Apr 30, 2023 - 10:12 (UTC)
:   Disabled or enabled AI features have no synchronization over the network what so ever, you have to do everything yourself on each client, including JIP. This also applies to [setAutonomous](setAutonomous "setAutonomous") which is pretty much multi-call disableAI command for specific set of features.

Retrieved from "<https://community.bistudio.com/wiki?title=disableAI&oldid=373379>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Operation Flashpoint version 1.00](offline_stub "Category:Introduced with Operation Flashpoint version 1.00")
* [Operation Flashpoint: New Scripting Commands](offline_stub "Category:Operation Flashpoint: New Scripting Commands")
* [Operation Flashpoint: Scripting Commands](offline_stub "Category:Operation Flashpoint: Scripting Commands")
* [Operation Flashpoint: Elite: Scripting Commands](offline_stub "Category:Operation Flashpoint: Elite: Scripting Commands")
* [ArmA: Armed Assault: Scripting Commands](offline_stub "Category:ArmA: Armed Assault: Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: AI Behaviour](offline_stub "Category:Command Group: AI Behaviour")
* [Scripting Commands: Global Effect](offline_stub "Category:Scripting Commands: Global Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")