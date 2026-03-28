From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.06") [2.06](offline_stub "Category:Introduced with Arma 3 version 2.06")

Hover & click on the images for description

### Description

Description:
:   Sets position and size of the given map control and recalculates control center. The effect is immediate and no [ctrlCommit](ctrlCommit "ctrlCommit") is necessary, unlike with [ctrlSetPosition](ctrlSetPosition "ctrlSetPosition") command.

    ⓘ

    The [Map control](CT_MAP "CT MAP") is different from other controls and normally does not behave well inside [Controls Groups](CT_CONTROLS_GROUP "CT CONTROLS GROUP"). When this command is used on the [Map control](CT_MAP "CT MAP") inside a [Controls Group](CT_CONTROLS_GROUP "CT CONTROLS GROUP"), The *x* and *y* will be treated as relative position to the top left of [Controls Group](CT_CONTROLS_GROUP "CT CONTROLS GROUP"). Use this command to set position before you use [ctrlMapAnimAdd](ctrlMapAnimAdd "ctrlMapAnimAdd"). Use this command to update [Map control](CT_MAP "CT MAP") after its position or size had been changed or the [Map control](CT_MAP "CT MAP") was created dynamically (Example 2). If you move [Controls Group](CT_CONTROLS_GROUP "CT CONTROLS GROUP"), use this command to refresh [Map control](CT_MAP "CT MAP") (Example 3).

Groups:
:   [GUI Control - Map](offline_stub "Category:Command Group: GUI Control - Map")

### Syntax

Syntax:
:   map ctrlMapSetPosition [x, y, w, h]

Parameters:
:   map: [Control](Control "Control") - [Map control](CT_MAP "CT MAP")
:   x: [Number](Number "Number") - (Optional) Left top x of map control
:   y: [Number](Number "Number") - (Optional) Left top y of map control
:   w: [Number](Number "Number") - (Optional) Width of map control
:   h: [Number](Number "Number") - (Optional) Height of map control

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   _map ctrlMapSetPosition [0,0,1,1];

Example 2:
:   _map <ctrlSetPosition> [0.5, 0.5, 0.5, 0.5];
    _map <ctrlCommit> 0;
    _map ctrlMapSetPosition []; // sync

Example 3:
:   <with> <localNamespace> <do>
    {
    <private> _display [=](a___b) <findDisplay> 46 <createDisplay> "RscDisplayEmpty";
    <private> _ctrlGroup [=](a___b) _display <ctrlCreate> ["RscControlsGroup", -1];
    <private> _ctrlText [=](a___b) _display <ctrlCreate> ["RscText", -1, _ctrlGroup];
    _ctrltext <ctrlSetPosition> [0, 0, 1, 1];
    _ctrlText <ctrlSetBackgroundColor> [1, 0, 0, 0.5];
    _ctrlText <ctrlCommit> 0;
    <private> _ctrlMap [=](a___b) _display <ctrlCreate> ["RscMapControl", -1, _ctrlGroup];
    _ctrlMap ctrlMapSetPosition [0, 0, 0.5, 0.5]; // effect is immediate
    _ctrlMap <ctrlMapAnimAdd> [0, <ctrlMapScale> _ctrlMap, <player>];
    <ctrlMapAnimCommit> _ctrlMap;
    _ctrlGroup <ctrlSetPosition> [<safeZoneX>, <safeZoneY>, 1, 1];
    _ctrlGroup <ctrlCommit> 0.3; // non instant transition
    _ctrlMap ctrlMapSetPosition []; // instant sync to new _ctrlGroup position
    };

### Additional Information

See also:
:   [ctrlMapPosition](ctrlMapPosition "ctrlMapPosition") [ctrlSetPosition](ctrlSetPosition "ctrlSetPosition") [ctrlMapAnimAdd](ctrlMapAnimAdd "ctrlMapAnimAdd") [ctrlCreate](ctrlCreate "ctrlCreate")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=ctrlMapSetPosition&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=ctrlMapSetPosition&oldid=352027>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 2.06](offline_stub "Category:Introduced with Arma 3 version 2.06")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: GUI Control - Map](offline_stub "Category:Command Group: GUI Control - Map")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")