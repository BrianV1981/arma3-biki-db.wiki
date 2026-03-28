From Bohemia Interactive Community

Category: [Arma 3: Editor Modules](offline_stub "Category:Arma 3: Editor Modules")

[![Arma 2: Operation Arrowhead](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/48px-A2_OA_Logo.png)](offline_stub "Arma 2: Operation Arrowhead")

For the **Arma 2** and **Arma 2: Operation Arrowhead** version see [High Command](High_Command "High Command").

High Command (HC) allows the player to slip into the role of a commander. Instead of having control over a group of several units, as high commander the player can take control of serverel squads and teams.

## Setting up High Command

1. Create a new scenario in [Eden Editor](offline_stub "Category:Eden Editor")
2. Place a player unit
3. Place the **High Command - Commander** module
4. Synchronize the module with the player unit
5. Place one **High Command - Subordinate** module for each group you want the player to have control over
6. Place one group for every **High Command - Subordinate** module. Any group type will do e.g., Sentry, Fire Team, Weapon Team, tank platoon
7. Synchronize each group with one of the previously placed modules.

[![A3 HighCommand Layout.png](/wikidata/images/thumb/e/e0/A3_HighCommand_Layout.png/800px-A3_HighCommand_Layout.png)](offline_stub)

### Additional Information

* If no subordinates were synchronized with the High Command - Commander module, all groups of the commander's side will automatically be added to the High Command.

## Taking Control

After pressing the **preview** button, you take control over the groups by pressing `Left Ctrl` + `Space` or the `App Menu` key. The *command bar* will now display the groups. Select them with `F1` to `F...` and give them orders.

[![A3 HighCommand CommandMenu.png](/wikidata/images/thumb/6/61/A3_HighCommand_CommandMenu.png/800px-A3_HighCommand_CommandMenu.png)](offline_stub)

### Requesting a SITREP

To request a SITREP, select a group with `F1` to `F...`, press `0` and then `1`. A hint will appear displaying the time, group icon and the members of the group.

[![A3 HighCommand SITREP.png](/wikidata/images/thumb/a/a0/A3_HighCommand_SITREP.png/800px-A3_HighCommand_SITREP.png)](offline_stub)

### In Map View

Groups can also be selected with opened map. Open the map, click on one of the group markers and then click anywhere on the map to command the group to move to this position.

[![Your setup should now look like this](/wikidata/images/thumb/a/a5/A3_HighCommand_MapView.png/800px-A3_HighCommand_MapView.png)](offline_stub "Your setup should now look like this")

Hovering over the group markers in map view will also provide additional information such as condition and callsign of the group and name and rank of the group leader. Furthermore, current waypoints of the groups will also be shown on the map. They are indicated by an X symbol.

[![A3 HighCommand MapUnitStatus.png](/wikidata/images/thumb/0/05/A3_HighCommand_MapUnitStatus.png/800px-A3_HighCommand_MapUnitStatus.png)](offline_stub)

#### Advanced Waypoint Usage

When the map is opened, multiple waypoints can be place by holding `Left Ctrl` and pressing the left mouse button. Furthermore, waypoints can be dragged by selecting a waypoint and holding the left mouse button. Additionally, right clicking on a waypoint allows for further customisations such as:

| Property | Description / Available Values |
| --- | --- |
| Waypoint Type | Move, Cycle, Seek and Destroy, Guard, Unload, Load, Get Out, Get In |
| Combat Mode | Stealth, Combat, Aware, Safe, No Change |
| Formation | Usual waypoint formations |
| Speed | Limited, Normal, Full, No Change |
| Timeout | Group waits x minutes and proceeds to the next waypoint afterward |
| Wait Until | Group waits until a certain day time is reached and proceeds to the next waypoint afterward |
| Radio | ? |
| Create Task | Spawns code saved to High Command - Commander module's namespace _logic <getVariable> "onTaskCreated" |
| Cancel Waypoint | Deletes the waypoint |

#### Cycle Waypoint

The cycle waypoint behaves a bit differently from what we are used to. The if a waypoint it set to *cycle* the group will actually never move toward it. Also timeouts and other waypoint properties are ignored. Instead, once the cycle waypoint is the last waypoint left, the previous waypoints are re-created.

[![A3 HighCommand WPCycle.gif](/wikidata/images/thumb/f/ff/A3_HighCommand_WPCycle.gif/800px-A3_HighCommand_WPCycle.gif)](offline_stub)

## Group Type Markers

In High Command, various unit types are indicated by an icon.

### Type

* [![Infantry](/wikidata/images/4/4d/a3_fm_b_inf.png)](offline_stub "Infantry")

  Infantry
* [![Armor](/wikidata/images/c/c7/a3_fm_b_armor.png)](offline_stub "Armor")

  Armor
* [![Motorized Infantry](/wikidata/images/9/9d/a3_fm_b_motor_inf.png)](offline_stub "Motorized Infantry")

  Motorized Infantry
* [![Mechanized Infantry](/wikidata/images/1/19/a3_fm_b_mech_inf.png)](offline_stub "Mechanized Infantry")

  Mechanized Infantry
* [![UAV](/wikidata/images/1/19/a3_fm_b_uav.png)](offline_stub "UAV")

  UAV
* [![Artillery](/wikidata/images/f/f1/a3_fm_b_artillery.png)](offline_stub "Artillery")

  Artillery
* [![Recon](/wikidata/images/8/8f/a3_fm_b_recon.png)](offline_stub "Recon")

  Recon
* [![Helicopters](/wikidata/images/b/be/a3_fm_b_air.png)](offline_stub "Helicopters")

  Helicopters
* [![Airplanes](/wikidata/images/3/35/a3_fm_b_plane.png)](offline_stub "Airplanes")

  Airplanes

### Size

* [![Fireteam (2-4)](/wikidata/images/b/b3/a3_fm_group_0.png)](offline_stub "Fireteam (2-4)")

  Fireteam (2-4)
* [![Section (> 4)](/wikidata/images/8/84/a3_fm_group_1.png)](offline_stub "Section (> 4)")

  Section (> 4)
* [![Squad (> 12)](/wikidata/images/d/d1/a3_fm_group_2.png)](offline_stub "Squad (> 12)")

  Squad (> 12)
* [![Platoon (> 25)](/wikidata/images/0/0a/a3_fm_group_3.png)](offline_stub "Platoon (> 25)")

  Platoon (> 25)
* [![Company (> 60)](/wikidata/images/1/1e/a3_fm_group_4.png)](offline_stub "Company (> 60)")

  Company (> 60)

## Scripting

The High Command functionality can also be manipulated via scripts.

|  |  |
| --- | --- |
| Get commander of a group: | [hcLeader](hcLeader "hcLeader") |
| Get group parameters: | [hcGroupParams](hcGroupParams "hcGroupParams") |
| Remove all subordinate groups: | [hcRemoveAllGroups](hcRemoveAllGroups "hcRemoveAllGroups") |
| Get selected groups: | [hcSelected](hcSelected "hcSelected") |
| Remove a group from high command: | [hcRemoveGroup](hcRemoveGroup "hcRemoveGroup") |
| Force select group(s): | [hcSelectGroup](hcSelectGroup "hcSelectGroup") |
| Add a group to high command: | [hcSetGroup](hcSetGroup "hcSetGroup") |
| Manipulate command bar: | [hcShowBar](hcShowBar "hcShowBar") [hcShownBar](hcShownBar "hcShownBar") |
| Event Handlers: | [onCommandModeChanged](onCommandModeChanged "onCommandModeChanged") [onHCGroupSelectionChanged](onHCGroupSelectionChanged "onHCGroupSelectionChanged") ([stackable version](Arma_3__Mission_Event_Handlers#HCGroupSelectionChanged "Arma 3: Mission Event Handlers")) |

### All Scripting Commands

* [Command Group: High Command](offline_stub "Category:Command Group: High Command")

### Scripts

* a3\modules_f\hc\data\scripts\hc.sqf
* a3\modules_f\hc\data\scripts\hc_gui.sqf
* a3\modules_f\hc\data\scripts\hc_gui_menu.sqf
* a3\modules_f\hc\data\scripts\hc_gui_stat.sqf
* a3\modules_f\hc\data\scripts\hc_local.sqf
* a3\modules_f\hc\data\scripts\hc_sound.sqf (Sounds are not implemented in Arma 3)

### Special Module Variables

⚠

The following information in this section should be taken with a *grain of salt*. Some of the information might not be verified to be correct or complete!

There are more way to customize the High Command experience and behaviour, however, they are sadly hidden for beginners. Let us take a look!
The following variables can be set in the High Command - Commander module's namespace. Given our module's variable name is **BIS_HC_1**.

#### Adding multiple commanders

BIS_HC_1 <setVariable> ["commanders", Array, <true>];

#### Radio Triggers

Radio triggers can be made available by setting

BIS_HC_1 <setVariable> ["radios", [0, 1, 2, 3, 4, 5, 6, 7, 8, 9], <true>];

* 0: Alpha
* 1: Bravo
* 2: Charlie
* 3: Delta
* 4: Echo
* 5: Foxtrot
* 6: Golf
* 7: Hotel
* 8: India
* 9: Juliet

#### Chain of Command

Chain of Command can be enabled by setting

BIS_HC_1 <setVariable> ["ChainOfCommand", <true>];

#### Code for Create Task

The code executed when the **Create Task** (see table above) is selected for a waypoint can be set with

BIS_HC_1 <setVariable> ["onTaskCreated", Code, <true>];

#### Code for Task Assignment

BIS_HC_1 <setVariable> ["onTaskAssigned", Code, <true>];

#### Code for RMB Menu

BIS_HC_1 <setVariable> ["RMBmenu", Code, <true>];

## Mods

Similar to many other Arma 3 features, High Command can be modded as well. Here are *some* modifications:

* [Platoon Leader: High Command Mod 1.3](https://steamcommunity.com/sharedfiles/filedetails/?id=2094333651)
* [HCC - High Command Converter 1.5.5](https://steamcommunity.com/sharedfiles/filedetails/?id=562920130)

## See Also

* [Arma 3: Field Manual - High Command](Arma_3__Field_Manual_-_High_Command "Arma 3: Field Manual - High Command")

Retrieved from "<https://community.bistudio.com/wiki?title=Arma_3:_High_Command&oldid=343865>"

[Category](offline_stub "Special:Categories"):

* [Arma 3: Editor Modules](offline_stub "Category:Arma 3: Editor Modules")