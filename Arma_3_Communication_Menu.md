From Bohemia Interactive Community

(Redirected from [Arma 3 Communication Menu](index "Arma 3 Communication Menu"))  

Category: [Arma 3: Editing](offline_stub "Category:Arma 3: Editing")

Communication menu is a commanding menu where support or mission requests are placed.

The player can access it using following means:

* Open the **quick command menu** `~` and select "Communication" item
* Press `8` then `1` (Reply - Communication)

[![Arma 2](/wikidata/images/thumb/9/97/Logo_A2.png/48px-Logo_A2.png)](offline_stub "Arma 2")

For Arma 2 and additional information, see [Arma 2: Custom Command Menu](Arma_2__Custom_Command_Menu "Arma 2: Custom Command Menu").

Available items are announced upon adding by a [notification](Arma_3__Notification "Arma 3: Notification") and remain visualized as icons next to the commanding menu.  
[![Communication menu and icons](/wikidata/images/thumb/e/e4/A3_commMenu.jpg/500px-A3_commMenu.jpg)](offline_stub "Communication menu and icons")

## Configuration

### Config

Communication menu items can be defined in config - global [Config.cpp](Config.cpp "Config.cpp"), [Campaign Description.ext](Campaign_Description.ext "Campaign Description.ext") or mission [Description.ext](Description.ext "Description.ext") (searched in this order, the latter has the highest priority).

ⓘ

'CfgCommunicationMenu' is purely scripted config which requires the use of scripted function [BIS_fnc_addCommMenuItem](BIS_fnc_addCommMenuItem "BIS fnc addCommMenuItem"). It will not work with [showCommandingMenu](showCommandingMenu "showCommandingMenu") script command.

[![](/wikidata/images/thumb/a/ad/CommunicationMenuIconsA3Beta.jpg/300px-CommunicationMenuIconsA3Beta.jpg)](offline_stub)

Preview and path for icons

```
class CfgCommunicationMenu
{
	class myArtillery
	{
		text = "Artillery Strike";		// Text displayed in the menu and in a notification
		submenu = "";					// Submenu opened upon activation (expression is ignored when submenu is not empty.)
		expression = "player setVariable ['BIS_SUPP_request', ['Artillery', _pos]];";	// Code executed upon activation
		icon = "\a3\Ui_f\data\GUI\Cfg\CommunicationMenu\artillery_ca.paa";				// Icon displayed permanently next to the command menu
		cursor = "\a3\Ui_f\data\IGUI\Cfg\Cursors\iconCursorSupport_ca.paa";				// Custom cursor displayed when the item is selected
		enable = "1";					// Simple expression condition for enabling the item
		removeAfterExpressionCall = 1;	// 1 to remove the item after calling
	};

	class menu_comms_1
	{
		text = "Menu Comms 1";
		submenu = "#USER:MENU_COMMS_1";	// will open submenu that is defined as global variable MENU_COMMS_1
		expression = "";
		icon = "";
		cursor = "";
		enable = "1";
		removeAfterExpressionCall = 0;
	};
};
```

Available default icons:

* "\a3\Ui_f\data\GUI\Cfg\CommunicationMenu\**artillery_ca**.paa"
* "\a3\Ui_f\data\GUI\Cfg\CommunicationMenu\**attack_ca**.paa"
* "\a3\Ui_f\data\GUI\Cfg\CommunicationMenu\**call_ca**.paa"
* "\a3\Ui_f\data\GUI\Cfg\CommunicationMenu\**cas_ca**.paa"
* "\a3\Ui_f\data\GUI\Cfg\CommunicationMenu\**casheli_ca**.paa"
* "\a3\Ui_f\data\GUI\Cfg\CommunicationMenu\**defend_ca**.paa"
* "\a3\Ui_f\data\GUI\Cfg\CommunicationMenu\**instructor_ca**.paa"
* "\a3\Ui_f\data\GUI\Cfg\CommunicationMenu\**mortar_ca**.paa"
* "\a3\Ui_f\data\GUI\Cfg\CommunicationMenu\**supplydrop_ca**.paa"
* "\a3\Ui_f\data\GUI\Cfg\CommunicationMenu\**transport_ca**.paa"

You can also preview pre-defined items using the [Splendid™ Config Viewer](BIS_fnc_configViewer "BIS fnc configViewer").

### Simple expressions

| Expression | Effect | Tested |
| --- | --- | --- |
| 1 | Always available | Checked |
| 0 | Always disabled | Checked |
| cursorOnGround | Only callable when pointing at a valid position | Checked |
| IsLeader | Player has to be the leader of his group | Checked |
| IsAlone |  | Unchecked |
| IsAloneInVehicle |  | Unchecked |
| IsCommander |  | Unchecked |
| VehicleCommander |  | Unchecked |
| CommandsToGunner |  | Unchecked |
| CommandsToPilot |  | Unchecked |
| NotEmpty |  | Unchecked |
| NotEmptySoldiers |  | Unchecked |
| NotEmptyCommanders |  | Unchecked |
| NotEmptyMainTeam |  | Unchecked |
| NotEmptyRedTeam |  | Unchecked |
| NotEmptyGreenTeam |  | Unchecked |
| NotEmptyBlueTeam |  | Unchecked |
| NotEmptyYellowTeam |  | Unchecked |
| NotEmptySubgroups |  | Unchecked |
| NotEmptyInVehicle |  | Unchecked |
| SelectedTeam |  | Unchecked |
| SelectedUnit |  | Unchecked |
| FuelLow |  | Unchecked |
| AmmoLow |  | Unchecked |
| Injured |  | Unchecked |
| Multiplayer |  | Unchecked |
| AreActions |  | Unchecked |
| CursorOnGroupMember |  | Unchecked |
| CursorOnHoldingFire |  | Unchecked |
| CursorOnEmptyVehicle |  | Unchecked |
| CursorOnVehicleCanGetIn |  | Unchecked |
| CursorOnFriendly |  | Unchecked |
| CursorOnEnemy |  | Unchecked |
| CursorOnGround |  | Unchecked |
| CanSelectUnitFromBar |  | Unchecked |
| CanDeselectUnitFromBar |  | Unchecked |
| CanSelectVehicleFromBar |  | Unchecked |
| CanDeselectVehicleFromBar |  | Unchecked |
| CanSelectTeamFromBar |  | Unchecked |
| CanDeselectTeamFromBar |  | Unchecked |
| FormationLine |  | Unchecked |
| FormationDiamond |  | Unchecked |
| SomeSelectedHoldingFire |  | Unchecked |
| PlayableLeader |  | Unchecked |
| PlayableSelected |  | Unchecked |
| IsWatchCommanded |  | Unchecked |
| IsSelectedToAdd |  | Unchecked |
| HCIsLeader |  | Unchecked |
| HCCursorOnIcon |  | Unchecked |
| HCCursorOnIconSelectable |  | Unchecked |
| HCCanSelectUnitFromBar |  | Unchecked |
| HCCanDeselectUnitFromBar |  | Unchecked |
| HCCanSelectTeamFromBar |  | Unchecked |
| HCCanDeselectTeamFromBar |  | Unchecked |
| HCNotEmpty |  | Unchecked |
| PlayerVehicleCanGetIn |  | Unchecked |
| IsXbox |  | Unchecked |
| IsTeamSwitch |  | Unchecked |
| CursorOnNotEmptySubgroups |  | Unchecked |
| SomeSelectedHaveTarget |  | Unchecked |
| CursorOnGroupMemberSelected |  | Unchecked |
| HCCursorOnIconSelectableSelected |  | Unchecked |
| HCCursorOnIconenemy |  | Unchecked |
| PlayerOwnRadio |  | Unchecked |
| CursorOnNeedFirstAID |  | Unchecked |
| CursorOnNeedHeal |  | Unchecked |

## Add Menu Item

Use the following functions to add the item in your mission or system:

* [BIS_fnc_addCommMenuItem](BIS_fnc_addCommMenuItem "BIS fnc addCommMenuItem")
* [BIS_fnc_removeCommMenuItem](BIS_fnc_removeCommMenuItem "BIS fnc removeCommMenuItem")

Number of slots is limited to 10, no pagination is implemented. Larger number is an edge case, no mission should need as many supports.

ⓘ

See all  [Communication Menu](offline_stub "Category:Function Group: Communication Menu") functions.

### Submenu

#### Config

```
submenu = "#USER:MENU_COMMS_1"; // "MENU_COMMS_1" is just a global variable, can be named anything
```

#### SQF

A submenu is an array in format [menuInfo, item1, item2, ... itemX]:

* menuInfo: [Array](Array "Array") format [menuName, hasInputFocus]:
  + menuName: [String](String "String")
  + hasInputFocus: [Boolean](Boolean "Boolean") - as of Arma 3 v1.05, if "has input focus" is false, custom icons are not displayed
* itemX: [Array](Array "Array") format [itemName, assignedKey, submenuName, command, expression, isVisible, isActive, iconPath]:
  + itemName: [String](String "String") - displayed title
  + assignedKey: [Array](Array "Array") of [Numbers](Number "Number") (see [DIK KeyCodes](DIK_KeyCodes "DIK KeyCodes")) - e.g 0 = no key, 1 = `Esc`, etc
  + submenuName: [String](String "String") - user menu name string (e.g "#USER:MY_SUBMENU_NAME"), "" for script to execute.
  + command: [Number](Number "Number") - for main menu, -1 = CMD_SEPARATOR, -2 = CMD_NOTHING, -3 = CMD_HIDE_MENU, -4 = CMD_BACK, -5 (custom menu only) = CMD_EXECUTE
  + expression: [Array](Array "Array") of [Strings](String "String") format [type, codeString]:
    - type: [String](String "String") - the "expression" string, always
    - codeString: [String](String "String") - [SQF](SQF_Syntax "SQF Syntax") code in string format (see e.g [toString](toString#Syntax_2 "toString")); the expression has predefined variables:
      * _caller: [Object](Object "Object") - unit which called the item, usually [player](player "player")
      * _pos: [Array](Array "Array") in format [Position](Position "Position") - cursor position
      * _target: [Object](Object "Object") - cursor target
      * _is3D: [Boolean](Boolean "Boolean") - [true](true "true") when in 3D scene, [false](false "false") when in map
      * _id: [String](String "String") - item ID as returned by [BIS_fnc_addCommMenuItem](BIS_fnc_addCommMenuItem "BIS fnc addCommMenuItem") function
  + isVisible: [String](String "String") - visibility condition; "1" for true, "0" for false, or optional argument string e.g "CursorOnGround"
  + isActive: [String](String "String") - enabled condition; "1" for true, "0" for false, or optional argument string e.g "CursorOnGround"
  + iconPath: [String](String "String") - (Optional, default "") cursor icon path for this menu item

Example

MENU_COMMS_1 [=](a___b)
[
["MenuName", <false>],
["Teleport", [2], "", -5, [["expression", "player setPos _pos;"]], "1", "1", "\A3\ui_f\data\IGUI\Cfg\Cursors\iconcursorsupport_ca.paa"],
["Kill Target", [3], "", -5, [["expression", "_target setDamage 1;"]], "1", "1", "\A3\ui_f\data\IGUI\Cfg\Cursors\iconcursorsupport_ca.paa"],
["Disabled", [4], "", -5, [["expression", ""]], "1", "0"],
["Submenu", [5], "#USER:MENU_COMMS_2", -5, [], "1", "1"]
];
MENU_COMMS_2 [=](a___b)
[
["Submenu", <false>],
["Option 1", [2], "", -5, [["expression", "hint 'Option 1';"]], "1", "1"],
["Option 2", [3], "", -5, [["expression", "hint 'Option 2';"]], "1", "1"],
["Option 3", [4], "", -5, [["expression", "hint 'Option 3';"]], "1", "1"]
];

<showCommandingMenu> "#USER:MENU_COMMS_1"; // displays the custom menu

#### Existing Submenus

Some of the existing submenus:

| Menu | Menu Location |
| --- | --- |
| "#User:BIS_fnc_addCommMenuItem_menu" | Group/Reply communication menu /High Command Group reply menu |
| "#User:BIS_MENU_GroupCommunication" | High Command/UAV Reply communication menu |
| "#USER:BIS_VR_commMenu_1" | VR Training Mission menu |
| "#USER:HCWPWaitRadio" | High Command/UAV Waypoints waitRadio menu |
| "#USER:HCWPWaitUntil" | High Command/UAV Waypoints waitUnitl menu |
| "#USER:HC_Custom_0" | High Command/UAV Action menu |
| "#USER:HC_Missions_0" | High Command/UAV Missions menu |
| "#USER:HC_Targets_0" | High Command/UAV Targets menu |
| "#USER:BIS_fnc_kbMenu_menu" | Conversation menu |
| "#USER:BIS_MENU_SOM_SecOps" | Communication menu |
| "#USER:BIS_MENU_SOM_Support" | Communication Support menu |

Retrieved from "<https://community.bistudio.com/wiki?title=Arma_3:_Communication_Menu&oldid=376531>"

[Category](offline_stub "Special:Categories"):

* [Arma 3: Editing](offline_stub "Category:Arma 3: Editing")