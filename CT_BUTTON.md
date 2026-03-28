From Bohemia Interactive Community

Category: [Control Types](offline_stub "Category:Control Types")

| Control Types / MACRO (TYPE VALUE) | |
| --- | --- |
| Text/Image/Video | [CT_STATIC](CT_STATIC "CT STATIC") (0) | [CT_EDIT](CT_EDIT "CT EDIT") (2) | [CT_HTML](CT_HTML "CT HTML") (9) | [CT_STRUCTURED_TEXT](CT_STRUCTURED_TEXT "CT STRUCTURED TEXT") (13) |
| Buttons | CT_BUTTON (1) | [CT_ACTIVETEXT](CT_ACTIVETEXT "CT ACTIVETEXT") (11) | [CT_SHORTCUTBUTTON](CT_SHORTCUTBUTTON "CT SHORTCUTBUTTON") (16) | [CT_CHECKBOX](CT_CHECKBOX "CT CHECKBOX") (77) | [CT_XBUTTON](CT_XBUTTON "CT XBUTTON") (41) |
| Lists | [CT_COMBO](CT_COMBO "CT COMBO") (4) | [CT_TOOLBOX](CT_TOOLBOX "CT TOOLBOX") (6) | [CT_CHECKBOXES](CT_CHECKBOXES "CT CHECKBOXES") (7) | [CT_TREE](CT_TREE "CT TREE") (12) | [CT_CONTROLS_TABLE](CT_CONTROLS_TABLE "CT CONTROLS TABLE") (19) | [CT_XCOMBO](CT_XCOMBO "CT XCOMBO") (44) | [CT_LISTBOX](CT_LISTBOX "CT LISTBOX") (5) | [CT_LISTNBOX](CT_LISTNBOX "CT LISTNBOX") (102) | [CT_LISTNBOX_CHECKABLE](CT_LISTNBOX_CHECKABLE "CT LISTNBOX CHECKABLE") (104) | [CT_XLISTBOX](CT_XLISTBOX "CT XLISTBOX") (45) |
| 3D Objects | [CT_OBJECT](CT_OBJECT "CT OBJECT") (80) | [CT_OBJECT_ZOOM](CT_OBJECT_ZOOM "CT OBJECT ZOOM") (81) | [CT_OBJECT_CONTAINER](CT_OBJECT_CONTAINER "CT OBJECT CONTAINER") (82) | [CT_OBJECT_CONT_ANIM](CT_OBJECT_CONT_ANIM "CT OBJECT CONT ANIM") (83) |
| Maps | [CT_MAP](CT_MAP "CT MAP") (100) | [CT_MAP_MAIN](CT_MAP_MAIN "CT MAP MAIN") (101) |
| Meta | [CT_SLIDER](CT_SLIDER "CT SLIDER") (3) | [CT_XSLIDER](CT_XSLIDER "CT XSLIDER") (43) | [CT_PROGRESS](CT_PROGRESS "CT PROGRESS") (8) | [CT_CONTROLS_GROUP](CT_CONTROLS_GROUP "CT CONTROLS GROUP") (15) | [CT_WEBBROWSER](CT_WEBBROWSER "CT WEBBROWSER") (106) | [CT_EXTENSION](CT_EXTENSION "CT EXTENSION") (107) |
| Menu | [CT_CONTEXT_MENU](CT_CONTEXT_MENU "CT CONTEXT MENU") (14) | [CT_MENU](CT_MENU "CT MENU") (46) | [CT_MENU_STRIP](CT_MENU_STRIP "CT MENU STRIP") (47) |
| Unknown | [CT_STATIC_SKEW](CT_STATIC_SKEW "CT STATIC SKEW") (10) | [CT_HITZONES](CT_HITZONES "CT HITZONES") (17) | [CT_VEHICLETOGGLES](CT_VEHICLETOGGLES "CT VEHICLETOGGLES") (18) | [CT_XKEYDESC](CT_XKEYDESC "CT XKEYDESC") (40) | [CT_ANIMATED_TEXTURE](CT_ANIMATED_TEXTURE "CT ANIMATED TEXTURE") (45) | [CT_LINEBREAK](CT_LINEBREAK "CT LINEBREAK") (98) | [CT_USER](CT_USER "CT USER") (99) | [CT_ITEMSLOT](CT_ITEMSLOT "CT ITEMSLOT") (103) | [CT_VEHICLE_DIRECTION](CT_VEHICLE_DIRECTION "CT VEHICLE DIRECTION") (105) |

## Introduction

Buttons are one way to add interactivity to your dialogs. If you need a button that has more options for customization then use [CT_SHORTCUTBUTTON](CT_SHORTCUTBUTTON "CT SHORTCUTBUTTON").

ⓘ

If you want to add an image to the button check out [CT_SHORTCUTBUTTON](CT_SHORTCUTBUTTON "CT SHORTCUTBUTTON") or [RscActivePicture](CT_ACTIVETEXT#RscActivePicture "CT ACTIVETEXT") instead.

### Button States

The same button four times in different states:  
[![Dialog controls button.jpg](/wikidata/images/c/c1/Dialog_controls_button.jpg)](offline_stub)

| State | Description |
| --- | --- |
| **Enabled** | The button has not been [disabled](ctrlEnable "ctrlEnable"), it currently doesn't have any mouse or keyboard related focus. |
| **Disabled** | The button has been explicitly disabled. It will not be clickable. |
| **Enabled** + **Focused** | As enabled; additionally it will have a small border of the color defined in the *colorFocused* property. This occurs when the button currently has focus (ie. is the default button or has been selected via the *Tab* key). |
| **Enabled** + **Active** | As enabled; additionally it will have a different background as specified in the *colorBackgroundActive* background. This occurs when the mouse is currently hovering over an unfocused button. |
| **Enabled** + **Active** + **Focused** | The combined result of the above two states. The mouse is currently hovering over the button in question and it has input focus. |

### Reserved IDCs

* IDC = 1 for (contextually) OK or CONTINUE
* IDC = 2 for (contextually) CANCEL, ESCAPE or ABORT

⚠

If you use these idc values, no action, script or event handler will operate on them.

### Related commands & functions

* [Commands: General](offline_stub "Category:Command Group: GUI Control")
* [Commands: UI Eventhandlers](offline_stub "Category:Command Group: GUI Control - Event Handlers")

### Related User Interface Eventhandlers

* [Events: General](User_Interface_Event_Handlers#Generic_Events "User Interface Event Handlers")
* [Events: Buttons](User_Interface_Event_Handlers#Button_Events "User Interface Event Handlers")

## Alphabetical Order

ⓘ

TokenNames common to most controls, such as x, y, w, h, text, idc... can be found [**here**](Arma__GUI_Configuration#Common_Properties "Arma: GUI Configuration").

⚠

Not all of the listed attributes might have an effect nor might the list be complete. All attributes were gathered with [this](https://github.com/7erra/BIKI.VR/blob/master/fnc/generateCTPage.sqf) config crawler.

```
#define CT_BUTTON 1
```

### A

#### action

Type
:   [String](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Script command(s) to execute when button is pressed. Must use double quotes; single quotes or curly brackets will not work.

The variable "_this" was available until [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.18") [2.18](offline_stub "Category:Introduced with Arma 3 version 2.18") and contained an empty string. From [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.18") [2.18](offline_stub "Category:Introduced with Arma 3 version 2.18"), it is not available anymore.

⚠

* Unlike User Interface Event Handlers no "_this" information about the current control is passed.
* It is recommended to use [onButtonClick](User_Interface_Event_Handlers#onButtonClick "User Interface Event Handlers") instead.

```
action = "BIS_SyndikatAgent setVariable ['State', 1];";
```

#### autocomplete

Type
:   [Number](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Should not apply to this control, rather it is used on [CT_EDIT](CT_EDIT "CT EDIT").

```
autocomplete = 0;
```

### B

#### borderSize

Type
:   [Number](TokenNameValueTypes "TokenNameValueTypes")

Description
:   If > 0 then a background (in the color defined in 'colorBorder') is drawn behind the button. It extends to the left by the distance defined here, its height is slightly less than that of the button, and it is vertically centered. The width extends to the right, to where the drop shadow starts. Stays static when button is pressed.

```
borderSize = 0;
```

### C

#### canModify

Type
:   [Number](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Should not apply.

```
canModify = 1;
```

#### color

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
color[] = {0,0,0,0};
```

#### colorActive

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
colorActive[] = {0,0,0,0};
```

#### colorBackgroundActive

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Background color if "active" (i.e. mouse pointer is over it).

```
colorBackgroundActive[] = {"(profilenamespace getvariable ['GUI_BCG_RGB_R',0.77])","(profilenamespace getvariable ['GUI_BCG_RGB_G',0.51])","(profilenamespace getvariable ['GUI_BCG_RGB_B',0.08])",1};
```

#### colorBackgroundDisabled

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Background color if control is disabled.

```
colorBackgroundDisabled[] = {0,0,0,0.5};
```

#### colorBorder

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
colorBorder[] = {0,0,0,1};
```

#### colorFocused

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Alternating background color. While the control has focus (but without the mouse pointer being over it) the background will cycle between 'colorFocused' and 'colorBackground' or, if defined, 'colorFocused2'. If both are the same, then the color will be steady.

```
colorFocused[] = {0,0,0,1};
```

#### colorFocused2

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
colorFocused2[] = {1,1,1,0.1};
```

#### colorSelection

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Should not apply.

```
colorSelection[] = {0.47,0.49,0.47,0.93};
```

#### colorShadow

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Color of drop shadow behind button (not visible if button disabled or foreground color) has an alpha of 1.

```
colorShadow[] = {0,0,0,0};
```

### I

#### idcx

Type
:   [Number](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Used in the Arsenal display for some reason.

```
idcx = 912;
```

### K

#### KeyHints

Type
:   [Class](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
class KeyHints
{
	class A
	{
		key = "0x00050000 + 0";
		hint = "KEY_XBOX_A";
	};
};
```

### O

#### offsetPressedX

Type
:   [Number](TokenNameValueTypes "TokenNameValueTypes"), [String](TokenNameValueTypes "TokenNameValueTypes")

Description
:   The button's text & background will move by this distance horizontally when pressed. Distance is in [UI Coordinates](Arma_3_GUI_Coordinates "Arma 3 GUI Coordinates").

(If a shadow is defined, it will stay in place.)
Number example:

```
offsetPressedX = 0;
```

String example:

```
offsetPressedX = "pixelW";
```

#### offsetPressedY

Type
:   [Number](TokenNameValueTypes "TokenNameValueTypes"), [String](TokenNameValueTypes "TokenNameValueTypes")

Description
:   The button's text & background will move by this distance vertically when pressed. Distance is in [UI Coordinates](Arma_3_GUI_Coordinates "Arma 3 GUI Coordinates").

(If a shadow is defined, it will stay in place.)
Number example:

```
offsetPressedY = 0;
```

String example:

```
offsetPressedY = "pixelH";
```

#### offsetX

Type
:   [Number](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Horizontal offset of drop shadow.

If 0, then shadow will be placed directly behind button.

```
offsetX = 0;
```

#### offsetY

Type
:   [Number](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Vertical offset of drop shadow.

If 0, then shadow will be placed directly behind button.

```
offsetY = 0;
```

### P

#### period

Type
:   [Number](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Defines how fast the button is oscillating between the colorActive and colorBackground while it is active.

```
period = 0;
```

#### periodFocus

Type
:   [Number](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
periodFocus = 2;
```

#### periodOver

Type
:   [Number](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
periodOver = 0;
```

### S

#### shortcuts

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Key shortcuts. Often overwritten/ignored by engine.

```
shortcuts[] = {"512 + 0x20"};
```

#### soundClick

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Sound array played when the button is clicked and released.

* file path
* volume
* pitch

```
soundClick[] = {"\A3\ui_f\data\sound\RscButton\soundClick",0.09,1};
```

#### soundEnter

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Sound array played when the mouse enters the button's area.

```
soundEnter[] = {"\A3\ui_f\data\sound\RscButton\soundEnter",0.09,1};
```

#### soundEscape

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
soundEscape[] = {"\A3\ui_f\data\sound\RscButton\soundEscape",0.09,1};
```

#### soundPush

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Sound array played when the button is pushed down.

```
soundPush[] = {"\A3\ui_f\data\sound\RscButton\soundPush",0.09,1};
```

### U

#### url

Type
:   [String](TokenNameValueTypes "TokenNameValueTypes")

Description
:   URL which will be opened with default web browser. If tooltip is empty, URL will also be set as that. URL must contain http(s)://.

ⓘ

See [Description.ext - CfgCommands](Description.ext#CfgCommands "Description.ext") to allow URLs.

```
url = "";
```

## Default Classes

[![Arma 3](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/48px-Arma_3_logo_black.png)](offline_stub "Arma 3")

**AddOns:** Classes need to be initialised first with `class SomeClass;`


---

**Missions:** Since Arma 3 v2.02 one can use `import SomeClass;` to initialise a class (see the [import](import__Config_ "import (Config)") keyword).

In older versions, use "Default" <call> <BIS_fnc_exportGUIBaseClasses>; and paste the result into the [description.ext](Description.ext "Description.ext").

### RscButton

```
class RscButton
{
	deletable = 0;
	fade = 0;
	access = 0;
	type = CT_BUTTON;
	text = "";
	colorText[] = {1,1,1,1};
	colorDisabled[] = {1,1,1,0.25};
	colorBackground[] = {0,0,0,0.5};
	colorBackgroundDisabled[] = {0,0,0,0.5};
	colorBackgroundActive[] = {0,0,0,1};
	colorFocused[] = {0,0,0,1};
	colorShadow[] = {0,0,0,0};
	colorBorder[] = {0,0,0,1};
	soundEnter[] =
	{
		"\A3\ui_f\data\sound\RscButton\soundEnter",
		0.09,
		1
	};
	soundPush[] =
	{
		"\A3\ui_f\data\sound\RscButton\soundPush",
		0.09,
		1
	};
	soundClick[] =
	{
		"\A3\ui_f\data\sound\RscButton\soundClick",
		0.09,
		1
	};
	soundEscape[] =
	{
		"\A3\ui_f\data\sound\RscButton\soundEscape",
		0.09,
		1
	};
	idc = -1;
	style = ST_CENTER;
	x = 0;
	y = 0;
	w = 0.095589;
	h = 0.039216;
	shadow = 2;
	font = "RobotoCondensed";
	sizeEx = GUI_TEXT_SIZE_MEDIUM;
	url = "";
	offsetX = 0;
	offsetY = 0;
	offsetPressedX = 0;
	offsetPressedY = 0;
	borderSize = 0;
};
```

### RscButtonTextOnly

Nothing but text. No background, no oscillating color.

```
class RscButtonTextOnly : RscButton
{
	SizeEx = GUI_TEXT_SIZE_SMALL;
	colorBackground[] = { 1, 1, 1, 0 };
	colorBackgroundActive[] = { 1, 1, 1, 0 };
	colorBackgroundDisabled[] = { 1, 1, 1, 0 };
	colorFocused[] = { 1, 1, 1, 0 };
	colorShadow[] = { 1, 1, 1, 0 };
	borderSize = 0;
};
```

Retrieved from "<https://community.bistudio.com/wiki?title=CT_BUTTON&oldid=376760>"

[Category](offline_stub "Special:Categories"):

* [Control Types](offline_stub "Category:Control Types")