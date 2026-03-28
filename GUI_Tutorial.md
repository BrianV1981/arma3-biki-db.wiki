From Bohemia Interactive Community

Categories: [Arma: Tutorials](offline_stub "Category:Arma: Tutorials")[GUI Topics](offline_stub "Category:GUI Topics")

This page will teach you how to create your very own User Interface for Arma.  
The second part of this page will dive deeper into the possibilities for creating User Interfaces for Arma 3.

# The Basics

### Terminology

Before we begin, let us define a few words:

| Term | Meaning |
| --- | --- |
| UI | **U**ser **I**nterface. This is a general term that describes anything on a screen that can interface with the user. |
| GUI | **G**raphical **U**ser **I**nterface. a more specific version of UI. It refers to a user interface that has a graphical appearance. |
| Dialog/Display | Both of them refer to a Graphical User Interface, but within the context of Arma, there are small differences between the two, which is explained [later in this page](#createDialog_vs_createDisplay_vs_cutRsc). |
| HUD | **H**eads-**u**p-**D**isplay. A type of display meant for showing information without affecting the ability of the user to move and look around. |
| UIEH | **U**ser **I**nterface **E**vent **H**andler. Specific events can happen inside User Interface, for example: when the mouse cursor enters a specific area of the User Interface. If a Handler for that particular event has been created, it will execute any code which has been assigned to that handler. More details about this [can be found later in this page](#User_Interface_Event_Handlers). |

## Config

You will need files for the following parts:

* A config
* Basic control classes
* A display config

Your folder structure could look something like this:
`mission.World/
├── mission.sqm
├── description.ext
├── UI/
│ ├── BaseControls.hpp
│ ├── RscDisplayName.hpp`

If you are making a mod the description.ext will be called config.cpp and there is no mission.sqm. For an introduction to creating mods, see [Creating An Addon](Arma_3__Creating_an_Addon "Arma 3: Creating an Addon"). We will call the description.ext and config.cpp the main config to cover both.

### Main Config Content

All display classes are defined in here. Since the config can get very long we will instead include the files in one another with the #include [preprocessor](PreProcessor_Commands#.23include "PreProcessor Commands"):

```
#include "UI\BaseControls.hpp"
#include "UI\RscDisplayName.hpp"
```

### Parent Controls

Also known as base controls. They are the controls that we will be inheriting from. This means that we will copy the content of the parent class without having to rewrite every class. Each parent class has its own unique functionality or appearance determined by their attributes, for example the color of the background is determined by the colorBackground attribute. If we inherit from this parent class then our dialog control will have the same background color as the parent class. The concept of class inheritance is explained [here](Class_Inheritance "Class Inheritance"). There are three ways to declare these base classes.

#### Import Classes Via import Keyword (Mission Only)

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.02") [2.02](offline_stub "Category:Introduced with Arma 3 version 2.02") You can use the base classes from the game config by using the [import](import__Config_ "import (Config)") keyword:

```
import RscObject;
import RscText;
import RscFrame;
import RscLine;
import RscProgress;
import RscPicture;
import RscPictureKeepAspect;
import RscVideo;
import RscHTML;
import RscButton;
import RscShortcutButton;
import RscEdit;
import RscCombo;
import RscListBox;
import RscListNBox;
import RscXListBox;
import RscTree;
import RscSlider;
import RscXSliderH;
import RscActiveText;
import RscActivePicture;
import RscActivePictureKeepAspect;
import RscStructuredText;
import RscToolbox;
import RscControlsGroup;
import RscControlsGroupNoScrollbars;
import RscControlsGroupNoHScrollbars;
import RscControlsGroupNoVScrollbars;
import RscButtonTextOnly;
import RscButtonMenu;
import RscButtonMenuOK;
import RscButtonMenuCancel;
import RscButtonMenuSteam;
import RscMapControl;
import RscMapControlEmpty;
import RscCheckBox;
```

#### Declare Classes (Addon Only)

We have access to the classes from the game's config when we declare them beforehand.

```
class RscObject;
class RscText;
class RscFrame;
class RscLine;
class RscProgress;
class RscPicture;
class RscPictureKeepAspect;
class RscVideo;
class RscHTML;
class RscButton;
class RscShortcutButton;
class RscEdit;
class RscCombo;
class RscListBox;
class RscListNBox;
class RscXListBox;
class RscTree;
class RscSlider;
class RscXSliderH;
class RscActiveText;
class RscActivePicture;
class RscActivePictureKeepAspect;
class RscStructuredText;
class RscToolbox;
class RscControlsGroup;
class RscControlsGroupNoScrollbars;
class RscControlsGroupNoHScrollbars;
class RscControlsGroupNoVScrollbars;
class RscButtonTextOnly;
class RscButtonMenu;
class RscButtonMenuOK;
class RscButtonMenuCancel;
class RscButtonMenuSteam;
class RscMapControl;
class RscMapControlEmpty;
class RscCheckBox;
```

#### Export Classes Via BIS_fnc_exportGUIBaseClasses

🕖

This information is **obsolete**.

Run this command from the debug console:

["Default"] <call> <BIS_fnc_exportGUIBaseClasses>;

The result is copied to the clipboard. Paste it into BaseControls.hpp.

### Display Config

A display class looks like this:

```
class RscDisplayName
{
	idd = 1234;
	class ControlsBackground
	{
	};
	class Controls
	{
	};
};
```

RscDisplayName is the name of the display which will be used in the [createDisplay](createDisplay "createDisplay")/[createDialog](createDialog "createDialog") commands.  
idd is the identification number for the display. It is used in the [findDisplay](findDisplay "findDisplay") command. It is mandatory to have it defined. If you don't intend to use the idd you can set it to -1.  
ControlsBackground contains all controls that should stay in the background, for example the dark background of the display.  
Controls contains all important controls, for example buttons.

#### Controls Config

The most common way to create a UI in Arma 3 is via the [Arma 3: User Interface Editor](Arma_3__User_Interface_Editor "Arma 3: User Interface Editor"). The BIKI page contains a tutorial on it too. You might also be interested in some of the external UI editors listed [here](https://forums.bohemia.net/forums/topic/226269-tools-utilities-compilation-list-for-arma3/).

A possible output from the GUI Editor might look like this:

```
class RscButton_1600: RscButton
{
	idc = 1600;
	x = GUI_GRID_CENTER_X + 0 * GUI_GRID_CENTER_W;
	y = GUI_GRID_CENTER_Y + 0 * GUI_GRID_CENTER_H;
	w = 40 * GUI_GRID_CENTER_W;
	h = 25 * GUI_GRID_CENTER_H;
};
```

The idc is the identification number for a control. It is used in the [displayCtrl](displayCtrl "displayCtrl") command and can be returned by the [ctrlIDC](ctrlIDC "ctrlIDC") command.  
x and y determine the position of the control. w and h determine the size. These numbers are given in [screen coordinates](Arma_3__GUI_Coordinates "Arma 3: GUI Coordinates"). They are somewhat complicated so read about them on the linked page. In the example the GUI_GRID_CENTER_X/Y/W/H macro is used to keep the UI in the middle of the screen on all possible screen resolutions and UI sizes.  
Apart from the editable attributes in the GUI Editor there are even more. Which exactly depends on the type of the control. Here is an overview over all available control types (CTs).

| Control Types / MACRO (TYPE VALUE) | |
| --- | --- |
| Text/Image/Video | [CT_STATIC](CT_STATIC "CT STATIC") (0) | [CT_EDIT](CT_EDIT "CT EDIT") (2) | [CT_HTML](CT_HTML "CT HTML") (9) | [CT_STRUCTURED_TEXT](CT_STRUCTURED_TEXT "CT STRUCTURED TEXT") (13) |
| Buttons | [CT_BUTTON](CT_BUTTON "CT BUTTON") (1) | [CT_ACTIVETEXT](CT_ACTIVETEXT "CT ACTIVETEXT") (11) | [CT_SHORTCUTBUTTON](CT_SHORTCUTBUTTON "CT SHORTCUTBUTTON") (16) | [CT_CHECKBOX](CT_CHECKBOX "CT CHECKBOX") (77) | [CT_XBUTTON](CT_XBUTTON "CT XBUTTON") (41) |
| Lists | [CT_COMBO](CT_COMBO "CT COMBO") (4) | [CT_TOOLBOX](CT_TOOLBOX "CT TOOLBOX") (6) | [CT_CHECKBOXES](CT_CHECKBOXES "CT CHECKBOXES") (7) | [CT_TREE](CT_TREE "CT TREE") (12) | [CT_CONTROLS_TABLE](CT_CONTROLS_TABLE "CT CONTROLS TABLE") (19) | [CT_XCOMBO](CT_XCOMBO "CT XCOMBO") (44) | [CT_LISTBOX](CT_LISTBOX "CT LISTBOX") (5) | [CT_LISTNBOX](CT_LISTNBOX "CT LISTNBOX") (102) | [CT_LISTNBOX_CHECKABLE](CT_LISTNBOX_CHECKABLE "CT LISTNBOX CHECKABLE") (104) | [CT_XLISTBOX](CT_XLISTBOX "CT XLISTBOX") (45) |
| 3D Objects | [CT_OBJECT](CT_OBJECT "CT OBJECT") (80) | [CT_OBJECT_ZOOM](CT_OBJECT_ZOOM "CT OBJECT ZOOM") (81) | [CT_OBJECT_CONTAINER](CT_OBJECT_CONTAINER "CT OBJECT CONTAINER") (82) | [CT_OBJECT_CONT_ANIM](CT_OBJECT_CONT_ANIM "CT OBJECT CONT ANIM") (83) |
| Maps | [CT_MAP](CT_MAP "CT MAP") (100) | [CT_MAP_MAIN](CT_MAP_MAIN "CT MAP MAIN") (101) |
| Meta | [CT_SLIDER](CT_SLIDER "CT SLIDER") (3) | [CT_XSLIDER](CT_XSLIDER "CT XSLIDER") (43) | [CT_PROGRESS](CT_PROGRESS "CT PROGRESS") (8) | [CT_CONTROLS_GROUP](CT_CONTROLS_GROUP "CT CONTROLS GROUP") (15) | [CT_WEBBROWSER](CT_WEBBROWSER "CT WEBBROWSER") (106) | [CT_EXTENSION](CT_EXTENSION "CT EXTENSION") (107) |
| Menu | [CT_CONTEXT_MENU](CT_CONTEXT_MENU "CT CONTEXT MENU") (14) | [CT_MENU](CT_MENU "CT MENU") (46) | [CT_MENU_STRIP](CT_MENU_STRIP "CT MENU STRIP") (47) |
| Unknown | [CT_STATIC_SKEW](CT_STATIC_SKEW "CT STATIC SKEW") (10) | [CT_HITZONES](CT_HITZONES "CT HITZONES") (17) | [CT_VEHICLETOGGLES](CT_VEHICLETOGGLES "CT VEHICLETOGGLES") (18) | [CT_XKEYDESC](CT_XKEYDESC "CT XKEYDESC") (40) | [CT_ANIMATED_TEXTURE](CT_ANIMATED_TEXTURE "CT ANIMATED TEXTURE") (45) | [CT_LINEBREAK](CT_LINEBREAK "CT LINEBREAK") (98) | [CT_USER](CT_USER "CT USER") (99) | [CT_ITEMSLOT](CT_ITEMSLOT "CT ITEMSLOT") (103) | [CT_VEHICLE_DIRECTION](CT_VEHICLE_DIRECTION "CT VEHICLE DIRECTION") (105) |

### HUDs

A Head-Up-Display is just another type of display in Arma 3. All of the above applies to them too. The differences are:

* The player will be able to move and look around while the display is open but can not interact with it.
* The display class has to be listed as part of the RscTitles class:

```
#include "UI\BaseControls.hpp"
class RscTitles
{
	#include "UI\RscMyHUD.hpp"
};
```

* The display class needs the duration attribute. It determines how long the display will stay on screen. You can choose a large number to make it stay "forever", for example 10^6 (scientific notation: 1e+6) seconds.

```
class RscMyHUD
{
	idd = -1;
	duration = 1e+6;
	{ // ...
```

* The commands for controlling the display are also different:
  + HUDs are created with [cutRsc](cutRsc "cutRsc").
  + [findDisplay](findDisplay "findDisplay") does not work on RscTitles displays. Save the display as a variable to [uiNamespace](uiNamespace "uiNamespace") instead. You can get the display with the following code:

<uiNamespace> <getVariable> ["RscMyHUD", <displayNull>];

```
class RscMyHUD
{
	idd = -1;
	onLoad = "uiNamespace setVariable ['RscMyHUD', _this select 0];";
	duration = 1e+6;
	class Controls
	{ // ...
```

## Scripting

To bring your dialog to life you will need to know how to influence it with sqf commands. A list of all available UI related commands can be found [here](offline_stub "Category:Command Group: GUI Control"). A list of GUI related functions can be found [here](offline_stub "Category:Function Group: GUI"). Some control types have special commands such as [lbAdd](lbAdd "lbAdd") to add an item to a listbox. A list of commands that are related to the control type can be found on the control type's BIKI page.

### createDialog vs createDisplay vs cutRsc

[createDialog](createDialog "createDialog"), [createDisplay](createDisplay "createDisplay") and [cutRsc](cutRsc "cutRsc") (for [HUDs](#HUDs)) all have their own unique use cases. Here is an overview of what each command does or does not do:

|  | [createDialog](createDialog "createDialog") | [createDisplay](createDisplay "createDisplay") | [cutRsc](cutRsc "cutRsc") |
| --- | --- | --- | --- |
| Interactable | Checked | Checked | Unchecked |
| Player can move | Unchecked | Checked (unless player movement is blocked by the parent display, e.g. if the parent display is a dialog) | Checked |
| Player can look around | Unchecked | Unchecked | Checked |
| Player can use text chat (multiplayer only) | Checked | Checked | Checked |
| Player can use voice chat (i.e. VoN; multiplayer only) | Unchecked | Checked | Checked |
| `Esc` closes display | Checked | Checked | Unchecked |
| Can be returned by [findDisplay](findDisplay "findDisplay") and [allDisplays](allDisplays "allDisplays") | Checked | Checked | Unchecked |
| Returns created display | Depends on command syntax | Checked | Unchecked |
| Can be created on top of another display | Checked (not recommended) | Checked (preferred method) | Checked (can coexist with other displays but remains uninteractable) |

### User Interface Event Handlers

User interface event handlers (UIEH) are a way to detect changes to the UI. A list of them can be found [here](User_Interface_Event_Handlers "User Interface Event Handlers"). Once again, different control types have different UIEHs. For example onButtonClick will detect when a button is clicked. The arguments that are passed to the script also depend on the UIEH. The onButtonClick event will pass the button itself as the only argument in the _this variable. On the other hand onLBSelChanged will pass the control and the selected index as arguments into the script. Since the UIEH is a different script instance, all previously defined local variables will not be available in the code. There are two ways to add an UIEH to a control:

#### Adding UIEHs via config

The UIEH is given as an attribute of the control's class like this:

```
class ClickMe: RscButton
{
	idc = -1;
	text = "Click Me!";
	onButtonClick = "hint 'You clicked the button!';"; // Display a hint when clicked upon
	x = GUI_GRID_CENTER_X + 10 * GUI_GRID_CENTER_W;
	y = GUI_GRID_CENTER_Y + 12 * GUI_GRID_CENTER_H;
	w = 20 * GUI_GRID_CENTER_W;
	h = 1 * GUI_GRID_CENTER_H;
};
```

The UIEH's name always starts with "on". The code that should be executed is given as a string.

#### Adding UIEHs via script

To add UIEHs you can also use [ctrlAddEventHandler](ctrlAddEventHandler "ctrlAddEventHandler"). In this case the UIEH does NOT start with "on"!

// This script does the same as the config example
_display [=](a___b) <findDisplay> 1234;
_ctrl [=](a___b) _display <displayCtrl> 1000;
_ctrl <ctrlAddEventHandler> ["ButtonClick", { // Notice the missing "on"!
<params> ["_ctrl"];
<hint> "You clicked the button!";
}];

### UI Variables and Serialization

Variables containing [Displays](Display "Display") or [Controls](Control "Control") are not serializable, meaning they can not be stored in save files such as those used by [saveGame](saveGame "saveGame") and [loadGame](loadGame "loadGame").
While treating UI variables like other variables does not crash the game when saving, it is at least bad practice and leads to error log entries (see [Crash Files](Crash_Files "Crash Files")).  
UI variables should therefore be used properly like so:

Use the [uiNamespace](uiNamespace "uiNamespace") to store UI variables outside of scripts and functions.

// Wrong, stores MissionDisplay in the missionNamespace:
MissionDisplay [=](a___b) <findDisplay> 46;

// Correct:
<with> <uiNamespace> <do> {
MissionDisplay [=](a___b) <findDisplay> 46;
};

// Also correct:
<uiNamespace> <setVariable> ["MissionDisplay", <findDisplay> 46];

Use [disableSerialization](disableSerialization "disableSerialization") before introducing UI variables in scripts and functions.

// Wrong:
<params> [["_myCtrl", <controlNull>, [<controlNull>]], ["_text", "", [""]]];
_myCtrl <ctrlSetText> _text;

// Correct:
<disableSerialization>;
<params> [["_myCtrl", <controlNull>, [<controlNull>]], ["_text", "", [""]]];
_myCtrl <ctrlSetText> _text;

## Final Result

### description.ext or config.cpp

```
#include "\a3\ui_f\hpp\defineCommonGrids.inc"
#include "UI\BaseControls.hpp"
#include "UI\RscDisplayName.hpp"
class RscTitles
{
	#include "UI\RscMyHUD.hpp"
};
```

### BaseControls.hpp

It is only necessary to import/declare the base classes that you actually intend to use.
More usable base controls can be found in the base config of the game. Use the ingame [Config Viewer](Arma_3__Debug_Console#Buttons "Arma 3: Debug Console") to find them.

#### Mission

```
import RscObject;
import RscText;
import RscFrame;
import RscLine;
import RscProgress;
import RscPicture;
import RscPictureKeepAspect;
import RscVideo;
import RscHTML;
import RscButton;
import RscShortcutButton;
import RscEdit;
import RscCombo;
import RscListBox;
import RscListNBox;
import RscXListBox;
import RscTree;
import RscSlider;
import RscXSliderH;
import RscActiveText;
import RscActivePicture;
import RscActivePictureKeepAspect;
import RscStructuredText;
import RscToolbox;
import RscControlsGroup;
import RscControlsGroupNoScrollbars;
import RscControlsGroupNoHScrollbars;
import RscControlsGroupNoVScrollbars;
import RscButtonTextOnly;
import RscButtonMenu;
import RscButtonMenuOK;
import RscButtonMenuCancel;
import RscButtonMenuSteam;
import RscMapControl;
import RscMapControlEmpty;
import RscCheckBox;
```

#### Addon

```
class RscObject;
class RscText;
class RscFrame;
class RscLine;
class RscProgress;
class RscPicture;
class RscPictureKeepAspect;
class RscVideo;
class RscHTML;
class RscButton;
class RscShortcutButton;
class RscEdit;
class RscCombo;
class RscListBox;
class RscListNBox;
class RscXListBox;
class RscTree;
class RscSlider;
class RscXSliderH;
class RscActiveText;
class RscActivePicture;
class RscActivePictureKeepAspect;
class RscStructuredText;
class RscToolbox;
class RscControlsGroup;
class RscControlsGroupNoScrollbars;
class RscControlsGroupNoHScrollbars;
class RscControlsGroupNoVScrollbars;
class RscButtonTextOnly;
class RscButtonMenu;
class RscButtonMenuOK;
class RscButtonMenuCancel;
class RscButtonMenuSteam;
class RscMapControl;
class RscMapControlEmpty;
class RscCheckBox;
```

### RscDisplayName.hpp

```
class RscDisplayName
{
	idd = 1234;
	class ControlsBackground
	{
		class Background : RscText
		{
			idc = -1;
			x = GUI_GRID_CENTER_X;
			y = GUI_GRID_CENTER_Y;
			w = 40 * GUI_GRID_CENTER_W;
			h = 25 * GUI_GRID_CENTER_H;
			colorBackground[] = {0,0,0,0.8};
		};
	};
	class Controls
	{
		class ClickMe : RscButton
		{
			idc = -1;
			text = "Click Me!";
			onButtonClick = "hint 'You clicked the button!';";
			x = GUI_GRID_CENTER_X + 10 * GUI_GRID_CENTER_W;
			y = GUI_GRID_CENTER_Y + 12 * GUI_GRID_CENTER_H;
			w = 20 * GUI_GRID_CENTER_W;
			h = 1 * GUI_GRID_CENTER_H;
		};
	};
};
```

### RscMyHUD.hpp

```
class RscMyHUD
{
	idd = -1;
	onLoad = "uiNamespace setVariable ['RscMyHUD', _this select 0];";
	duration = 10;
	fadeIn = 1;
	fadeOut = 1;
	class Controls
	{
		class CenterText : RscStructuredText
		{
			text = "This text box will stay here for 10 seconds. You can still move and look around.";
			x = GUI_GRID_CENTER_X;
			y = GUI_GRID_CENTER_Y;
			w = 40 * GUI_GRID_CENTER_W;
			h = 25 * GUI_GRID_CENTER_H;
			colorBackground[] = {0,0,0,0.8};
		};
	};
};
```

### Creating the UIs ingame

For the dialog execute:

<createDialog> "RscDisplayName";

And for the HUD:

("RscMyHUD_layer" <call> <BIS_fnc_rscLayer>) <cutRsc> ["RscMyHUD", "PLAIN"];

Note: The BIS_fnc_rscLayer call is not really necessary, as well as having a named layer at all, but this is the recommended way.

## Summary

* A UI consists of the following parts:
  + Base controls to inherit from
  + The display
  + UIEHs
* You can get the base controls in a few different ways
* The display contains a list of (non) interactable controls
* These controls can have different styles and functionalities
* You can use the GUI Editor or external tools to have a "What You See Is What You Get" approach
* UIEHs can detect interactions with the UI

## Afterword

Now it is up to you to create some UIs. If you have questions feel free to ask them on the BI Forums for [mission makers](https://forums.bohemia.net/forums/forum/154-arma-3-mission-editing-scripting/) or [addon makers](https://forums.bohemia.net/forums/forum/162-arma-3-addons-configs-scripting/). You can also find a Discord channel dedicated to GUI editing on the [Arma 3 Discord](https://discord.com/invite/arma).

# Advanced UI Creation

This part will list some of the more advanced techniques to create and handle UIs. The list is somewhat unordered, as it is more of a list of "nice to know" things.

## Faster Debugging

### Mission

The mission config is reloaded every time the mission is saved or when you return from the preview to [Eden](offline_stub "Category:Eden Editor"). Instead of previewing the mission and creating your UI it is possible to instead preview the UI in Eden directly. Execute the following command in the Debug Console while in Eden:

<findDisplay> 313 <createDisplay> "RscDisplayAAR";

Your UI is created on top of the [Eden display (IDD: 313)](Arma_3__IDD_List "Arma 3: IDD List"). Now you can simply make changes to the UI, close the display, save the mission and execute the command again. The changes should now take effect.

ⓘ

Be aware that interacting with mission objects is not possible (or at least different) while in Eden! This debugging method is meant to be used for changes to the design.

### Addon

⚠

You need to run the [Arma 3: Diagnostics Exe](Arma_3__Diagnostics_Exe "Arma 3: Diagnostics Exe") to use the [diag_mergeConfigFile](diag_mergeConfigFile "diag mergeConfigFile") command!

The [diag_mergeConfigFile](diag_mergeConfigFile "diag mergeConfigFile") command will enable you to reload the UI's config without having to restart the game or repack the mod. Here is a little script that would do just that:

<diag_mergeConfigFile> ["P:\MyModFolder\config.cpp"];
([<findDisplay> 49, <findDisplay> 313] <select> <is3DEN>) <createDisplay> "RscDisplayAAR";

The second line either creates your dialog on top of the Eden display, if you are in Eden, or on top of the escape menu when you are ingame.

## [BIS_fnc_initDisplay](BIS_fnc_initDisplay "BIS fnc initDisplay")

ⓘ

Only available for addons!

When creating a mod you are able to utilize [BIS_fnc_initDisplay](BIS_fnc_initDisplay "BIS fnc initDisplay") which will handle parts of your UI. As an example we will be taking a look at an Arma 3 display called RscDisplayAAR.

### Compiling display script to uiNamespace

The partial config of RscDisplayAAR looks like this:

```
class RscDisplayAAR
{
	scriptName = "RscDisplayAAR";
	scriptPath = "GUI";
	onLoad = "[""onLoad"",_this,""RscDisplayAAR"",'GUI'] call 	(uinamespace getvariable 'BIS_fnc_initDisplay')";
	onUnload = "[""onUnload"",_this,""RscDisplayAAR"",'GUI'] call 	(uinamespace getvariable 'BIS_fnc_initDisplay')";
	idd = 2121;
	//...
```

We can utilize the INIT_DISPLAY macro from "\a3\ui_f\hpp\defineCommon.inc" to shorten that config:

```
#include "\a3\ui_f\hpp\defineCommon.inc"
class RscDisplayAAR
{
	INIT_DISPLAY(RscDisplayAAR,GUI)
	idd = 2121;
	//...
```

Now let's see what these attributes do. On game start [BIS_fnc_initDisplay](BIS_fnc_initDisplay "BIS fnc initDisplay") will look through the following configs to search for UIs:

* <configFile>
* <configFile> [>>](config_greater_greater_name) "RscTitles"
* <configFile> [>>](config_greater_greater_name) "RscIngameUI"
* <configFile> [>>](config_greater_greater_name) "Cfg3den" [>>](config_greater_greater_name) "Attributes"

If a class has the attributes scriptName and scriptPath (and the attribute scriptIsInternal is not defined or 0) then the display function is compiled into uiNamespace in the following way:

* scriptPath points to a config attribute in <configFile> [>>](config_greater_greater_name) "CfgScriptPaths"
* The value of that attribute points to a folder which contains the sqf file with the name provided by scriptName
* This script is compiled to uiNamespace as the value given by the scriptName attribute and appended by "_script"

In case of RscDisplayAAR:

* scriptPath is "GUI"
* The value of the attribute "GUI" from <configFile> [>>](config_greater_greater_name) "CfgScriptPaths" is "A3\ui_f\scripts\GUI\"
* The script "A3\ui_f\scripts\GUI\RscDisplayAAR.sqf" is compiled as RscDisplayAAR_script to [uiNamespace](uiNamespace "uiNamespace")

### Handling onLoad and onUnload UIEHs

[BIS_fnc_initDisplay](BIS_fnc_initDisplay "BIS fnc initDisplay") is meant to be called from the onLoad and onUnload UIEH of the display as you can see in the config above. In both UIEHs the display's function is called with the following parameters:

<params> ["_mode", "_params", "_class"];

* _mode: [String](String "String") - either "onLoad" or "onUnload"
* _params: [Array](Array "Array") - The parameters of the [onLoad](User_Interface_Event_Handlers#onLoad "User Interface Event Handlers") or [onUnload](User_Interface_Event_Handlers#onUnload "User Interface Event Handlers") UIEH
* _class: [String](String "String") - The classname of the display

Here is an overview of the variables that are introduced by BIS_fnc_initDisplay. All variables are updated in the onLoad and onUnload UIEH.

| Variable | Namespace | Explanation | Example |
| --- | --- | --- | --- |
| RscDisplayName_script | [uiNamespace](uiNamespace "uiNamespace") | The display's script as defined by the scriptPath and scriptName attributes | _script [=](a___b) <uiNamespace> <getVariable> "RscDisplayAAR_script" |
| RscDisplayName | [uiNamespace](uiNamespace "uiNamespace") | Reference to the display which can be used with [GUI commands](offline_stub "Category:Command Group: GUI Control") | _display [=](a___b) <uiNamespace> <getVariable> "RscDisplayAAR" |
| BIS_fnc_initDisplay_configClass | Display | Config path of the display | _configName [=](a___b) _display <getVariable> "BIS_fnc_initDisplay_configClass" |
| PREFIX_displays | [uiNamespace](uiNamespace "uiNamespace") | List of open displays with the PREFIX provided as the fourth param of the function | _displays [=](a___b) <uiNamespace> <getVariable> "GUI_displays"; |

#### Scripted Event Handlers

The function calls the following [Scripted Eventhandlers](Arma_3__Scripted_Event_Handlers "Arma 3: Scripted Event Handlers"):

* OnDisplayRegistered
* OnDisplayUnregistered

In both cases the scripted eventhandlers are executed in [missionNamespace](missionNamespace "missionNamespace") and the display and the classname of the display are passed as arguments.

<params> ["_display", "_class"];

Example:

[] <spawn> {
[<missionNamespace>, "OnDisplayRegistered", {
<params> ["_display", "_class"];
<if> (_class [==](a____b) "RscDisplayFunctionsViewer") <then> {
<systemChat> "You opened the Functions Viewer!";
};
}] <call> <BIS_fnc_addScriptedEventHandler>;
[<missionNamespace>, "OnDisplayUnregistered", {
<params> ["_display", "_class"];
<if> (_class [==](a____b) "RscDisplayFunctionsViewer") <then> {
<systemChat> "You closed the Functions Viewer!";
};
}] <call> <BIS_fnc_addScriptedEventHandler>;
// Execute in Eden:
_display [=](a___b) <findDisplay> 313 <createDisplay> "RscDisplayFunctionsViewer"; // -> You opened the Functions Viewer!
<uiSleep> 2;
_display <closeDisplay> 1; // -> You closed the Functions Viewer!
};

## UI Scripts

This section will explain how BI handles the sqf part of their dialogs. Most, if not all, UIs rely on BIS_fnc_initDisplay. As explained earlier, this function compiles and calls the script for the display. Most of the UI scripts can be found in the game files under \a3\ui_f\scripts. A very basic UI script might look like this:

#define SELF RscDisplayTest_script
#include "path\to\idcMacros.inc"
<params> ["_mode", "_params", "_class"];
<switch> _mode <do>
{
<case> "onLoad"[:](a___b)
{
_params <params> ["_display"];
_ctrlText [=](a___b) _display <displayCtrl> IDC_RSCDISPLAYTEST_TEXT;
_ctrlText <ctrlSetText> <str> <time>;
_ctrlHint [=](a___b) _display <displayCtrl> IDC_RSCDISPLAYTEST_HINT;
_ctrlHint <ctrlAddEventHandler> ["ButtonClick", {
<with> <uiNamespace> <do> {["ShowHint", [_this](Magic_Variables#this)] <call> SELF;};
}];
};
<case> "ShowHint"[:](a___b)
{
_params <params> ["_ctrlHint"];
_ctrlHint <ctrlSetBackgroundColor> [1,0,0,1];
<hint> "Changed background color to red";
};
<case> "onUnload"[:](a___b)
{
_params <params> ["_display", "_exitCode"];
};
};

#define SELF RscDisplayTest_script - The macro "SELF" refers to the UI's script in the uiNamespace set by [BIS_fnc_initDisplay](BIS_fnc_initDisplay "BIS fnc initDisplay").

#include "path\to\idcMacros.inc" - This line will move the content of the given file to this script. In our case that file might look like this:

```
//--- RscDisplayTest
#define IDD_RSCDISPLAYTEST 1234
#define IDC_RSCDISPLAYTEST_TEXT 1000
#define IDC_RSCDISPLAYTEST_HINT 1001
```

The idcs must match the config, the idcMacros.inc file is included in the description.ext/config.cpp:

```
class RscDisplayTest
{
	idd = IDD_RSCDISPLAYTEST;
	...
	class Controls
	{
		class Text : RscStructuredText
		{
			idc = IDC_RSCDISPLAYTEST_TEXT;
			...
		};
		class Hint : RscButton
		{
			idc = IDC_RSCDISPLAYTEST_HINT;
			...
		};
	};
};
```

Now we can use the macros instead of the idcs. This makes changing the idc of a given control way easier as you only have to change one line instead of tracking down every instance where you used the idc. The extension ".inc" usually denotes a file that can be included by configs and sqf scripts alike.

<params> ["_mode", "_params", "_class"]; - Since the script is called from [BIS_fnc_initDisplay](BIS_fnc_initDisplay "BIS fnc initDisplay") it will contain these params. We will also use the same structure for any subsequent calls of our script as we will see later.

<switch> _mode <do> - Using a [switch](switch "switch") will enable us to reuse the same script for different purposes which are all related to the same UI.

<case> "onLoad" // or "onUnload" - These events are called by [BIS_fnc_initDisplay](BIS_fnc_initDisplay "BIS fnc initDisplay"). While both can be omitted, the [onLoad UIEH](User_Interface_Event_Handlers#onLoad "User Interface Event Handlers") is used to set up the UI.

_params <params> ["_display"]; - _params is an array which contains the arguments specific to the given case. In the case of the onLoad event it contains the arguments passed through [BIS_fnc_initDisplay](BIS_fnc_initDisplay "BIS fnc initDisplay") which are the same arguments used in the onLoad UIEH. The same applies to the [onUnload UIEH](User_Interface_Event_Handlers#onUnload "User Interface Event Handlers") which passes a reference to the display as well as the exit code (number, 0 = OK, 2 = CANCEL).

_ctrlText <ctrlSetText> <str> <time>; - The [onLoad](User_Interface_Event_Handlers#onLoad "User Interface Event Handlers") event is used to set the initial state of the display and...

_ctrlHint <ctrlAddEventHandler> ["ButtonClick", { /* ... */ }]; - ...to add [UIEHs](User_Interface_Event_Handlers "User Interface Event Handlers") to the controls.

<with> <uiNamespace> <do> { ["ShowHint", [_this](Magic_Variables#this)] <call> SELF; }; - Since [BIS_fnc_initDisplay](BIS_fnc_initDisplay "BIS fnc initDisplay") compiles the script to [uiNamespace](uiNamespace "uiNamespace"), we have to [call](call "call") it there too. This [UIEH](User_Interface_Event_Handlers "User Interface Event Handlers") executes the "ShowHint" case of the script and passes the [UIEH](User_Interface_Event_Handlers "User Interface Event Handlers")'s parameters directly to the script. The code of the [UIEH "ButtonClick"](User_Interface_Event_Handlers#onButtonClick "User Interface Event Handlers") here knows nothing about the rest of the script. All local variables set beforehand are not available.

<case> "ShowHint"[:](a___b) - You can add your own events to the script like this. Be aware that the [switch](switch "switch") is case sensitive!

_params <params> ["_ctrlHint"]; - The [ButtonClick UIEH](User_Interface_Event_Handlers#onButtonClick "User Interface Event Handlers") passes a reference to the clicked button inside the [_this](Magic_Variables#this "Magic Variables") variable of the [UIEH](User_Interface_Event_Handlers "User Interface Event Handlers") (or the _params variable in the script).

You can also take a look at \a3\ui_f\scripts\GUI\RscDisplayInterruptEditorPreview.sqf for a short and simple example from the game. Keep in mind that the [params](params "params") command was probably not available at the time the script was written so [private](private "private") and [select](select "select") were used instead.

Retrieved from "<https://community.bistudio.com/wiki?title=GUI_Tutorial&oldid=376703>"

[Categories](offline_stub "Special:Categories"):

* [Arma: Tutorials](offline_stub "Category:Arma: Tutorials")
* [GUI Topics](offline_stub "Category:GUI Topics")