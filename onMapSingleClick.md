From Bohemia Interactive Community

[![Logo A0.png](/wikidata/images/thumb/0/04/Logo_A0.png/30px-Logo_A0.png)](offline_stub "Category:Introduced with Operation Flashpoint version 1.85") [1.85](offline_stub "Category:Introduced with Operation Flashpoint version 1.85")[![ofpe logo.png](/wikidata/images/thumb/b/b3/ofpe_logo.png/30px-ofpe_logo.png)](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00")[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Defines the action performed when user clicks in map by executing command string. The code is executed on every click, until the **command** is

    * removed via onMapSingleClick "", or
    * replaced by onMapSingleClick "SomeOtherCommand(s)"

    In Arma 3 the code should return [true](true "true") only if you wish to override default engine handling of the mouse click on map (see [Example 4](#Example_4)).  
    For older games, when click is processed, code should ultimately return [true](true "true") back to the engine. If [false](false "false") is returned, default processing by the game engine is done.
    Return value of any other type (including [Nothing](Nothing "Nothing")) is an error. In such case default processing by the game engine is done, and error message may be displayed.

    [![Arma 3](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/48px-Arma_3_logo_black.png)](offline_stub "Arma 3")

    Since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.58") [1.58](offline_stub "Category:Introduced with Arma 3 version 1.58") the stackable [MapSingleClick](Arma_3__Mission_Event_Handlers#MapSingleClick "Arma 3: Mission Event Handlers") Mission Event Handler is available and should be used instead.

Groups:
:   [Map](offline_stub "Category:Command Group: Map")[Event Handlers](offline_stub "Category:Command Group: Event Handlers")

### Syntax

Syntax:
:   onMapSingleClick command

Parameters:
:   command: [String](String "String") or [Code](Code "Code") - code executed on click. The following variables are available:

    * _pos: [Position2D](Position#Introduction "Position") - clicked position
    * _units: [Array](Array "Array") of [Objects](Object "Object") - units which were selected (via function keys) **before** opening the map (*may be non-functional in Arma*)
    * _shift: [Boolean](Boolean "Boolean") - Whether `⇧ Shift` was pressed when clicking on the map
    * _alt: [Boolean](Boolean "Boolean") - Whether `Alt` was pressed when clicking on the map

Return Value:
:   [Nothing](Nothing "Nothing")

### Alternative Syntax

Syntax:
:   params onMapSingleClick command

Parameters:
:   params: [Anything](Anything "Anything")
:   command: [String](String "String") or [Code](Code "Code") - code executed on click. The following variables are available:

    * _this: [Anything](Anything "Anything") - Params passed to onMapSingleClick
    * _pos: [Position2D](Position#Introduction "Position") - clicked position
    * _units: [Array](Array "Array") of [Objects](Object "Object") - units which were selected (via function keys) **before** opening the map (*may be non-functional in Arma*)
    * _shift: [Boolean](Boolean "Boolean") - Whether `⇧ Shift` was pressed when clicking on the map
    * _alt: [Boolean](Boolean "Boolean") - Whether `Alt` was pressed when clicking on the map

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   **Armed Assault:** Creates a soldier unit at the position clicked:

    onMapSingleClick "'SoldierWB' createUnit [_pos, group player]; true";

Example 2:
:   **Armed Assault:** Orders "grp1" to move to position clicked. Disables further map-click actions:

    onMapSingleClick "grp1 move _pos; onMapSingleClick ''; true";

Example 3:
:   **Operation Flashpoint:** Single quotes cannot be used for string definition, so two double-quotes have to be used instead:

    onMapSingleClick "'SoldierWB' createUnit [_pos, group player]; true";

Example 4:
:   // The following code will disable Shift+click waypoint marker creation
    onMapSingleClick {_shift};

Example 5:
:   // Pass params to onMapSingleClick code
    <player> onMapSingleClick { <hint> ("Hello " [+](_) <name> [_this](Magic_Variables#this)) }; // Hello KK

Example 6:
:   // Pass params to onMapSingleClick code -and- disable Shift+click waypoint marker creation
    <player> onMapSingleClick "hint (""Hello "" + name _this); _shift"; // Hello KK

### Additional Information

See also:
:   [onGroupIconClick](onGroupIconClick "onGroupIconClick")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=onMapSingleClick&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[General Barron](offline_stub "User:General Barron") - [c](offline_stub "Special:Contributions/General Barron")
:   Posted on Jul 08, 2009 - 02:25 (UTC)
:   See my [Multiple OnMapSingleClick](http://www.ofpec.com/editors-depot/index.php?action=details&id=292&game=ArmA) script to allow you to add multiple events to the onMapSingleClick event. Some minor editing of the scripts would be required to use them in Arma.

[Killzone_Kid](offline_stub "User:Killzone Kid") - [c](offline_stub "Special:Contributions/Killzone Kid")
:   Posted on Apr 01, 2016 - 00:25 (UTC)
:   _units param is supposed to return what [groupSelectedUnits](groupSelectedUnits "groupSelectedUnits") returns. Player must be [leader](leader "leader") and some [units](units "units") in the [group](group "group") must be selected on the group bar. However selected units are connected with group orders menu, which interferes with map click. In other words, when you click on the main map, the map gets focus and group orders menu closes, deselecting any selected unit, so _units is [] pretty much all the time.

Retrieved from "<https://community.bistudio.com/wiki?title=onMapSingleClick&oldid=377823>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Operation Flashpoint version 1.85](offline_stub "Category:Introduced with Operation Flashpoint version 1.85")
* [Operation Flashpoint: New Scripting Commands](offline_stub "Category:Operation Flashpoint: New Scripting Commands")
* [Operation Flashpoint: Scripting Commands](offline_stub "Category:Operation Flashpoint: Scripting Commands")
* [Operation Flashpoint: Elite: Scripting Commands](offline_stub "Category:Operation Flashpoint: Elite: Scripting Commands")
* [ArmA: Armed Assault: Scripting Commands](offline_stub "Category:ArmA: Armed Assault: Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Map](offline_stub "Category:Command Group: Map")
* [Command Group: Event Handlers](offline_stub "Category:Command Group: Event Handlers")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")