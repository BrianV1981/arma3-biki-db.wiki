From Bohemia Interactive Community

Category: [Control Types](offline_stub "Category:Control Types")

| Control Types / MACRO (TYPE VALUE) | |
| --- | --- |
| Text/Image/Video | [CT_STATIC](CT_STATIC "CT STATIC") (0) | [CT_EDIT](CT_EDIT "CT EDIT") (2) | [CT_HTML](CT_HTML "CT HTML") (9) | [CT_STRUCTURED_TEXT](CT_STRUCTURED_TEXT "CT STRUCTURED TEXT") (13) |
| Buttons | [CT_BUTTON](CT_BUTTON "CT BUTTON") (1) | [CT_ACTIVETEXT](CT_ACTIVETEXT "CT ACTIVETEXT") (11) | [CT_SHORTCUTBUTTON](CT_SHORTCUTBUTTON "CT SHORTCUTBUTTON") (16) | [CT_CHECKBOX](CT_CHECKBOX "CT CHECKBOX") (77) | [CT_XBUTTON](CT_XBUTTON "CT XBUTTON") (41) |
| Lists | [CT_COMBO](CT_COMBO "CT COMBO") (4) | [CT_TOOLBOX](CT_TOOLBOX "CT TOOLBOX") (6) | [CT_CHECKBOXES](CT_CHECKBOXES "CT CHECKBOXES") (7) | [CT_TREE](CT_TREE "CT TREE") (12) | [CT_CONTROLS_TABLE](CT_CONTROLS_TABLE "CT CONTROLS TABLE") (19) | [CT_XCOMBO](CT_XCOMBO "CT XCOMBO") (44) | [CT_LISTBOX](CT_LISTBOX "CT LISTBOX") (5) | [CT_LISTNBOX](CT_LISTNBOX "CT LISTNBOX") (102) | [CT_LISTNBOX_CHECKABLE](CT_LISTNBOX_CHECKABLE "CT LISTNBOX CHECKABLE") (104) | [CT_XLISTBOX](CT_XLISTBOX "CT XLISTBOX") (45) |
| 3D Objects | [CT_OBJECT](CT_OBJECT "CT OBJECT") (80) | [CT_OBJECT_ZOOM](CT_OBJECT_ZOOM "CT OBJECT ZOOM") (81) | [CT_OBJECT_CONTAINER](CT_OBJECT_CONTAINER "CT OBJECT CONTAINER") (82) | [CT_OBJECT_CONT_ANIM](CT_OBJECT_CONT_ANIM "CT OBJECT CONT ANIM") (83) |
| Maps | [CT_MAP](CT_MAP "CT MAP") (100) | [CT_MAP_MAIN](CT_MAP_MAIN "CT MAP MAIN") (101) |
| Meta | [CT_SLIDER](CT_SLIDER "CT SLIDER") (3) | [CT_XSLIDER](CT_XSLIDER "CT XSLIDER") (43) | [CT_PROGRESS](CT_PROGRESS "CT PROGRESS") (8) | [CT_CONTROLS_GROUP](CT_CONTROLS_GROUP "CT CONTROLS GROUP") (15) | [CT_WEBBROWSER](CT_WEBBROWSER "CT WEBBROWSER") (106) | CT_EXTENSION (107) |
| Menu | [CT_CONTEXT_MENU](CT_CONTEXT_MENU "CT CONTEXT MENU") (14) | [CT_MENU](CT_MENU "CT MENU") (46) | [CT_MENU_STRIP](CT_MENU_STRIP "CT MENU STRIP") (47) |
| Unknown | [CT_STATIC_SKEW](CT_STATIC_SKEW "CT STATIC SKEW") (10) | [CT_HITZONES](CT_HITZONES "CT HITZONES") (17) | [CT_VEHICLETOGGLES](CT_VEHICLETOGGLES "CT VEHICLETOGGLES") (18) | [CT_XKEYDESC](CT_XKEYDESC "CT XKEYDESC") (40) | [CT_ANIMATED_TEXTURE](CT_ANIMATED_TEXTURE "CT ANIMATED TEXTURE") (45) | [CT_LINEBREAK](CT_LINEBREAK "CT LINEBREAK") (98) | [CT_USER](CT_USER "CT USER") (99) | [CT_ITEMSLOT](CT_ITEMSLOT "CT ITEMSLOT") (103) | [CT_VEHICLE_DIRECTION](CT_VEHICLE_DIRECTION "CT VEHICLE DIRECTION") (105) |

## Introduction

⚠

This is a experimental feature currently available for testing on Development-Branch. It is not yet decided whether this will become available in Stable branch. Please provide Feedback on the [Arma Discord](https://discord.gg/arma)'s #dev_rc_branch channel.

Extension controls are controlled and rendered by [Extensions](Extensions "Extensions"). The constant *type* property for these controls usually is CT_EXTENSION.
All inputs to the control are forwarded to the Extension. And the Extension will render the UI into a prepared texture that will then be displayed.

### Related commands & functions

* [Commands: General](offline_stub "Category:Command Group: GUI Control")
* [Commands: UI Eventhandlers](offline_stub "Category:Command Group: GUI Control - Event Handlers")

### Related User Interface Eventhandlers

* [Events: General](User_Interface_Event_Handlers#Generic_Events "User Interface Event Handlers")

## Alphabetical Order

ⓘ

TokenNames common to most controls, such as x, y, w, h, text, idc... can be found [**here**](Arma__GUI_Configuration#Common_Properties "Arma: GUI Configuration").

⚠

Not all of the listed attributes might have an effect nor might the list be complete. All attributes were gathered with [this](https://github.com/7erra/BIKI.VR/blob/master/fnc/generateCTPage.sqf) config crawler.

```
#define CT_EXTENSION 107
```

### C

#### colorBackground

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Color of the background (The backing texture gets cleared to this color before the Extension's OnDraw). If the UI is not created (Extension not found, or doesn't offer the uiClass), this color fills the whole control.

```
colorBackground[] = {0,0,0,0};
```

### E

#### extension

Type
:   [String](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Name of the Extension that provides this UI Control.

```
extension = "RVExtensionTest";
```

### T

#### tileH

Type
:   [Number](TokenNameValueTypes "TokenNameValueTypes"), [String](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Height of one tile. Used with ST_TILE_PICTURE to create a repeating wall of pictures, such as the fullscreen backgrounds in the [Eden Editor](offline_stub "Category:Eden Editor"). Uses [GUI Coordinates](GUI_Coordinates "GUI Coordinates").

Number example:

```
tileH = 1;
```

String example:

```
tileH = "4 / (32 * pixelH)";
```

#### tileW

Type
:   [Number](TokenNameValueTypes "TokenNameValueTypes"), [String](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Width of one tile. Used with ST_TILE_PICTURE to create a repeating wall of pictures, such as the fullscreen backgrounds in the [Eden Editor](offline_stub "Category:Eden Editor"). Uses [GUI Coordinates](GUI_Coordinates "GUI Coordinates").

Number example:

```
tileW = 1;
```

String example:

```
tileW = "8 / (32 * pixelW)";
```

### U

#### uiClass

Type
:   [String](TokenNameValueTypes "TokenNameValueTypes")

Description
:   "Classname" of the UI, gets passed to the Extension, the Extension has to interpret it and choose what UI to display (If the Extension offers multiple UI Elements).

```
uiClass = "TestUI_123";
```

## Default Classes

[![Arma 3](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/48px-Arma_3_logo_black.png)](offline_stub "Arma 3")

**AddOns:** Classes need to be initialised first with `class SomeClass;`


---

**Missions:** Since Arma 3 v2.02 one can use `import SomeClass;` to initialise a class (see the [import](import__Config_ "import (Config)") keyword).

In older versions, use "Default" <call> <BIS_fnc_exportGUIBaseClasses>; and paste the result into the [description.ext](Description.ext "Description.ext").

### RscExtension

Baseline RscExtension example

```
class RscExtension
{
	type = CT_EXTENSION; // 107
	idc = -1;
	deletable = 0;
	style = 0;
	colorBackground[] = {0,0,0,0};
	x = 0;
	y = 0;
	w = 0.3;
	h = 0.3;
	extension = "ExtensionNameHere";
	uiClass = "ClassNameHere";
};
```

### RscWebBrowser

Web Browser sample, utilizing <https://github.com/arma3/RVExtensionImGui/blob/main/dllmain.cpp#L76>

```
class RscExtension
{
	type = CT_EXTENSION; // 107
	idc = -1;
	deletable = 0;
	style = 0;
	colorBackground[] = {0,0,0,0};
	x = 0;
	y = 0;
	w = 0.3;
	h = 0.3;
	extension = "RVExtensionTest";
	uiClass = "webbrowser_https://arma3.com/";
};
```

Retrieved from "<https://community.bistudio.com/wiki?title=CT_EXTENSION&oldid=368965>"

[Category](offline_stub "Special:Categories"):

* [Control Types](offline_stub "Category:Control Types")