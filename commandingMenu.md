From Bohemia Interactive Community

[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Returns the name of the topmost commanding menu or "" if the menu is closed. For action menu visibility check see [isActionMenuVisible](isActionMenuVisible "isActionMenuVisible"). See [Notes](#Notes) for Arma 2/Arma 3 structure.

Groups:
:   [Interaction](offline_stub "Category:Command Group: Interaction")

### Syntax

Syntax:
:   commandingMenu

Return Value:
:   [String](String "String")

### Examples

Example 1:
:   <waitUntil> { <sleep> 0.1; commandingMenu [==](a____b) "RscStatus" };
    <hint> "Press 4, I'm bleeding !";

Example 2:
:   <if> (commandingMenu [!=](a____b) "") <then> { <hint> "Command menu is opened" };

### Additional Information

See also:
:   [showCommandingMenu](showCommandingMenu "showCommandingMenu") [isActionMenuVisible](isActionMenuVisible "isActionMenuVisible") [BIS_fnc_addCommMenuItem](BIS_fnc_addCommMenuItem "BIS fnc addCommMenuItem") [BIS_fnc_removeCommMenuItem](BIS_fnc_removeCommMenuItem "BIS fnc removeCommMenuItem")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=commandingMenu&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Lou Montana](offline_stub "User:Lou Montana") - [c](offline_stub "Special:Contributions/Lou Montana")
:   Posted on Jul 15, 2009 - 12:21 (UTC)
:   Arma 2 possible values are:

    * **""** - means the menu is closed
    * **"RscMainMenu"** - Main menu, by pressing backspace
      + **"RscMoveHigh"** - Move menu (1)
      + **"#WATCH"** - Watch menu (2)
        - **"#WATCH0"** - Watch menu - next page (2-0)
      + **"RscWatchDir"** - Engage menu (3)
        - **"RscWatchMoreDir"** - Engage menu - watch a direction (3-8)
      + **"#GET_IN"** - Mount menu (4)
      + **"RscStatus"** - Status menu (5)
        - **"RscCallSupport"** - Mount menu - call support (5-1)
      + **"#ACTION"** - Action menu (6)
      + **"RscCombatMode"** - Combat mode menu (7)
      + **"RscFormations"** - Formation menu(8)
      + **"RscTeam"** - Team menu (9)
        - **"RscSelectTeam"** - Team menu - select team (0-5)
      + **"RscReply"** - Reply menu (0)
        - **"#User:BIS_Menu_GroupCommunication"** - Communication menu (0-8)
        - **"#CUSTOM_RADIO"** - Custom sounds menu (0-9)
      + **"RscRadio"** - Radio menu (0-0)
    * **"RscGroupRootMenu"** - "simplified" menu

[Lou Montana](offline_stub "User:Lou Montana") - [c](offline_stub "Special:Contributions/Lou Montana")
:   Posted on Aug 02, 2021 - 07:42 (UTC)
:   Arma 3 possible values (thanks to **RCA3**):

    * **""** - means the menu is closed
    * **"RscGroupRootMenu"** Group menu root
      + **"RscMenuMove"** (1) Move menu
      + **"#WATCH"** (2) Watch menu
        - **"#WATCH1"** (2-0) Watch menu - next page
      + **"RscMenuEngage"** (3) Engage menu
        - **"RscMenuWatchDir"** (3-8) Engage menu - watch a direction
      + **"#GET_IN"** (4) Mount menu
      + **"RscMenuStatus"** (5) Status menu
        - **"RscCallSupport"** (5-1) Status menu - call support
      + **"#ACTION"** (6) Action menu Action menu
      + **"RscMenuCombatMode"** (7) Combat mode menu
      + **"RscMenuFormations"** (8) Formation menu
      + **"RscMenuTeam"** (9) Team menu
        - **"RscMenuSelectTeam"** (9-9) Team menu - select team
      + **"RscMenuReply"** (0) Reply menu
        - **"#User:BIS_fnc_addCommMenuItem_menu"** (0-8) BIS Supports
        - **"#CUSTOM_RADIO"** (0-9) Custom radio
        - **"RscRadio"** (0-0) Radio menu
      + **"RscMainMenu"** (Backspace) Main menu

Retrieved from "<https://community.bistudio.com/wiki?title=commandingMenu&oldid=337562>"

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