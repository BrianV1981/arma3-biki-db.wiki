From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.00") [2.00](offline_stub "Category:Introduced with Arma 3 version 2.00")

Hover & click on the images for description

### Description

Description:
:   Sets scroll values for current scrollbars in range 0..1 for the following controls:

    * [CT_CONTROLS_TABLE](CT_CONTROLS_TABLE "CT CONTROLS TABLE")
    * [CT_CONTROLS_GROUP](CT_CONTROLS_GROUP "CT CONTROLS GROUP")
    * [CT_TREE](CT_TREE "CT TREE")
    * [CT_LISTBOX](CT_LISTBOX "CT LISTBOX")
    * [CT_COMBO](CT_COMBO "CT COMBO")
    * [CT_XCOMBO](CT_XCOMBO "CT XCOMBO")
    * [CT_LISTNBOX](CT_LISTNBOX "CT LISTNBOX")
    * [CT_LISTNBOX_CHECKABLE](CT_LISTNBOX_CHECKABLE "CT LISTNBOX CHECKABLE")

Groups:
:   [GUI Control](offline_stub "Category:Command Group: GUI Control")

### Syntax

Syntax:
:   control ctrlSetScrollValues [vScrollValue, hScrollValue]

Parameters:
:   control: [Control](Control "Control")
:   vScrollValue: [Number](Number "Number") - vertical scroll value in 0..1 range. -1 to skip
:   hScrollValue: [Number](Number "Number") - horizontal scroll value in 0..1 range. -1 to skip

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   _ctrlGrp ctrlSetScrollValues [-1, 0.5];

Example 2:
:   // ControlsGroup
    <private> _disp [=](a___b) <findDisplay> 46 <createDisplay> "RscDisplayEmpty";
    <private> _ctrlGrp [=](a___b) _disp <ctrlCreate> ["RscControlsGroup", -1];
    <private> _ctrl [=](a___b) _disp <ctrlCreate> ["RscTree", -1, _ctrlGrp];
    _ctrl <tvAdd> [[], "Root"];
    <for> "_i" <from> 1 <to> 25 <do>
    {
    _ctrl <tvAdd> [[0], <format> ["Tree Item %1", _i]];
    };
    _ctrl <ctrlSetPosition> [0,0,0.3,1.2];
    _ctrl <ctrlCommit> 0;
    <tvExpandAll> _ctrl;
    _ctrlGrp <ctrlSetPosition> [0,0,0.2,0.3];
    _ctrlGrp <ctrlCommit> 0;
    <uiNamespace> <setVariable> ["_ctrl", _ctrlGrp];
    <onEachFrame>
    {
    <hintSilent> <str> <ctrlScrollValues> (<uiNamespace> <getVariable> ["_ctrl", <controlNull>]);
    };
    0 <spawn>
    {
    <sleep> 1;
    <uiNamespace> <getVariable> ["_ctrl", <controlNull>] ctrlSetScrollValues [0.3, -1];
    <sleep> 1;
    <uiNamespace> <getVariable> ["_ctrl", <controlNull>] ctrlSetScrollValues [-1, 0.3];
    <sleep> 1;
    <uiNamespace> <getVariable> ["_ctrl", <controlNull>] ctrlSetScrollValues [0.7, -1];
    <sleep> 1;
    <uiNamespace> <getVariable> ["_ctrl", <controlNull>] ctrlSetScrollValues [-1, 0.7];
    };

### Additional Information

See also:
:   [ctrlScrollValues](ctrlScrollValues "ctrlScrollValues") [sliderSetPosition](sliderSetPosition "sliderSetPosition") [progressSetPosition](progressSetPosition "progressSetPosition")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=ctrlSetScrollValues&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=ctrlSetScrollValues&oldid=338941>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 2.00](offline_stub "Category:Introduced with Arma 3 version 2.00")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: GUI Control](offline_stub "Category:Command Group: GUI Control")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")