From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.26") [1.26](offline_stub "Category:Introduced with Arma 3 version 1.26")

Hover & click on the images for description

### Description

Description:
:   Creates a new control in the given display.  
    The control class could be an existing class from the  [main config](configFile "configFile") or a custom class defined in the  [mission config](missionConfigFile "missionConfigFile").
    The main config is searched first, if the class does not exist there, the mission config is searched.
    Some of the common controls defined in the main config that can be used with this command:
    Show list

    ⓘ

    This list contains controls which are guaranteed to work with this command. However, controls not listed here should work as well - as long as they are properly defined.

    | Class | Description | Available since |
    | --- | --- | --- |
    | RscText | simple text box |  |
    | RscStructuredText | text box which supports [structured text](Structured_Text "Structured Text") |  |
    | RscTextMulti | simple multiline text box |  |
    | RscPicture | simple picture box |  |
    | RscPictureKeepAspect | picture box that doesn't stretch picture |  |
    | RscEdit | input box |  |
    | RscEditMulti | multiline input box |  |
    | RscEditReadOnly | input box with  [canModify = false;](DialogControls-EditBox "DialogControls-EditBox") | [Arma 3 logo black.png](offline_stub "Category:Introduced with Arma 3 version 1.98") [1.98](offline_stub "Category:Introduced with Arma 3 version 1.98") |
    | RscEditMultiReadOnly | multiline input box with  [canModify = false;](DialogControls-EditBox "DialogControls-EditBox") | [Arma 3 logo black.png](offline_stub "Category:Introduced with Arma 3 version 1.98") [1.98](offline_stub "Category:Introduced with Arma 3 version 1.98") |
    | RscTree | tree view control |  |
    | RscTreeMulti | multi-select tree view | [Arma 3 logo black.png](offline_stub "Category:Introduced with Arma 3 version 2.02") [2.02](offline_stub "Category:Introduced with Arma 3 version 2.02") |
    | RscTreeSearch | searchable tree view control (see Example 4) |  |
    | RscVideo | picture control with autostart for video texture (see [BIS_fnc_playVideo](BIS_fnc_playVideo "BIS fnc playVideo")) |  |
    | RscVideoKeepAspect | picture control for video to keep original video aspect ratio |  |
    | RscButtonMenuBIKI | shortcut button with url pointing to "<https://community.bistudio.com/wiki/>" | [Arma 3 logo black.png](offline_stub "Category:Introduced with Arma 3 version 1.98") [1.98](offline_stub "Category:Introduced with Arma 3 version 1.98") |
    | RscControlsGroup | default controls group |  |
    | RscControlsGroupNoScrollbars | controls group without scrollbars |  |
    | RscControlsGroupNoHScrollbars | controls group without horizontal scrollbar |  |
    | RscControlsGroupNoVScrollbars | controls group without vertical scrollbar |  |

    [↑ Back to spoiler's top](#bikisp69c14c2e74d52)

    ⚠

    If you are creating [CT_MAP](CT_MAP "CT MAP") control dynamically, use [ctrlMapSetPosition](ctrlMapSetPosition "ctrlMapSetPosition") to update control position instead of [ctrlSetPosition](ctrlSetPosition "ctrlSetPosition").

Groups:
:   [GUI Control](offline_stub "Category:Command Group: GUI Control")

### Syntax

Syntax:
:   display ctrlCreate [class, idc, controlsGroup]

Parameters:
:   display: [Display](Display "Display") - display in which control will be created
:   class: [String](String "String") or [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.14") [2.14](offline_stub "Category:Introduced with Arma 3 version 2.14") [Config](Config "Config") - existing classname (see [ctrlCreate/classnames](ctrlCreate_classnames "ctrlCreate/classnames")) of the new control; [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.70") [1.70](offline_stub "Category:Introduced with Arma 3 version 1.70") it is possible to use classes defined in mission config
:   idc: [Number](Number "Number") - IDC of the new control. Use -1 if not needed. Using 0 will use the IDC that is provided by the class.

    ⚠

    Be careful when setting the IDC to -1 if the GUI also contains a [CT_LISTNBOX](CT_LISTNBOX "CT LISTNBOX") since idcLeft and idcRight by default have `idc = -1;`.
:   controlsGroup: [Control](Control "Control") - (Optional, default [controlNull](controlNull "controlNull")) creates controls in existing controls group

Return Value:
:   [Control](Control "Control")

### Examples

Example 1:
:   _display ctrlCreate ["RscText", 1234];

Example 2:
:   _map [=](a___b) <findDisplay> 46 ctrlCreate ["RscMapControl", -1];
    _multiLineText [=](a___b) <findDisplay> 46 ctrlCreate ["RscTextMulti", -1];
    _multiLineEdit [=](a___b) <findDisplay> 46 ctrlCreate ["RscEditMulti", -1];

Example 3:
:   myControl [=](a___b) <findDisplay> 0 ctrlCreate ["RscText", 1234, <findDisplay> 0 <displayCtrl> 2300];

Example 4:
:   Create Tree View control with search. Available RscTreeSearch class is hardcoded to be used with RscEdit with idc 645.
    Example below demonstrates how to. After tree is generated, try typing something in the top box.

    0 <spawn>
    {
    <disableSerialization>;
    _display [=](a___b) (<if> (<is3DEN>) <then> {<findDisplay> 313} <else> {[] <call> <BIS_fnc_displayMission>}) <createDisplay> "RscDisplayEmpty";
    _edit [=](a___b) _display ctrlCreate ["RscEdit", 645];
    _edit <ctrlSetPosition> [0,0,1,0.04];
    _edit <ctrlSetBackgroundColor> [0,0,0,1];
    _edit <ctrlCommit> 0;
    _tv [=](a___b) _display ctrlCreate ["RscTreeSearch", -1];
    _tv <ctrlSetFont> "EtelkaMonospacePro";
    _tv <ctrlSetFontHeight> 0.03;
    _tv <ctrlSetPosition> [0,0.06,1,0.94];
    _tv <ctrlSetBackgroundColor> [0,0,0,1];
    _tv <ctrlCommit> 0;
    _classes [=](a___b) "true" <configClasses> (<configFile> [>>](config_greater_greater_name) "CfgVehicles");
    <for> "_i" <from> 0 <to> 5 <do>
    {
    _tv <tvAdd> [[], <configName> <selectRandom> _classes];
    <for> "_j" <from> 0 <to> 5 <do>
    {
    _tv <tvAdd> [[_i], <configName> <selectRandom> _classes];
    <for> "_k" <from> 0 <to> 5 <do>
    {
    _tv <tvAdd> [[_i, _j], <configName> <selectRandom> _classes];
    <for> "_n" <from> 0 <to> 5 <do>
    {
    _tv <tvAdd> [[_i, _j, _k], <configName> <selectRandom> _classes];
    };
    };
    };
    };
    };

Example 5:
:   Create a simple submit edit box and show content in hint:

    <disableSerialization>;
    <private> _display [=](a___b) <findDisplay> 46 <createDisplay> "RscDisplayEmpty";
    <private> _ctrlGroup [=](a___b) _display ctrlCreate ["RscControlsGroupNoScrollbars", -1];
    <private> _ctrlBackground [=](a___b) _display ctrlCreate ["RscTextMulti", -1, _ctrlGroup];
    IDD_EDIT_BOX [=](a___b) 123;
    <private> _ctrlEdit [=](a___b) _display ctrlCreate ["RscEditMulti", IDD_EDIT_BOX, _ctrlGroup];
    <private> _ctrlButton [=](a___b) _display ctrlCreate ["RscShortcutButton", -1, _ctrlGroup];
    _ctrlGroup <ctrlSetPosition> [0.5, 0.5, 0, 0];
    _ctrlGroup <ctrlCommit> 0;
    _ctrlBackground <ctrlSetPosition> [0, 0, 0.5, 0.5];
    _ctrlBackground <ctrlSetBackgroundColor> [0.5, 0.5, 0.5, 0.9];
    _ctrlBackground <ctrlSetText> "ENTER TEXT:";
    _ctrlBackground <ctrlEnable> <false>;
    _ctrlBackground <ctrlCommit> 0;
    _ctrlEdit <ctrlSetPosition> [0.01, 0.05, 0.48, 0.34];
    _ctrlEdit <ctrlSetBackgroundColor> [0, 0, 0, 0.5];
    _ctrlEdit <ctrlCommit> 0;
    _ctrlButton <ctrlSetPosition> [0.185, 0.42, 0.13, 0.05];
    _ctrlButton <ctrlCommit> 0;
    _ctrlButton <ctrlSetText> "SUBMIT";
    _ctrlButton <ctrlAddEventHandler> ["ButtonClick",
    {
    <params> ["_ctrl"];
    _display [=](a___b) <ctrlParent> _ctrl;
    _text [=](a___b) <ctrlText> (_display <displayCtrl> IDD_EDIT_BOX);
    <if> (_text [==](a____b) "") <then> { _text [=](a___b) "EMPTY" };
    <hint> _text;
    _display <closeDisplay> 1;
    }];
    <ctrlSetFocus> _ctrlEdit;
    _ctrlGroup <ctrlSetPosition> [0.25, 0.25, 0.5, 0.5];
    _ctrlGroup <ctrlCommit> 0.1;
    <playSound> "Hint3";

Example 6:
:   // since Arma 3 v2.14
    <findDisplay> 46 <createDisplay> "RscDisplayEmpty" ctrlCreate [<configFile> [>>](config_greater_greater_name) "RscDisplayBootcampMsgBox" [>>](config_greater_greater_name) "controls" [>>](config_greater_greater_name) "BootcampMessageBox", -1];

Example 7:
:   // Creates a vertical slider. Execute in [Eden Editor](Eden_Editor "Eden Editor")
    <private> _display [=](a___b) <findDisplay> 313 <createDisplay> "RscDisplayEmpty";
    <private> _ctrlSlider [=](a___b) _display ctrlCreate ["ctrlSliderV", -1];
    _ctrlSlider <ctrlSetPosition>
    [
    0.5 <-> 0.5 [*](a___b) <pixelGrid> [*](a___b) <pixelW> [*](a___b) 10,
    0.5 <-> 0.5 [*](a___b) <pixelGrid> [*](a___b) <pixelH> [*](a___b) 40,
    0.5 [*](a___b) <pixelGrid> [*](a___b) <pixelW> [*](a___b) 20,
    0.5 [*](a___b) <pixelGrid> [*](a___b) <pixelH> [*](a___b) 80
    ];
    _ctrlSlider <ctrlCommit> 0;

Example 8:
:   // The following script creates a button that follows the position of the player unit in [Eden Editor](Eden_Editor "Eden Editor")
    <if> (<isNull> <player>) <exitWith> {["Place a player entity first", 1] <call> <BIS_fnc_3DENNotification>};
    <private> _display [=](a___b) <findDisplay> 313;
    <private> _ctrlButton [=](a___b) _display ctrlCreate ["ctrlButton", 1234];
    _ctrlButton <ctrlSetText> "Delete Me";
    _ctrlButton <ctrlAddEventHandler> ["ButtonClick",
    {
    <params> ["_ctrlButton"];
    <onEachFrame> {};
    _ctrlButton <spawn> {<sleep> 0.05; <ctrlDelete> [_this](Magic_Variables#this)};
    }];
    <onEachFrame>
    {
    <private> _ctrlButton [=](a___b) <findDisplay> 313 <displayCtrl> 1234;
    <if> (<isNull> <player>) <exitWith> {};
    (<worldToScreen> <getPosWorld> <player>) <params> ["_xPos", "_yPos"];
    _ctrlButton <ctrlSetPosition> [_xPos, _yPos, 0.1 [*](a___b) <safeZoneW>, 0.05 [*](a___b) <safeZoneH>];
    _ctrlButton <ctrlCommit> 0;
    };

### Additional Information

See also:
:   [ctrlMapSetPosition](ctrlMapSetPosition "ctrlMapSetPosition") [allControls](allControls "allControls") [allDisplays](allDisplays "allDisplays") [controlsGroupCtrl](controlsGroupCtrl "controlsGroupCtrl") [ctrlDelete](ctrlDelete "ctrlDelete") [ctrlModel](ctrlModel "ctrlModel") [ctrlSetModel](ctrlSetModel "ctrlSetModel") [ctrlPosition](ctrlPosition "ctrlPosition") [ctrlSetPosition](ctrlSetPosition "ctrlSetPosition") [ctrlClassName](ctrlClassName "ctrlClassName") [ctrlModelScale](ctrlModelScale "ctrlModelScale") [ctrlSetModelScale](ctrlSetModelScale "ctrlSetModelScale") [ctrlModelDirAndUp](ctrlModelDirAndUp "ctrlModelDirAndUp") [ctrlSetModelDirAndUp](ctrlSetModelDirAndUp "ctrlSetModelDirAndUp") [displayParent](displayParent "displayParent")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=ctrlCreate&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=ctrlCreate&oldid=378109>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.26](offline_stub "Category:Introduced with Arma 3 version 1.26")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: GUI Control](offline_stub "Category:Command Group: GUI Control")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")