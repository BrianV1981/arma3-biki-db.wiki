From Bohemia Interactive Community

(Redirected from [DialogControls-EditBox](index "DialogControls-EditBox"))  

Category: [Control Types](offline_stub "Category:Control Types")

| Control Types / MACRO (TYPE VALUE) | |
| --- | --- |
| Text/Image/Video | [CT_STATIC](CT_STATIC "CT STATIC") (0) | CT_EDIT (2) | [CT_HTML](CT_HTML "CT HTML") (9) | [CT_STRUCTURED_TEXT](CT_STRUCTURED_TEXT "CT STRUCTURED TEXT") (13) |
| Buttons | [CT_BUTTON](CT_BUTTON "CT BUTTON") (1) | [CT_ACTIVETEXT](CT_ACTIVETEXT "CT ACTIVETEXT") (11) | [CT_SHORTCUTBUTTON](CT_SHORTCUTBUTTON "CT SHORTCUTBUTTON") (16) | [CT_CHECKBOX](CT_CHECKBOX "CT CHECKBOX") (77) | [CT_XBUTTON](CT_XBUTTON "CT XBUTTON") (41) |
| Lists | [CT_COMBO](CT_COMBO "CT COMBO") (4) | [CT_TOOLBOX](CT_TOOLBOX "CT TOOLBOX") (6) | [CT_CHECKBOXES](CT_CHECKBOXES "CT CHECKBOXES") (7) | [CT_TREE](CT_TREE "CT TREE") (12) | [CT_CONTROLS_TABLE](CT_CONTROLS_TABLE "CT CONTROLS TABLE") (19) | [CT_XCOMBO](CT_XCOMBO "CT XCOMBO") (44) | [CT_LISTBOX](CT_LISTBOX "CT LISTBOX") (5) | [CT_LISTNBOX](CT_LISTNBOX "CT LISTNBOX") (102) | [CT_LISTNBOX_CHECKABLE](CT_LISTNBOX_CHECKABLE "CT LISTNBOX CHECKABLE") (104) | [CT_XLISTBOX](CT_XLISTBOX "CT XLISTBOX") (45) |
| 3D Objects | [CT_OBJECT](CT_OBJECT "CT OBJECT") (80) | [CT_OBJECT_ZOOM](CT_OBJECT_ZOOM "CT OBJECT ZOOM") (81) | [CT_OBJECT_CONTAINER](CT_OBJECT_CONTAINER "CT OBJECT CONTAINER") (82) | [CT_OBJECT_CONT_ANIM](CT_OBJECT_CONT_ANIM "CT OBJECT CONT ANIM") (83) |
| Maps | [CT_MAP](CT_MAP "CT MAP") (100) | [CT_MAP_MAIN](CT_MAP_MAIN "CT MAP MAIN") (101) |
| Meta | [CT_SLIDER](CT_SLIDER "CT SLIDER") (3) | [CT_XSLIDER](CT_XSLIDER "CT XSLIDER") (43) | [CT_PROGRESS](CT_PROGRESS "CT PROGRESS") (8) | [CT_CONTROLS_GROUP](CT_CONTROLS_GROUP "CT CONTROLS GROUP") (15) | [CT_WEBBROWSER](CT_WEBBROWSER "CT WEBBROWSER") (106) | [CT_EXTENSION](CT_EXTENSION "CT EXTENSION") (107) |
| Menu | [CT_CONTEXT_MENU](CT_CONTEXT_MENU "CT CONTEXT MENU") (14) | [CT_MENU](CT_MENU "CT MENU") (46) | [CT_MENU_STRIP](CT_MENU_STRIP "CT MENU STRIP") (47) |
| Unknown | [CT_STATIC_SKEW](CT_STATIC_SKEW "CT STATIC SKEW") (10) | [CT_HITZONES](CT_HITZONES "CT HITZONES") (17) | [CT_VEHICLETOGGLES](CT_VEHICLETOGGLES "CT VEHICLETOGGLES") (18) | [CT_XKEYDESC](CT_XKEYDESC "CT XKEYDESC") (40) | [CT_ANIMATED_TEXTURE](CT_ANIMATED_TEXTURE "CT ANIMATED TEXTURE") (45) | [CT_LINEBREAK](CT_LINEBREAK "CT LINEBREAK") (98) | [CT_USER](CT_USER "CT USER") (99) | [CT_ITEMSLOT](CT_ITEMSLOT "CT ITEMSLOT") (103) | [CT_VEHICLE_DIRECTION](CT_VEHICLE_DIRECTION "CT VEHICLE DIRECTION") (105) |

## Introduction

An **edit**able text **box**, which allows the user to either enter text himself or to select and copy its content.

* [![Two edit boxes with text. The upper one has some text selected.](/wikidata/images/thumb/f/fb/CT_EDIT.jpg/240px-CT_EDIT.jpg)](offline_stub "Two edit boxes with text. The upper one has some text selected.")

  Two edit boxes with text. The upper one has some text selected.
* [![CT_EDIT with the autocomplete option.](/wikidata/images/thumb/8/8e/CT_EDIT_code.png/240px-CT_EDIT_code.png)](offline_stub "CT_EDIT with the autocomplete option.")

  CT_EDIT with the [autocomplete](#autocomplete) option.

### Related commands & functions

* [Commands: General](offline_stub "Category:Command Group: GUI Control")
* [Commands: UI Eventhandlers](offline_stub "Category:Command Group: GUI Control - Event Handlers")
* [endl](endl "endl") (to insert line breaks)

### Related User Interface Eventhandlers

* [Events: General](User_Interface_Event_Handlers#Generic_Events "User Interface Event Handlers")

## Alphabetical Order

ⓘ

TokenNames common to most controls, such as x, y, w, h, text, idc... can be found [**here**](Arma__GUI_Configuration#Common_Properties "Arma: GUI Configuration").

⚠

Not all of the listed attributes might have an effect nor might the list be complete. All attributes were gathered with [this](https://github.com/7erra/BIKI.VR/blob/master/fnc/generateCTPage.sqf) config crawler.

```
#define CT_EDIT 2
```

### A

#### autocomplete

Type
:   [String](TokenNameValueTypes "TokenNameValueTypes"), [Number](TokenNameValueTypes "TokenNameValueTypes")

Description
:   One of:

* "" (no autocompletion)
* "scripting" (entered text will automatically be completed with matching script command)
* "general" (autocomplete will use some of the last entered words like the chat does)

String example:

```
autocomplete = "";
```

Number example:

```
autocomplete = 0;
```

### C

#### canModify

Type
:   [Number](TokenNameValueTypes "TokenNameValueTypes")

Description
:   When 0, only (optionally combined with `⇧ Shift`) `←`, `→`, `HOME`, `END` and `Ctrl` + `C` can be used

```
canModify = 1;
```

#### colorActive

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
colorActive[] = {0.23,0.35,0.42,0.9};
```

#### colorSelection

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   The text selection highlight color.

```
colorSelection[] = {"(profilenamespace getvariable ['GUI_BCG_RGB_R',0.13])","(profilenamespace getvariable ['GUI_BCG_RGB_G',0.54])","(profilenamespace getvariable ['GUI_BCG_RGB_B',0.21])",1};
```

### F

#### forceDrawCaret

Type
:   [Number](TokenNameValueTypes "TokenNameValueTypes")

Description
:   When 1, the caret will be drawn even when control has no focus or is disabled.

```
forceDrawCaret = 1;
```

### L

#### linespacing

Type
:   [Number](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
linespacing = 1;
```

### M

#### maxChars

Type
:   [Number](TokenNameValueTypes "TokenNameValueTypes")

Description
:   The limit for how many characters could be displayed or entered, counting new line characters too.

```
maxChars = 3;
```

## Default Classes

[![Arma 3](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/48px-Arma_3_logo_black.png)](offline_stub "Arma 3")

**AddOns:** Classes need to be initialised first with `class SomeClass;`


---

**Missions:** Since Arma 3 v2.02 one can use `import SomeClass;` to initialise a class (see the [import](import__Config_ "import (Config)") keyword).

In older versions, use "Default" <call> <BIS_fnc_exportGUIBaseClasses>; and paste the result into the [description.ext](Description.ext "Description.ext").

### RscEdit

```
class RscEdit
{
	deletable = 0;
	fade = 0;
	access = 0;
	type = CT_EDIT;
	x = 0;
	y = 0;
	h = 0.04;
	w = 0.2;
	colorBackground[] = {0,0,0,0};
	colorText[] = {0.95,0.95,0.95,1};
	colorDisabled[] = {1,1,1,0.25};
	colorSelection[] =
	{
		"(profilenamespace getvariable ['GUI_BCG_RGB_R',0.13])",
		"(profilenamespace getvariable ['GUI_BCG_RGB_G',0.54])",
		"(profilenamespace getvariable ['GUI_BCG_RGB_B',0.21])",
		1
	};
	autocomplete = "";
	text = "";
	size = 0.2;
	style = ST_FRAME; // use ST_NO_RECT to remove the small frame
	font = "RobotoCondensed";
	shadow = 2;
	sizeEx = GUI_TEXT_SIZE_MEDIUM;
	canModify = 1;
	tooltipColorText[] = {1,1,1,1};
	tooltipColorBox[] = {1,1,1,1};
	tooltipColorShade[] = {0,0,0,0.65};
};
```

Retrieved from "<https://community.bistudio.com/wiki?title=CT_EDIT&oldid=364738>"

[Category](offline_stub "Special:Categories"):

* [Control Types](offline_stub "Category:Control Types")