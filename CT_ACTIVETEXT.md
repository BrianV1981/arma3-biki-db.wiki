From Bohemia Interactive Community

Category: [Control Types](offline_stub "Category:Control Types")

| Control Types / MACRO (TYPE VALUE) | |
| --- | --- |
| Text/Image/Video | [CT_STATIC](CT_STATIC "CT STATIC") (0) | [CT_EDIT](CT_EDIT "CT EDIT") (2) | [CT_HTML](CT_HTML "CT HTML") (9) | [CT_STRUCTURED_TEXT](CT_STRUCTURED_TEXT "CT STRUCTURED TEXT") (13) |
| Buttons | [CT_BUTTON](CT_BUTTON "CT BUTTON") (1) | CT_ACTIVETEXT (11) | [CT_SHORTCUTBUTTON](CT_SHORTCUTBUTTON "CT SHORTCUTBUTTON") (16) | [CT_CHECKBOX](CT_CHECKBOX "CT CHECKBOX") (77) | [CT_XBUTTON](CT_XBUTTON "CT XBUTTON") (41) |
| Lists | [CT_COMBO](CT_COMBO "CT COMBO") (4) | [CT_TOOLBOX](CT_TOOLBOX "CT TOOLBOX") (6) | [CT_CHECKBOXES](CT_CHECKBOXES "CT CHECKBOXES") (7) | [CT_TREE](CT_TREE "CT TREE") (12) | [CT_CONTROLS_TABLE](CT_CONTROLS_TABLE "CT CONTROLS TABLE") (19) | [CT_XCOMBO](CT_XCOMBO "CT XCOMBO") (44) | [CT_LISTBOX](CT_LISTBOX "CT LISTBOX") (5) | [CT_LISTNBOX](CT_LISTNBOX "CT LISTNBOX") (102) | [CT_LISTNBOX_CHECKABLE](CT_LISTNBOX_CHECKABLE "CT LISTNBOX CHECKABLE") (104) | [CT_XLISTBOX](CT_XLISTBOX "CT XLISTBOX") (45) |
| 3D Objects | [CT_OBJECT](CT_OBJECT "CT OBJECT") (80) | [CT_OBJECT_ZOOM](CT_OBJECT_ZOOM "CT OBJECT ZOOM") (81) | [CT_OBJECT_CONTAINER](CT_OBJECT_CONTAINER "CT OBJECT CONTAINER") (82) | [CT_OBJECT_CONT_ANIM](CT_OBJECT_CONT_ANIM "CT OBJECT CONT ANIM") (83) |
| Maps | [CT_MAP](CT_MAP "CT MAP") (100) | [CT_MAP_MAIN](CT_MAP_MAIN "CT MAP MAIN") (101) |
| Meta | [CT_SLIDER](CT_SLIDER "CT SLIDER") (3) | [CT_XSLIDER](CT_XSLIDER "CT XSLIDER") (43) | [CT_PROGRESS](CT_PROGRESS "CT PROGRESS") (8) | [CT_CONTROLS_GROUP](CT_CONTROLS_GROUP "CT CONTROLS GROUP") (15) | [CT_WEBBROWSER](CT_WEBBROWSER "CT WEBBROWSER") (106) | [CT_EXTENSION](CT_EXTENSION "CT EXTENSION") (107) |
| Menu | [CT_CONTEXT_MENU](CT_CONTEXT_MENU "CT CONTEXT MENU") (14) | [CT_MENU](CT_MENU "CT MENU") (46) | [CT_MENU_STRIP](CT_MENU_STRIP "CT MENU STRIP") (47) |
| Unknown | [CT_STATIC_SKEW](CT_STATIC_SKEW "CT STATIC SKEW") (10) | [CT_HITZONES](CT_HITZONES "CT HITZONES") (17) | [CT_VEHICLETOGGLES](CT_VEHICLETOGGLES "CT VEHICLETOGGLES") (18) | [CT_XKEYDESC](CT_XKEYDESC "CT XKEYDESC") (40) | [CT_ANIMATED_TEXTURE](CT_ANIMATED_TEXTURE "CT ANIMATED TEXTURE") (45) | [CT_LINEBREAK](CT_LINEBREAK "CT LINEBREAK") (98) | [CT_USER](CT_USER "CT USER") (99) | [CT_ITEMSLOT](CT_ITEMSLOT "CT ITEMSLOT") (103) | [CT_VEHICLE_DIRECTION](CT_VEHICLE_DIRECTION "CT VEHICLE DIRECTION") (105) |

## Introduction

The active text control behaves very similar to buttons. It shows up as regular text with the additional functionality that you can click and select it. The dialog's currently selected Active Text control will be underlined to indicate its status. By default, the first Active Text control is selected. When the mouse cursor hovers over an instance of this control, it will show up in the color defined in the *colorActive* property. It is also possible to show a clickable image instead of text.

ⓘ

If you need to show text and an image at the same time you can use [CT_SHORTCUTBUTTON](CT_SHORTCUTBUTTON "CT SHORTCUTBUTTON").

**Notice:** This control doesn't render the usually common *colorBackground* property and *colorText* is replaced with *color*.

* For Arrowhead, this is not true. The properties are there, and it might be an attempt to standardise, or to account for pictures

[![Dialog controls activetext.jpg](/wikidata/images/0/00/Dialog_controls_activetext.jpg)](offline_stub)

### Related commands & functions

* [Commands: General](offline_stub "Category:Command Group: GUI Control")
* [Commands: UI Eventhandlers](offline_stub "Category:Command Group: GUI Control - Event Handlers")
* [Commands: Button (TODO)](offline_stub "Category:Command Group: GUI Control - Buttons (page does not exist)")

### Related User Interface Eventhandlers

* [Events: General](User_Interface_Event_Handlers#Generic_Events "User Interface Event Handlers")
* [Commands: Button](User_Interface_Event_Handlers#Button_Events "User Interface Event Handlers")

## Alphabetical Order

ⓘ

TokenNames common to most controls, such as x, y, w, h, text, idc... can be found [**here**](Arma__GUI_Configuration#Common_Properties "Arma: GUI Configuration").

⚠

Not all of the listed attributes might have an effect nor might the list be complete. All attributes were gathered with [this](https://github.com/7erra/BIKI.VR/blob/master/fnc/generateCTPage.sqf) config crawler.

```
#define CT_ACTIVETEXT 11
```

### A

#### action

Type
:   [String](TokenNameValueTypes "TokenNameValueTypes")

Description
:   **SQS** code to execute when the control is clicked.

⚠

Use [onButtonClick](User_Interface_Event_Handlers#onButtonClick "User Interface Event Handlers") instead.

```
action = "[finddisplay 26] call (uinamespace getvariable 'BIS_fnc_help');";
```

#### angle

Type
:   [Number](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
angle = 180;
```

### B

#### blinkingPeriod

Type
:   [Number](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Makes the text start transparent, go to full opacity and back to full transparent in the amount of time specified.

```
blinkingPeriod = 1.2;
```

### C

#### canDrag

Type
:   [Number](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
canDrag = 1;
```

#### color

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   **Replaces *colorText***, standard text and underline color.

```
color[] = {1,1,1,0.7};
```

#### colorActive

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Text and underline color whenever the mouse hovers over the control.

```
colorActive[] = {1,1,1,1};
```

#### colorBackgroundSelected

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
colorBackgroundSelected[] = {1,1,1,0.1};
```

#### colorFocused

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
colorFocused[] = {0,0,0,0};
```

#### colorShade

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
colorShade[] = {1,1,1,1};
```

### D

#### default

Type
:   [Number](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Whether or not this control is the dialog's initially selected active text.

```
default = 1;
```

#### DLCTemplate

Type
:   [Class](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
class DLCTemplate
{
	class controls
	{
		class DlcBg
		{
			idc = 101;
			text = "\A3\Ui_f\data\GUI\Rsc\RscDisplayInventory\InventoryStripe_ca.paa";
			color[] = {1,1,1,1};
			x = 0;
			y = 0;
			w = 1.8 * GUI_GRID_W;
			h = 1.8 * GUI_GRID_H;
		};
		class DlcIcon
		{
			idc = 100;
			text = "";
			color[] = {1,1,1,1};
			x = 0 * GUI_GRID_W;
			y = 0 * GUI_GRID_H;
			w = 1 * GUI_GRID_W;
			h = 1 * GUI_GRID_H;
		};
	};
};
```

### E

#### enabled

Type
:   [Number](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
enabled = 0;
```

### P

#### picture

Type
:   [String](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
picture = "a3\ui_f\data\gui\rsc\rscdisplaymultiplayersetup\flag_opfor_empty_ca.paa";
```

#### pictureHeight

Type
:   [Number](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
pictureHeight = 1;
```

#### pictureWidth

Type
:   [Number](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
pictureWidth = 1;
```

### S

#### shortcuts

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
shortcuts[] = {"512 + 0x11"};
```

#### sideDisabled

Type
:   [String](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
sideDisabled = "a3\ui_f\data\gui\rsc\rscdisplaymultiplayersetup\flag_none_ca.paa";
```

#### sideToggle

Type
:   [String](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
sideToggle = "a3\ui_f\data\gui\rsc\rscdisplaymultiplayersetup\flag_opfor_ca.paa";
```

#### soundClick

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   The sound to play, when the button is being released.

```
soundClick[] = {"",0.1,1};
```

#### soundDoubleClick

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   The sound to play, when the cursor enters the button's bounds.

```
soundDoubleClick[] = {"",0.1,1};
```

#### soundEnter

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   The sound to play, when the cursor enters the button's bounds.

```
soundEnter[] = {"",0.1,1};
```

#### soundEscape

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   The sound to play, when the button has been pushed and the mouse button is released when not over the control.

```
soundEscape[] = {"",0.1,1};
```

#### soundPush

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   The sound to play, when the button has been pushed.

```
soundPush[] = {"",0.1,1};
```

### T

#### textHeight

Type
:   [Number](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
textHeight = 0.38;
```

#### textMuted

Type
:   [String](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
textMuted = "\A3\Ui_f\Data\IGUI\RscIngameUI\RscDisplayChannel\MuteVON_crossed_ca.paa";
```

### U

#### url

Type
:   [String](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Link to open when control is pressed.

```
url = "";
```

## Default Classes

[![Arma 3](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/48px-Arma_3_logo_black.png)](offline_stub "Arma 3")

**AddOns:** Classes need to be initialised first with `class SomeClass;`


---

**Missions:** Since Arma 3 v2.02 one can use `import SomeClass;` to initialise a class (see the [import](import__Config_ "import (Config)") keyword).

In older versions, use "Default" <call> <BIS_fnc_exportGUIBaseClasses>; and paste the result into the [description.ext](Description.ext "Description.ext").

### RscActiveText

```
class RscActiveText
{
	deletable = 0;
	fade = 0;
	access = 0;
	type = CT_ACTIVETEXT;
	style = ST_CENTER;
	color[] = {0,0,0,1};
	colorActive[] = {0.3,0.4,0,1};
	colorDisabled[] = {1,1,1,0.25};
	soundEnter[] =
	{
		"",
		0.1,
		1
	};
	soundPush[] =
	{
		"",
		0.1,
		1
	};
	soundClick[] =
	{
		"",
		0.1,
		1
	};
	soundEscape[] =
	{
		"",
		0.1,
		1
	};
	text = "";
	default = 0;
	idc = -1;
	x = 0;
	y = 0;
	h = 0.035;
	w = 0.035;
	font = "RobotoCondensed";
	shadow = 2;
	sizeEx = GUI_TEXT_SIZE_MEDIUM;
	url = "";
	tooltipColorText[] = {1,1,1,1};
	tooltipColorBox[] = {1,1,1,1};
	tooltipColorShade[] = {0,0,0,0.65};
};
```

### RscActivePicture

```
class RscActivePicture : RscActiveText
{
	style = ST_MULTI + ST_TITLE_BAR;
	color[] = {1,1,1,0.5};
	colorActive[] = {1,1,1,1};
};
```

### RscActivePictureKeepAspect

```
class RscActivePictureKeepAspect : RscActivePicture
{
	style = ST_MULTI + ST_TITLE_BAR + ST_KEEP_ASPECT_RATIO;
};
```

Retrieved from "<https://community.bistudio.com/wiki?title=CT_ACTIVETEXT&oldid=351452>"

[Category](offline_stub "Special:Categories"):

* [Control Types](offline_stub "Category:Control Types")