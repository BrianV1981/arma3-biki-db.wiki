From Bohemia Interactive Community

[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Create the commanding menu described by the given config class or menu name. When the name is empty, the current menu is hidden.  
      
    If commanding menu has "expression" set up, the expression will receive the following arguments when user activated the menu item:

    * Local variable _target: [Object](Object "Object") - Target under the cursor. This works in both 3D and 2D (when cursor is over the unit icon on the map).
    * Local variable _pos: [Array](Array "Array") - Cursor position.
    * Local variable _is3D: [Boolean](Boolean "Boolean") - [false](false "false") if cursor is over the map, otherwise [true](true "true").

Groups:
:   [Interaction](offline_stub "Category:Command Group: Interaction")

### Syntax

Syntax:
:   showCommandingMenu name

Parameters:
:   name: [String](String "String") - class name or user menu name (with "#USER:" prefix and "_#" page number suffix, where # is the page number starting with 0).

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   showCommandingMenu "";

Example 2:
:   showCommandingMenu "MyClassName";

Example 3:
:   showCommandingMenu "#USER:Tag_Menu_myMenu_0";

Example 4:
:   showCommandingMenu "RscMainMenu";

### Additional Information

See also:
:   [commandingMenu](commandingMenu "commandingMenu") [Arma 3: Communication Menu](Arma_3__Communication_Menu "Arma 3: Communication Menu") [BIS_fnc_createMenu](BIS_fnc_createMenu "BIS fnc createMenu")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=showCommandingMenu&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[LaKing](offline_stub "User:LaKing") - [c](offline_stub "Special:Contributions/LaKing")
:   Posted on Jan 25, 2010 - 17:20 (UTC)
:   // This script will create a custom menu, and display it once.
    MY_SUBMENU_inCommunication [=](a___b)
    [
    ["User submenu", <true>],
    ["Option-1", [2], "", -5, [["expression", "player sidechat ""-1"" "]], "0", "0", "\ca\ui\data\cursor_support_ca"],
    ["Option 0", [3], "", -5, [["expression", "player sidechat "" 0"" "]], "1", "0", "\ca\ui\data\cursor_support_ca"],
    ["Option 1", [4], "", -5, [["expression", "player sidechat "" 1"" "]], "1", "CursorOnGround", "\ca\ui\data\cursor_support_ca"]
    ];
    MY_MENU_inCommunication [=](a___b)
    [
    // First array: "User menu" This will be displayed under the menu, bool value: has Input Focus or not.
    // Note that as to version Template:arma2 1.05, if the bool value set to false, Custom Icons will not be displayed.
    ["User menu", <false>],
    // Syntax and semantics for following array elements:
    // ["Title_in_menu", [assigned_key], "Submenu_name", CMD, [["expression",script-string]], "isVisible", "isActive" <, optional icon path>]
    // Title_in_menu: string that will be displayed for the player
    // Assigned_key: 0 - no key, 1 - escape key, 2 - key-1, 3 - key-2, ... , 10 - key-9, 11 - key-0, 12 and up... the whole keyboard
    // Submenu_name: User menu name string (eg "#USER:MY_SUBMENU_NAME" ), "" for script to execute.
    // CMD: (for main menu:) CMD_SEPARATOR -1; CMD_NOTHING -2; CMD_HIDE_MENU -3; CMD_BACK -4; (for custom menu:) CMD_EXECUTE -5
    // script-string: command to be executed on activation. (no arguments passed)
    // isVisible - Boolean 1 or 0 for yes or no, - or optional argument string, eg: "CursorOnGround"
    // isActive - Boolean 1 or 0 for yes or no - if item is not active, it appears gray.
    // optional icon path: The path to the texture of the cursor, that should be used on this menuitem.
    ["First", [0], "", -5, [["expression", "player sidechat ""First"" "]], "1", "1"],
    ["Second", [2], "", -5, [["expression", "player sidechat ""Second"" "]], "1", "1"],
    ["Submenu", [3], "#USER:MY_SUBMENU_inCommunication", -5, [["expression", "player sidechat ""Submenu"" "]], "1", "1"]
    ];
    showCommandingMenu "#USER:MY_MENU_inCommunication";

    Appendix, list of optional argument strings:

    * AmmoLow
    * AreActions
    * CanAnswer
    * CanDeselectTeamFromBar
    * CanDeselectUnitFromBar
    * CanDeselectVehicleFromBar
    * CanSelectTeamFromBar
    * CanSelectUnitFromBar
    * CanSelectVehicleFromBar
    * CommandsToGunner
    * CommandsToPilot
    * CursorOnEmptyVehicle
    * CursorOnEnemy
    * CursorOnFriendly
    * CursorOnGround
    * CursorOnGroupMember
    * CursorOnGroupMemberSelected
    * CursorOnHoldingFire
    * CursorOnNeedFirstAID
    * CursorOnNeedHeal
    * CursorOnNotEmptySubgroups
    * CursorOnVehicleCanGetIn
    * FormationDiamond
    * FormationLine
    * FuelLow
    * HasRadio
    * HCCanDeselectTeamFromBar
    * HCCanDeselectUnitFromBar
    * HCCanSelectTeamFromBar
    * HCCanSelectUnitFromBar
    * HCCursorOnIcon
    * HCCursorOnIconenemy
    * HCCursorOnIconSelectable
    * HCCursorOnIconSelectableSelected
    * HCIsLeader
    * HCNotEmpty
    * Injured
    * IsAlone
    * IsAloneInVehicle
    * IsCommander
    * IsLeader
    * IsSelectedToAdd
    * IsTeamSwitch
    * IsWatchCommanded
    * IsXbox
    * Multiplayer
    * NotEmpty
    * NotEmptyBlueTeam
    * NotEmptyCommanders
    * NotEmptyGreenTeam
    * NotEmptyInVehicle
    * NotEmptyMainTeam
    * NotEmptyRedTeam
    * NotEmptySoldiers
    * NotEmptySubgroups
    * NotEmptyYellowTeam
    * PlayableLeader
    * PlayableSelected
    * PlayerOwnRadio
    * PlayerVehicleCanGetIn
    * SelectedTeam
    * SelectedUnit
    * SomeSelectedHaveTarget
    * SomeSelectedHoldingFire
    * VehicleCommander

[SilentSpike](offline_stub "User:SilentSpike") - [c](offline_stub "Special:Contributions/SilentSpike")
:   Posted on Jul 23, 2016 - 15:40 (UTC)
:   You can combine the argument strings (see the above note) together to create OR conditions.
    Hence "HasRadioIsLeader" is true when the unit is a leader or has a radio.

Retrieved from "<https://community.bistudio.com/wiki?title=showCommandingMenu&oldid=363591>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 2 version 1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")
* [Arma 2: New Scripting Commands](offline_stub "Category:Arma 2: New Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Interaction](offline_stub "Category:Command Group: Interaction")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")