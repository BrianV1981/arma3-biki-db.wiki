From Bohemia Interactive Community

[![Logo A0.png](/wikidata/images/thumb/0/04/Logo_A0.png/30px-Logo_A0.png)](offline_stub "Category:Introduced with Operation Flashpoint version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint version 1.00")[![ofpe logo.png](/wikidata/images/thumb/b/b3/ofpe_logo.png/30px-ofpe_logo.png)](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00")[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Make a unit perform an action. See [Category:Actions](offline_stub "Category:Actions") for action names and syntaxes.

    [![Arma 3](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/48px-Arma_3_logo_black.png)](offline_stub "Arma 3")

    Since Arma 3 2.18 it is possible to use [actionNow](actionNow "actionNow") to perform some actions immediately without any animation.
    However, note that some actions do require animations (for example, opening inventory while on foot), otherwise they will get cancelled.

    ⓘ

    * in singleplayer, when user Alt-Tabs the simulation is paused and so the action will also halt until user returns to the game. For example, <player> action ["GetInDriver", car]; executed while user is Alt-Tabbed will result in the user seeing the action happening when he returns to the game screen. This does not happen in Multiplayer.
    * the alternative syntax creates a temporary Logic entity in place of *unit*.

Multiplayer:
:   ⚠

    The argument's [locality](Multiplayer_Scripting#Locality "Multiplayer Scripting") is **usually** local, but some actions can take a global argument (e.g "Eject", "GetOut", "GetInXXXX", "MoveToXXXX").
    See [Category:Actions](offline_stub "Category:Actions") for more details.

Groups:
:   [Interaction](offline_stub "Category:Command Group: Interaction")

### Syntax

Syntax:
:   unit action actionArray

Parameters:
:   unit: [Object](Object "Object")
:   actionArray: [Array](Array "Array")

Return Value:
:   [Nothing](Nothing "Nothing")

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.10") [2.10](offline_stub "Category:Introduced with Arma 3 version 2.10")

### Alternative Syntax

Syntax:
:   action actionArray

Parameters:
:   actionArray: [Array](Array "Array")

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   <player> action ["SitDown", <player>];

Example 2:
:   _soldier action ["Eject", <vehicle> _soldier];

Example 3:
:   <player> action ["UseWeapon", <player>, <player>, 7]; // plays pick up animation before throwing grenade
    action ["UseWeapon", <player>, <player>, 7]; // normal grenade throw

### Additional Information

See also:
:   [actionNow](actionNow "actionNow") [actionIDs](actionIDs "actionIDs") [actionParams](actionParams "actionParams") [addAction](addAction "addAction") [setUserActionText](setUserActionText "setUserActionText") [inGameUISetEventHandler](inGameUISetEventHandler "inGameUISetEventHandler") [showHUD](showHUD "showHUD") [inputAction](inputAction "inputAction") [removeAction](removeAction "removeAction") [removeAllActions](removeAllActions "removeAllActions") [weaponsInfo](weaponsInfo "weaponsInfo")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=action&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Tom_48_97](offline_stub "User:Tom 48 97") - [c](offline_stub "Special:Contributions/Tom 48 97")
:   Posted on Aug 28, 2009 - 09:26 (UTC)
:   In Arma 2, you can place a unique unit (for example a boat, far of all combats) and use it for all command lines with action.

[DreadedEntity](offline_stub "User:DreadedEntity") - [c](offline_stub "Special:Contributions/DreadedEntity")
:   Posted on Mar 27, 2015 - 17:57 (UTC)
:   This command has no effect when a dead unit is used as input.

[DrSova](offline_stub "User:DrSova") - [c](offline_stub "Special:Contributions/DrSova")
:   Posted on Jun 27, 2017 - 02:15 (UTC)
:   <player> action ["SWITCHWEAPON", <player>, <player>, -1]

    Switching weapon to the back.

[Yuval](offline_stub "User:Yuval (page does not exist)") - [c](offline_stub "Special:Contributions/Yuval")
:   Posted on Jul 20, 2017 - 12:22 (UTC)
:   Some of the actions (such as "DropWeapon") do not always execute, and there should be a set of conditions for them to run.
    The unit must be able to perform the dropping animation in order for the action to properly execute.
    So, if for example we spawn a unit at [0,0,0] and make it perform a "DropWeapon" action - it won't work if [0,0,0] is water (which it is, if the current map is an island) because the unit will be swimming.  
      
    Also, you cannot stack up actions right after the other. If you run a "DropWeapon" action when the current action animation is still going - it will not perform.
    There are a few more conditions for an action to perform, but relying on a hundred percent success of the action is not a good practice.

Retrieved from "<https://community.bistudio.com/wiki?title=action&oldid=353773>"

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
* [Command Group: Interaction](offline_stub "Category:Command Group: Interaction")
* [Scripting Commands: Global Effect](offline_stub "Category:Scripting Commands: Global Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")