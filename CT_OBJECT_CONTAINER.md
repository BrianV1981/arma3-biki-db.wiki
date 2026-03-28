From Bohemia Interactive Community

Category: [Control Types](offline_stub "Category:Control Types")

| Control Types / MACRO (TYPE VALUE) | |
| --- | --- |
| Text/Image/Video | [CT_STATIC](CT_STATIC "CT STATIC") (0) | [CT_EDIT](CT_EDIT "CT EDIT") (2) | [CT_HTML](CT_HTML "CT HTML") (9) | [CT_STRUCTURED_TEXT](CT_STRUCTURED_TEXT "CT STRUCTURED TEXT") (13) |
| Buttons | [CT_BUTTON](CT_BUTTON "CT BUTTON") (1) | [CT_ACTIVETEXT](CT_ACTIVETEXT "CT ACTIVETEXT") (11) | [CT_SHORTCUTBUTTON](CT_SHORTCUTBUTTON "CT SHORTCUTBUTTON") (16) | [CT_CHECKBOX](CT_CHECKBOX "CT CHECKBOX") (77) | [CT_XBUTTON](CT_XBUTTON "CT XBUTTON") (41) |
| Lists | [CT_COMBO](CT_COMBO "CT COMBO") (4) | [CT_TOOLBOX](CT_TOOLBOX "CT TOOLBOX") (6) | [CT_CHECKBOXES](CT_CHECKBOXES "CT CHECKBOXES") (7) | [CT_TREE](CT_TREE "CT TREE") (12) | [CT_CONTROLS_TABLE](CT_CONTROLS_TABLE "CT CONTROLS TABLE") (19) | [CT_XCOMBO](CT_XCOMBO "CT XCOMBO") (44) | [CT_LISTBOX](CT_LISTBOX "CT LISTBOX") (5) | [CT_LISTNBOX](CT_LISTNBOX "CT LISTNBOX") (102) | [CT_LISTNBOX_CHECKABLE](CT_LISTNBOX_CHECKABLE "CT LISTNBOX CHECKABLE") (104) | [CT_XLISTBOX](CT_XLISTBOX "CT XLISTBOX") (45) |
| 3D Objects | [CT_OBJECT](CT_OBJECT "CT OBJECT") (80) | [CT_OBJECT_ZOOM](CT_OBJECT_ZOOM "CT OBJECT ZOOM") (81) | CT_OBJECT_CONTAINER (82) | [CT_OBJECT_CONT_ANIM](CT_OBJECT_CONT_ANIM "CT OBJECT CONT ANIM") (83) |
| Maps | [CT_MAP](CT_MAP "CT MAP") (100) | [CT_MAP_MAIN](CT_MAP_MAIN "CT MAP MAIN") (101) |
| Meta | [CT_SLIDER](CT_SLIDER "CT SLIDER") (3) | [CT_XSLIDER](CT_XSLIDER "CT XSLIDER") (43) | [CT_PROGRESS](CT_PROGRESS "CT PROGRESS") (8) | [CT_CONTROLS_GROUP](CT_CONTROLS_GROUP "CT CONTROLS GROUP") (15) | [CT_WEBBROWSER](CT_WEBBROWSER "CT WEBBROWSER") (106) | [CT_EXTENSION](CT_EXTENSION "CT EXTENSION") (107) |
| Menu | [CT_CONTEXT_MENU](CT_CONTEXT_MENU "CT CONTEXT MENU") (14) | [CT_MENU](CT_MENU "CT MENU") (46) | [CT_MENU_STRIP](CT_MENU_STRIP "CT MENU STRIP") (47) |
| Unknown | [CT_STATIC_SKEW](CT_STATIC_SKEW "CT STATIC SKEW") (10) | [CT_HITZONES](CT_HITZONES "CT HITZONES") (17) | [CT_VEHICLETOGGLES](CT_VEHICLETOGGLES "CT VEHICLETOGGLES") (18) | [CT_XKEYDESC](CT_XKEYDESC "CT XKEYDESC") (40) | [CT_ANIMATED_TEXTURE](CT_ANIMATED_TEXTURE "CT ANIMATED TEXTURE") (45) | [CT_LINEBREAK](CT_LINEBREAK "CT LINEBREAK") (98) | [CT_USER](CT_USER "CT USER") (99) | [CT_ITEMSLOT](CT_ITEMSLOT "CT ITEMSLOT") (103) | [CT_VEHICLE_DIRECTION](CT_VEHICLE_DIRECTION "CT VEHICLE DIRECTION") (105) |

## Introduction

See [CT_OBJECT](CT_OBJECT "CT OBJECT") for more information on the basics of object dialogs. In addition to [CT_OBJECT](CT_OBJECT "CT OBJECT") this control type supports the addition of controls inside of a predefined area of the object which means that if the object moves so do the controls inside of it.

ⓘ

For an object with selections one can use user texture. For example "\A3\Misc_F\Helpers\UserTexture1m.p3d" has selections: usertexture, usertexture TL,usertexture TR, usertexture BL.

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
#define CT_OBJECT_CONTAINER 82
```

### A

#### Areas

Type
:   [Class](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
class Areas
{
	class Usertexture
	{
		selection = "display";
		class Controls
		{
		};
	};
};
```

### D

#### direction

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
direction[] = {0,0,1};
```

### E

#### enableZoom

Type
:   [Number](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
enableZoom = 1;
```

### I

#### inBack

Type
:   [Number](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
inBack = 0;
```

### M

#### model

Type
:   [String](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
model = "\core\notepad\notepad.p3d";
```

### P

#### paper1

Type
:   [String](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
paper1 = "#(argb,8,8,3)color(1,1,1,1)";
```

#### paper2

Type
:   [String](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
paper2 = "#(argb,8,8,3)color(1,1,1,1)";
```

#### paper3

Type
:   [String](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
paper3 = "#(argb,8,8,3)color(1,1,1,1)";
```

#### paper4

Type
:   [String](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
paper4 = "#(argb,8,8,3)color(1,1,1,1)";
```

#### paper5

Type
:   [String](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
paper5 = "#(argb,8,8,3)color(1,1,1,1)";
```

#### paper6

Type
:   [String](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
paper6 = "#(argb,8,8,3)color(1,1,1,1)";
```

#### paper7

Type
:   [String](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
paper7 = "#(argb,8,8,3)color(1,1,1,1)";
```

#### position

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
position[] = {-0.08,0,0.32};
```

#### positionBack

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
positionBack[] = {-0.325,0.197,0.8};
```

### S

#### scale

Type
:   [Number](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
scale = 1.2;
```

#### selectionPaper

Type
:   [String](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
selectionPaper = "paper";
```

### U

#### up

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
up[] = {0,1,0};
```

### X

#### xBack

Type
:   [String](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
xBack = "25 * (((safezoneW / safezoneH) min 1.2) / 40) + (safezoneX + (safezoneW - ((safezoneW / safezoneH) min 1.2))/2)";
```

### Y

#### yBack

Type
:   [String](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
yBack = "12 * ((((safezoneW / safezoneH) min 1.2) / 1.2) / 25) + (safezoneY + (safezoneH - (((safezoneW / safezoneH) min 1.2) / 1.2))/2)";
```

### Z

#### z

Type
:   [Number](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
z = 1;
```

#### zBack

Type
:   [Number](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
zBack = 2;
```

#### zoomDuration

Type
:   [Number](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
zoomDuration = 0.5;
```

## Default Classes

[![Arma 3](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/48px-Arma_3_logo_black.png)](offline_stub "Arma 3")

**AddOns:** Classes need to be initialised first with `class SomeClass;`


---

**Missions:** Since Arma 3 v2.02 one can use `import SomeClass;` to initialise a class (see the [import](import__Config_ "import (Config)") keyword).

In older versions, use "Default" <call> <BIS_fnc_exportGUIBaseClasses>; and paste the result into the [description.ext](Description.ext "Description.ext").

None

## Other Examples

```
class MyDrink
{

	idd = -1;
	movingEnable = 0;
	enableSimulation = 1;
	
	class Objects
	{
	
		class Can
		{
		
			onObjectMoved = "systemChat str _this";
			
			idc = -1;
			type = 82;
			model = "\A3\Structures_F\Items\Food\Can_V3_F.p3d";
			scale = 1;
			
			direction[] = {0, -0.35, -0.65};
			up[] = {0, 0.65, -0.35};
			
			//position[] = {0,0,0.2}; optional
			
			x = 0.5;
			y = 0.5;
			z = 0.2;
			
			//positionBack[] = {0,0,1.2}; optional
			
			xBack = 0.5;
			yBack = 0.5;
			zBack = 1.2;
			
			inBack = 1;
			enableZoom = 1;
			zoomDuration = 0.001;
			class Areas
			{
				class Something1
				{
					selection = "Area_1";
					// game will expect "Area_1 TL", "Area_1 TR", "Area_1 BL" memory points (Top Left, Top Right, Bottom Left) to be present in memory LOD. Basing on that surface will be created for rendering your controls

					// Only controls are supported (no object in object)
					class Controls
					{
					};
				};
				// Multiple areas are supported
				class Something2
				{
					selection = "Area_2";
					// game will expect "Area_2 TL", "Area_2 TR", "Area_2 BL" memory points (Top Left, Top Right, Bottom Left) to be present in memory LOD. Basing on that surface will be created for rendering your controls
					class Controls
					{
					};
				};
			};
		};
	};
};
```

Retrieved from "<https://community.bistudio.com/wiki?title=CT_OBJECT_CONTAINER&oldid=364508>"

[Category](offline_stub "Special:Categories"):

* [Control Types](offline_stub "Category:Control Types")