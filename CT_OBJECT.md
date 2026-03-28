From Bohemia Interactive Community

Category: [Control Types](offline_stub "Category:Control Types")

| Control Types / MACRO (TYPE VALUE) | |
| --- | --- |
| Text/Image/Video | [CT_STATIC](CT_STATIC "CT STATIC") (0) | [CT_EDIT](CT_EDIT "CT EDIT") (2) | [CT_HTML](CT_HTML "CT HTML") (9) | [CT_STRUCTURED_TEXT](CT_STRUCTURED_TEXT "CT STRUCTURED TEXT") (13) |
| Buttons | [CT_BUTTON](CT_BUTTON "CT BUTTON") (1) | [CT_ACTIVETEXT](CT_ACTIVETEXT "CT ACTIVETEXT") (11) | [CT_SHORTCUTBUTTON](CT_SHORTCUTBUTTON "CT SHORTCUTBUTTON") (16) | [CT_CHECKBOX](CT_CHECKBOX "CT CHECKBOX") (77) | [CT_XBUTTON](CT_XBUTTON "CT XBUTTON") (41) |
| Lists | [CT_COMBO](CT_COMBO "CT COMBO") (4) | [CT_TOOLBOX](CT_TOOLBOX "CT TOOLBOX") (6) | [CT_CHECKBOXES](CT_CHECKBOXES "CT CHECKBOXES") (7) | [CT_TREE](CT_TREE "CT TREE") (12) | [CT_CONTROLS_TABLE](CT_CONTROLS_TABLE "CT CONTROLS TABLE") (19) | [CT_XCOMBO](CT_XCOMBO "CT XCOMBO") (44) | [CT_LISTBOX](CT_LISTBOX "CT LISTBOX") (5) | [CT_LISTNBOX](CT_LISTNBOX "CT LISTNBOX") (102) | [CT_LISTNBOX_CHECKABLE](CT_LISTNBOX_CHECKABLE "CT LISTNBOX CHECKABLE") (104) | [CT_XLISTBOX](CT_XLISTBOX "CT XLISTBOX") (45) |
| 3D Objects | CT_OBJECT (80) | [CT_OBJECT_ZOOM](CT_OBJECT_ZOOM "CT OBJECT ZOOM") (81) | [CT_OBJECT_CONTAINER](CT_OBJECT_CONTAINER "CT OBJECT CONTAINER") (82) | [CT_OBJECT_CONT_ANIM](CT_OBJECT_CONT_ANIM "CT OBJECT CONT ANIM") (83) |
| Maps | [CT_MAP](CT_MAP "CT MAP") (100) | [CT_MAP_MAIN](CT_MAP_MAIN "CT MAP MAIN") (101) |
| Meta | [CT_SLIDER](CT_SLIDER "CT SLIDER") (3) | [CT_XSLIDER](CT_XSLIDER "CT XSLIDER") (43) | [CT_PROGRESS](CT_PROGRESS "CT PROGRESS") (8) | [CT_CONTROLS_GROUP](CT_CONTROLS_GROUP "CT CONTROLS GROUP") (15) | [CT_WEBBROWSER](CT_WEBBROWSER "CT WEBBROWSER") (106) | [CT_EXTENSION](CT_EXTENSION "CT EXTENSION") (107) |
| Menu | [CT_CONTEXT_MENU](CT_CONTEXT_MENU "CT CONTEXT MENU") (14) | [CT_MENU](CT_MENU "CT MENU") (46) | [CT_MENU_STRIP](CT_MENU_STRIP "CT MENU STRIP") (47) |
| Unknown | [CT_STATIC_SKEW](CT_STATIC_SKEW "CT STATIC SKEW") (10) | [CT_HITZONES](CT_HITZONES "CT HITZONES") (17) | [CT_VEHICLETOGGLES](CT_VEHICLETOGGLES "CT VEHICLETOGGLES") (18) | [CT_XKEYDESC](CT_XKEYDESC "CT XKEYDESC") (40) | [CT_ANIMATED_TEXTURE](CT_ANIMATED_TEXTURE "CT ANIMATED TEXTURE") (45) | [CT_LINEBREAK](CT_LINEBREAK "CT LINEBREAK") (98) | [CT_USER](CT_USER "CT USER") (99) | [CT_ITEMSLOT](CT_ITEMSLOT "CT ITEMSLOT") (103) | [CT_VEHICLE_DIRECTION](CT_VEHICLE_DIRECTION "CT VEHICLE DIRECTION") (105) |

## Introduction

With this control type it is possible to integrate 3D objects into a dialog. For some more information you may want to look at this blog post by [User:Killzone_Kid](offline_stub "User:Killzone Kid"): <http://killzonekid.com/arma-scripting-tutorials-gui-part-6/>.

⚠

The y and z values for the [vectorDir](vectorDir "vectorDir") ([direction](#direction) array) and [vectorUp](vectorUp "vectorUp") ([up](#up)) are switched.   
  
The control position can be defined with either 'position' property, which is an array or separate 'x', 'y' and 'z' properties, which are floats. If both are used, the former overrides the latter.

* [![The head in the shown dialog is an object, though it is unknown how to set the actual face texture or additional objects.](/wikidata/images/thumb/b/b6/Arma3_player_profile.jpg/240px-Arma3_player_profile.jpg)](offline_stub "The head in the shown dialog is an object, though it is unknown how to set the actual face texture or additional objects.")

  The head in the shown dialog is an object, though it is unknown how to set the actual face texture or additional objects.

### Related commands & functions

* [Commands: General](offline_stub "Category:Command Group: GUI Control")
* [Commands: UI Eventhandlers](offline_stub "Category:Command Group: GUI Control - Event Handlers")
* [Commands: Object](offline_stub "Category:Command Group: GUI Control - Object")

### Related User Interface Eventhandlers

* [Events: General](User_Interface_Event_Handlers#Generic_Events "User Interface Event Handlers")
* [onObjectMoved](User_Interface_Event_Handlers#onObjectMoved "User Interface Event Handlers")

## Alphabetical Order

ⓘ

TokenNames common to most controls, such as x, y, w, h, text, idc... can be found [**here**](Arma__GUI_Configuration#Common_Properties "Arma: GUI Configuration").

⚠

Not all of the listed attributes might have an effect nor might the list be complete. All attributes were gathered with [this](https://github.com/7erra/BIKI.VR/blob/master/fnc/generateCTPage.sqf) config crawler.

```
#define CT_OBJECT 80
```

### B

#### boneHead

Type
:   [String](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
boneHead = "head";
```

#### boneLEye

Type
:   [String](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
boneLEye = "l_eye";
```

#### boneLEyelidDown

Type
:   [String](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
boneLEyelidDown = "eye_lwl";
```

#### boneLEyelidUp

Type
:   [String](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
boneLEyelidUp = "eye_upl";
```

#### boneLPupil

Type
:   [String](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
boneLPupil = "l_pupila";
```

#### boneREye

Type
:   [String](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
boneREye = "r_eye";
```

#### boneREyelidDown

Type
:   [String](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
boneREyelidDown = "eye_lwr";
```

#### boneREyelidUp

Type
:   [String](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
boneREyelidUp = "eye_upr";
```

#### boneRPupil

Type
:   [String](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
boneRPupil = "r_pupila";
```

### D

#### direction

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Equivalent of [vectorDir](vectorDir "vectorDir") with switched y and z values.

```
direction[] = {1,0,0};
```

### E

#### enableZoom

Type
:   [Number](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Toggle the ability to double click on the object to zoom in or out.

```
enableZoom = 1;
```

### F

#### faceType

Type
:   [String](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
faceType = "Man_A3";
```

### I

#### inBack

Type
:   [Number](TokenNameValueTypes "TokenNameValueTypes"), [String](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Determines which set of coordinates to use.

Number example:

```
inBack = 0;
```

String example:

```
inBack = "False";
```

### M

#### model

Type
:   [String](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Path to the to be used p3d file.

```
model = "\A3\ui_f\objects\face_preview";
```

#### modelWoman

Type
:   [String](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
modelWoman = "\A3\ui_f\objects\face_preview";
```

#### minGlobalLightIntensity

Type
:   [Number](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
minGlobalLightIntensity = 0.25;
```

### P

#### position

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Position of the object relative to [[0,0]](Arma_3_GUI_Coordinates "Arma 3 GUI Coordinates") on the screen.

```
position[] = {0,0,0.053};
```

### S

#### scale

Type
:   [Number](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Changes the size of the object.

```
scale = 0.35;
```

#### selectionArrow

Type
:   [String](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Compass object only.

```
selectionArrow = "";
```

#### selectionDate1

Type
:   [String](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Watch object only.

```
selectionDate1 = "";
```

#### selectionDate2

Type
:   [String](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Watch object only.

```
selectionDate2 = "";
```

#### selectionEyelid

Type
:   [String](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
selectionEyelid = "eyelids";
```

#### selectionGlasses

Type
:   [String](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
selectionGlasses = "eyelids";
```

#### selectionLBrow

Type
:   [String](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
selectionLBrow = "lBrow";
```

#### selectionLip

Type
:   [String](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
selectionLip = "LLip";
```

#### selectionLMouth

Type
:   [String](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
selectionLMouth = "lMouth";
```

#### selectionMBrow

Type
:   [String](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
selectionMBrow = "mBrow";
```

#### selectionMMouth

Type
:   [String](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
selectionMMouth = "mMouth";
```

#### selectionPersonality

Type
:   [String](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
selectionPersonality = "personality";
```

#### selectionRBrow

Type
:   [String](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
selectionRBrow = "rBrow";
```

#### selectionRMouth

Type
:   [String](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
selectionRMouth = "rMouth";
```

### U

#### up

Type
:   [Array](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Equivalent to [vectorUp](vectorUp "vectorUp") command where y and z values are swapped.

```
up[] = {0,1,0};
```

#### useGlobalLight

Type
:   [Number](TokenNameValueTypes "TokenNameValueTypes")

Description
:   Enables Global Illumination on the Object.

```
useGlobalLight = 0;
```

### W

#### waitForLoad

Type
:   [Number](TokenNameValueTypes "TokenNameValueTypes")

Description
:   n/a

```
waitForLoad = 0;
```

### X

#### xBack

Type
:   [Number](TokenNameValueTypes "TokenNameValueTypes")

Description
:   x [coordinate](Arma_3_GUI_Coordinates "Arma 3 GUI Coordinates") of the object with `inBack = 1`.

```
xBack = 0.6;
```

### Y

#### yBack

Type
:   [Number](TokenNameValueTypes "TokenNameValueTypes")

Description
:   < [coordinate](Arma_3_GUI_Coordinates "Arma 3 GUI Coordinates") of the object with `inBack = 1`.

```
yBack = 0.5;
```

### Z

#### z

Type
:   [Number](TokenNameValueTypes "TokenNameValueTypes")

Description
:   z [coordinate](Arma_3_GUI_Coordinates "Arma 3 GUI Coordinates") of the object with `inBack = 0`.

```
z = 0.2;
```

#### zBack

Type
:   [Number](TokenNameValueTypes "TokenNameValueTypes")

Description
:   z [coordinate](Arma_3_GUI_Coordinates "Arma 3 GUI Coordinates") of the object with `inBack = 1`.

```
zBack = 0.1;
```

#### zoomDuration

Type
:   [Number](TokenNameValueTypes "TokenNameValueTypes")

Description
:   How long the zooming animation takes.

```
zoomDuration = 1;
```

## Default Classes

[![Arma 3](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/48px-Arma_3_logo_black.png)](offline_stub "Arma 3")

**AddOns:** Classes need to be initialised first with `class SomeClass;`


---

**Missions:** Since Arma 3 v2.02 one can use `import SomeClass;` to initialise a class (see the [import](import__Config_ "import (Config)") keyword).

In older versions, use "Default" <call> <BIS_fnc_exportGUIBaseClasses>; and paste the result into the [description.ext](Description.ext "Description.ext").

### RscObject

```
class RscObject
{
	access = 0;
	type = CT_OBJECT;
	scale = 1;
	direction[] = {0,0,1};
	up[] = {0,1,0};
	shadow = 0;
};
```

## Other examples

```
class MyWatch
{
	idd = -1;
	class objects
	{
		class Watch /* : RscObject */
		{
			access = 0;
			shadow = 0;
			idc = 101;
			type = 80;
			model = "\core\watch\watch.p3d";
			selectionDate1 = "date1";
			selectionDate2 = "date2";
			selectionDay = "day";
			x = 0.7;
			xBack = 0.7;
			y = 0.12;
			yBack = 0.12;
			z = 0.22;
			zBack = 0.22;
			inBack = 0;
			enableZoom = 0;
			direction[] = { 0, 0, 1 };
			up[] = { 0, 1, 0 };
			zoomDuration = 1;
			scale = 0.7;
			waitForLoad = 0;
			class Animations
			{
				class WatchHour
				{
					type = "rotation";
					source = "clockHour";
					selection = "hodinova";
					axis = "osa";
					memory = 1;
					animPeriod = 0;
					angle0 = 0;
					angle1 = "rad 360";
				};
				class WatchMinute
				{
					type = "rotation";
					source = "clockMinute";
					selection = "minutova";
					axis = "osa";
					memory = 1;
					animPeriod = 0;
					angle0 = 0;
					angle1 = "rad 360";
				};
				class WatchSecond
				{
					type = "rotation";
					source = "clockSecond";
					selection = "vterinova";
					axis = "osa";
					memory = 1;
					animPeriod = 0;
					angle0 = 0;
					angle1 = "rad 360";
				};
			};
		};
	};
};
```

Retrieved from "<https://community.bistudio.com/wiki?title=CT_OBJECT&oldid=373015>"

[Category](offline_stub "Special:Categories"):

* [Control Types](offline_stub "Category:Control Types")