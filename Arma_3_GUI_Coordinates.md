From Bohemia Interactive Community

(Redirected from [Arma 3 GUI Coordinates](index "Arma 3 GUI Coordinates"))  

Category: [GUI Topics](offline_stub "Category:GUI Topics")

## Example

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.66") [1.66](offline_stub "Category:Introduced with Arma 3 version 1.66")
You can check some of the grid systems on an interactive test menu ingame:

* Open [Eden Editor](offline_stub "Category:Eden Editor")
* Open debug console (Tools > Debug Console)
* Execute this code while in Editor Edit mode:

  <findDisplay> 313 <createDisplay> "RscTestGrids";

Or

* Execute this code while in Editor Preview mode:

  <createDialog> "RscTestGrids";

This will create a menu where you can see how all grid systems react to specific resolutions, aspect ratios and interface sizes.

:   [![a3 GUI grids.png](/wikidata/images/thumb/c/c5/a3_GUI_grids.png/320px-a3_GUI_grids.png)](offline_stub)

* Hovering over each grid will show a detailed description in tooltip.
* Data for each grid shows the current size and max number of grids horizontally and vertically. Useful for making sure your menu proportions will work in all combinations.
* Click COPY TO CLIPBOARD button to copy a code with an example that can be used directly in [Config.cpp](Config.cpp "Config.cpp") or [Description.ext](Description.ext "Description.ext").

## Grids

### Choosing a grid

You have the choice between the following grids:

* Absolute
* SafeZone
* GUI_GRID
* PixelGrid

The following table contains some scenarios and which grid to choose accordingly.

| Scenario | Grid |
| --- | --- |
| Creating a UI with the same style as all ingame dialogs in Arma 3 | GUI_GRID |
| Extending an Arma 3 UI |
| Creating/Extending a UI for [Eden](offline_stub "Category:Eden Editor") | PixelGrid |
| Creating a new and completely custom UI |
| Working with relative positions (e.g. 50% of the screen) | SafeZone |

### Absolute

[![Logo A0.png](/wikidata/images/thumb/0/04/Logo_A0.png/30px-Logo_A0.png)](offline_stub "Category:Introduced with Operation Flashpoint version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint version 1.00")
The absolute grid refers to a 4:3 screen with UI size "Very Large". It is the oldest of the three grids (absolute, safeZone and pixelGrid). Because of this it is never advisable to use it. Config example:

```
class TextAbsolute : RscText
{
	text = "Absolute grid";
	x = 0;
	y = 0.5;
	w = 0.15;
	h = 0.028;
};
```

### SafeZone

[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")

[![](/wikidata/images/thumb/6/6b/UI_12-3.jpg/500px-UI_12-3.jpg)](offline_stub)

safeZone values and their position on a triple screen setup.

To keep the dialog on screen the safeZone values were introduced. For more information see the [SafeZone](SafeZone "SafeZone") dedicated page. Here is a quick overview over the six commands:

| Command | Explanation |
| --- | --- |
| [safeZoneX](safeZoneX "safeZoneX") | The left edge of the screen on SINGLE monitor settings. |
| [safeZoneXAbs](safeZoneXAbs "safeZoneXAbs") | The left edge of the screen on MULTIPLE monitors (Triple Head, three screens). |
| [safeZoneY](safeZoneY "safeZoneY") | The top edge of the screen. |
| [safeZoneW](safeZoneW "safeZoneW") | The width of the screen in a SINGLE monitor setup (or the center one in case of triple head). |
| [safeZoneWAbs](safeZoneWAbs "safeZoneWAbs") | The width of a triple head setup. In case of a single monitor this is equal to safeZoneW. |
| [safeZoneH](safeZoneH "safeZoneH") | The height of the screen |

```
//--- Text box which covers the top right quarter of the (center) screen
class TextboxTopRightQuarter : RscText
{
	x = safezoneX + 0.5 * safeZoneW;
	y = safezoneY;
	w = 0.5 * safezoneW;
	h = 0.5 * safezoneH;
};
//--- Textbox which covers the entire screen on a triple head setup
class TextboxFullTripleScreen : RscText
{
	x = safeZoneXAbs;
	y = safeZoneY;
	w = safeZoneWAbs;
	h = safeZoneH;
};
```

### GUI_GRID

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[![](/wikidata/images/thumb/7/76/GUI_GRID_defines.png/500px-GUI_GRID_defines.png)](offline_stub)

GUI_GRIDs on "Very Large", "Normal" and "Very Small" (from top to bottom) on a 1920x1080 (16:9) screen. Not shown here are the pictures for the UI sizes "Small" and "Large".

The GUI_GRID is based on the safeZone grid and is used by the majority of the game's dialogs. The additional functionality is the possibility to stay on screen even with different user settings such as aspect ratio or UI scale. It also helps to keep a uniform style between dialogs. If you are using the base classes starting with "Rsc" then it is advisable to use this grid as some attributes (eg. fonts) will only scale correctly with this grid. The defines for use in configs and scripts can be accessed by adding this line to your config:

```
#include "\a3\ui_f\hpp\definecommongrids.inc"
```

The following table will list the most commonly used grids which are defined in said file. To use them add the appropiate suffix _X, _Y, _W or _H to the variable name, eg GUI_GRID includes GUI_GRID_X, GUI_GRID_Y, GUI_GRID_W and GUI_GRID_H. The second and third column refer to where the dialog will originate from on other UI sizes.

| #define | Horizontal | Vertical | Notes |
| --- | --- | --- | --- |
| GUI_GRID | Left | Bottom | Example: Escape menu (RscDisplayInterrupt) |
| GUI_GRID_CENTER | Center | Middle | Example: RscDisplayTeamSwitch |
| GUI_GRID_TOPCENTER | Center | Top |  |
| GUI_GRID_BOTTOMCENTER | Center | Bottom | Example: Revive UI |
| GUI_GRID_CENTER_BOTTOM | Center | Bottom | Same as GUI_GRID_BOTTOMCENTER |
| GUI_GRID_TOPLEFT | Left | Top | Diary (the top left part of the map) |

Additionally you can add the following macros to cover the remaining positions (left center, entire right side):

```
#define GUI_GRID_CENTERLEFT_X GUI_GRID_X
#define GUI_GRID_CENTERLEFT_Y GUI_GRID_CENTER_Y
#define GUI_GRID_CENTERLEFT_W GUI_GRID_W
#define GUI_GRID_CENTERLEFT_H GUI_GRID_H

#define GUI_GRID_TOPRIGHT_X (safeZoneX + safeZoneW - GUI_GRID_WAbs)
#define GUI_GRID_TOPRIGHT_Y (safeZoneY)
#define GUI_GRID_TOPRIGHT_W GUI_GRID_W
#define GUI_GRID_TOPRIGHT_H GUI_GRID_H

#define GUI_GRID_CENTERRIGHT_X GUI_GRID_TOPRIGHT_X
#define GUI_GRID_CENTERRIGHT_Y GUI_GRID_CENTER_Y
#define GUI_GRID_CENTERRIGHT_W GUI_GRID_W
#define GUI_GRID_CENTERRIGHT_H GUI_GRID_H

#define GUI_GRID_BOTTOMRIGHT_X GUI_GRID_TOPRIGHT_X
#define GUI_GRID_BOTTOMRIGHT_Y GUI_GRID_Y
#define GUI_GRID_BOTTOMRIGHT_W GUI_GRID_W
#define GUI_GRID_BOTTOMRIGHT_H GUI_GRID_H
```

The GUI_GRID divides the screen into 40 parts on the horizontal axis and into 25 vertically. Therefore no content should have negative x or y values nor should it exceed a width of 40 or a height of 25. Using a height of 25 or width of 40 is not the same as using screen height or width because the GUI_GRID will get smaller with smaller UI sizes as it should be. Examples:

```
//--- Okay, will use entire available space:
x = GUI_GRID_CENTER_X + 0 * GUI_GRID_CENTER_W;
y = GUI_GRID_CENTER_Y + 0 * GUI_GRID_CENTER_H;
w = 40 * GUI_GRID_CENTER_W;
h = 25 * GUI_GRID_CENTER_H;
```

```
//--- NOT okay:
x = GUI_GRID_CENTER_X - 1 * GUI_GRID_CENTER_W;
y = GUI_GRID_CENTER_Y - 1 * GUI_GRID_CENTER_H;
w = 50 * GUI_GRID_CENTER_W;
h = 30 * GUI_GRID_CENTER_H;
```

The second example will dissapear on certain settings on the left and top edge as well as exceed the screen's width and height.

Here is a copy paste example:

```
#include "\a3\ui_f\hpp\definecommongrids.inc"
#define GUI_TEXT_SIZE_SMALL 	(GUI_GRID_H * 0.8)
#define GUI_TEXT_SIZE_MEDIUM 	(GUI_GRID_H * 1)
#define GUI_TEXT_SIZE_LARGE 	(GUI_GRID_H * 1.2)
class RscStructuredText
{
	deletable = 0;
	fade = 0;
	access = 0;
	type = CT_STRUCTURED_TEXT;
	idc = -1;
	style = ST_LEFT;
	colorText[] = {1,1,1,1};
	class Attributes
	{
		font = "RobotoCondensed";
		color = "#ffffff";
		colorLink = "#D09B43";
		align = "left";
		shadow = 1;
	};
	x = 0;
	y = 0;
	h = 0;
	w = 0;
	text = "";
	size = GUI_TEXT_SIZE_MEDIUM;
	shadow = 1;
};
class MyDialog
{
	idd = -1;
	class controls
	{
		class TextGUIGRID : RscStructuredText
		{
			text = "Text on the left bottom";
			x = GUI_GRID_X + 0 * GUI_GRID_W;
			y = GUI_GRID_Y + 24 * GUI_GRID_H;
			w = 40 * GUI_GRID_W;
			h = 1 * GUI_GRID_H;
		};
		class TextGUIGRIDCENTER : RscStructuredText
		{
			text = "<t align='center'>Text in the middle</t>";
			x = GUI_GRID_CENTER_X + 0 * GUI_GRID_CENTER_W;
			y = GUI_GRID_CENTER_Y + 12.5 * GUI_GRID_CENTER_H;
			w = 40 * GUI_GRID_CENTER_W;
			h = 1 * GUI_GRID_CENTER_H;
		};
		class TextGUIGRIDTOPCENTER : RscStructuredText
		{
			text = "<t align='center'>Text in the top center</t>";
			x = GUI_GRID_TOPCENTER_X + 0 * GUI_GRID_TOPCENTER_W;
			y = GUI_GRID_TOPCENTER_Y + 0 * GUI_GRID_TOPCENTER_H;
			w = 40 * GUI_GRID_TOPCENTER_W;
			h = 1 * GUI_GRID_TOPCENTER_H;
		};
		class TextGUIGRIDBOTTOMCENTER : RscStructuredText
		{
			text = "<t align='center'>Text bottom center</t>";
			x = GUI_GRID_BOTTOMCENTER_X + 0 * GUI_GRID_BOTTOMCENTER_W;
			y = GUI_GRID_BOTTOMCENTER_Y + 24 * GUI_GRID_BOTTOMCENTER_H;
			w = 40 * GUI_GRID_BOTTOMCENTER_W;
			h = 1 * GUI_GRID_BOTTOMCENTER_H;
		};
		class TextGUIGRIDTOPLEFT : TextGUIGRID
		{
			text = "Text on the left top";
			x = GUI_GRID_TOPLEFT_X + 0 * GUI_GRID_TOPLEFT_W;
			y = GUI_GRID_TOPLEFT_Y + 0 * GUI_GRID_TOPLEFT_H;
			// w and h are inherited from TextGUIGRID 
			// GUI_GRID_name_W and GUI_GRID_name_H are the same for every define
		};
	};
};
```

### [Pixel Grid](Pixel_Grid_System "Pixel Grid System")

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.60") [1.60](offline_stub "Category:Introduced with Arma 3 version 1.60") [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.62") [1.62](offline_stub "Category:Introduced with Arma 3 version 1.62")
The pixel grid system was introduced to resolve issues with UI elements which appeared not as they should be because of the fact that the computer can't draw in between pixels. For a more in depth explanation of the grid go to the [dedicated BIKI page](Pixel_Grid_System "Pixel Grid System"). The base controls from which to inherit from usually start with ctrl, eg. ctrlPicture, ctrlStrucuturedText, etc.. Mixing controls with different grids on the same dialog might lead to undesired visuals.

#### Commands

| Command | Explanation |
| --- | --- |
| [pixelW](pixelW "pixelW") | Width of one pixel. On displays with too fine resolution (e.g., 4K), it can get too small for practical use. |
| [pixelH](pixelH "pixelH") | Height of one pixel. On displays with too fine resolution (e.g., 4K), it can get too small for practical use. |
| [pixelGrid](pixelGrid "pixelGrid") | Multiplier based on resolution, interface size and some config values. It can be divided by up to 4 and still be a whole number. Due to this rounding, some interface sizes may use the same value. |
| [pixelGridBase](pixelGridBase "pixelGridBase") | Multiplier only based on the screen resolution. |
| [pixelGridNoUIScale](pixelGridNoUIScale "pixelGridNoUIScale") | Similar to pixelGrid, but affected only by resolution, not interface size. Usually used to keep some important elements, e.g., spotlight buttons in the main menu. |

#### Includes

```
#include "\a3\3DEN\UI\macros.inc"
#include "\a3\3DEN\UI\macroexecs.inc"
```

| #define | Explanation |
| --- | --- |
| GRID_W | Width of one grid |
| GRID_H | Height of one grid |
| CENTER_X | Vertical screen center |
| CENTER_Y | Horizontal screen center |

#### Examples

```
#include "\a3\3DEN\UI\macros.inc"
#include "\a3\3DEN\UI\macroexecs.inc"
class ctrlDefaultText : ctrlDefault
{
	sizeEx = "4.32 * (1 / (getResolution select 3)) * pixelGrid * 0.5";
	font = "RobotoCondensedLight";
	shadow = 1;
};
class ctrlStructuredText : ctrlDefaultText
{
	type = CT_STRUCTURED_TEXT;
	colorBackground[] = {0,0,0,0};
	size = "4.32 * (1 / (getResolution select 3)) * pixelGrid * 0.5";
	text = "";
	class Attributes
	{
		align = "left";
		color = "#ffffff";
		colorLink = "";
		size = 1;
		font = "RobotoCondensedLight";
	};
	onCanDestroy = "";
	onDestroy = "";
};
class MyPixelGridDialog
{
	idd = -1;
	class controls
	{
		class TextLeftTop : ctrlStructuredText
		{
			text = "Left top";
			x = safeZoneX + 0 * GRID_W;
			y = safeZoneY + 0 * GRID_H;
			w = 50 * GRID_W;
			h = 5 * GRID_H;
			colorBackground[] = {1,0,0,1};
		};
		class TextCenterMiddle : TextLeftTop
		{
			text = "Center middle";
			x = CENTER_X - 25 * GRID_W;
			y = CENTER_Y - 2.5 * GRID_H;
		};
		class TextRightBottom : TextLeftTop
		{
			text = "Left bottom";
			x = safeZoneX + safeZoneW - 50 * GRID_W;
			y = safeZoneY + safeZoneH - 5 * GRID_H;
		};
	};
};
```

## Controls Groups

The calculation of the x and y coordinates of a control within a [CT_CONTROLS_GROUP](CT_CONTROLS_GROUP "CT CONTROLS GROUP") are relative to the controlsGroup's position, so a position of [0,0] would be in the top left corner of the controlsGroup. Negative values will make content inaccessible. Controls which lie outside of the controls groups area or exceed its width or height will add scrollbars to the controls group. Here is an example which positions a control inside of a controls group so that it covers the top left quarter of the screen while the controls group theoretically covers the entire screen:

```
import RscControlsGroup;
import RscText;
class RscTestDialog
{
	idd = -1;
	class Controls
	{
		class Group : RscControlsGroup
		{
			idc = -1;
			x = safeZoneX;
			y = safeZoneY;
			w = safeZoneW;
			h = safeZoneH;
			class Controls
			{
				class Text : RscText
				{
					idc = -1;
					colorBackground[] = {1,0,0,0.2};
					x = 0;
					y = 0;
					w = 0.5 * safeZoneW;
					h = 0.5 * safeZoneH;
				};
			};
		};
	};
};
```

## Using the grids in the GUI Editor

The currently used grid in the GUI editor is the GUI_GRID but only in name. It actually uses the absolute grid:

| GUI Editor | Arma 3 default | Explanation | For actual GUI_GRID |
| --- | --- | --- | --- |
| X: | 0 | Horizontal origin | (<safeZoneX>) |
| Y: | 0 | Vertical origin | (<safeZoneY> [+](_) <safeZoneH> <-> (((<safeZoneW> [/](a___b) <safeZoneH>) <min> 1.2) [/](a___b) 1.2)) |
| Area W: | 1 | Total width of the grid | ((<safeZoneW> [/](a___b) <safeZoneH>) <min> 1.2) |
| Area H: | 1 | Total height of the grid | (((<safeZoneW> [/](a___b) <safeZoneH>) <min> 1.2) [/](a___b) 1.2) |
| Segment W: | 0.025 | Width of one grid | (((<safeZoneW> [/](a___b) <safeZoneH>) <min> 1.2) [/](a___b) 40) |
| Segment H: | 0.04 | Height of one grid | ((((<safeZoneW> [/](a___b) <safeZoneH>) <min> 1.2) [/](a___b) 1.2) [/](a___b) 25) |
| Variable: | GUI_GRID | Variable when grid is exported | GUI_GRID |

To fix this you can press `Ctrl` + `G` to define your own grid. Be aware that it is not saved when closing the GUI editor. This is what it should be like:  
[![guieditorgrid.png](/wikidata/images/thumb/2/2b/guieditorgrid.png/900px-guieditorgrid.png)](offline_stub)

To use other grids you have to replace all macros. For GUI_GRID this would mean:

```
//--- New grid for new A3 displays
#define GUI_GRID_WAbs		((safezoneW / safezoneH) min 1.2)
#define GUI_GRID_HAbs		(GUI_GRID_WAbs / 1.2) //--- Replace GUI_GRID_WAbs
#define GUI_GRID_W			(GUI_GRID_WAbs / 40) //--- Replace GUI_GRID_WAbs
#define GUI_GRID_H			(GUI_GRID_HAbs / 25) //--- Replace GUI_GRID_HAbs 
#define GUI_GRID_X			(safezoneX)
#define GUI_GRID_Y			(safezoneY + safezoneH - GUI_GRID_HAbs) //--- Replace GUI_GRID_HAbs
```

Will become:

```
//--- New grid for new A3 displays
#define GUI_GRID_WAbs		((safezoneW / safezoneH) min 1.2)
#define GUI_GRID_HAbs		(((safezoneW / safezoneH) min 1.2)/ 1.2)
#define GUI_GRID_W			(((safezoneW / safezoneH) min 1.2)/ 40)
#define GUI_GRID_H			((((safezoneW / safezoneH) min 1.2)/ 1.2)/ 25)
#define GUI_GRID_X			(safezoneX)
#define GUI_GRID_Y			(safezoneY + safezoneH - (((safezoneW / safezoneH) min 1.2)/ 1.2))
```

## The size/sizeEx attribute

ⓘ

**sizeEx** and **size** both have the same functionality. Some controls use the **size** property, others **sizeEx**.

Some controls make use of the size or sizeEx attribute. These attributes set the fontsize of the control. They expect a number in the format of UI coordinates, therefore you should use the same coordinates as the one you used for the h attribute, e.g:

```
class TextControl : RscText
{
	text = "Large text";
	x = GUI_GRID_CENTER_X + 1 * GUI_GRID_CENTER_W;
	y = GUI_GRID_CENTER_Y + 0 * GUI_GRID_CENTER_H;
	w = 23 * GUI_GRID_CENTER_W;
	h = 2 * GUI_GRID_CENTER_H;
	sizeEx = 2 * GUI_GRID_CENTER_H;
};
```

You can also use the following defines for GUI_GRIDs:

```
#define GUI_TEXT_SIZE_SMALL (GUI_GRID_H * 0.8)
#define GUI_TEXT_SIZE_MEDIUM (GUI_GRID_H * 1)
#define GUI_TEXT_SIZE_LARGE (GUI_GRID_H * 1.2)
```

And for the pixelGrid:

```
class TextControl : ctrlStructuredText
{
	text = "Large text";
	x = CENTER_X - 20 * GRID_W;
	y = CENTER_Y - 5 * GRID_H;
	w = 40 * GRID_W;
	h = 10 * GRID_H;
	size = 10 * GRID_H;
};
```

With the defines from macroexecs.inc and macros.inc:

```
class TextControl : RscText
{
	text = "Large text";
	x = CENTER_X - 20 * GRID_W;
	y = CENTER_Y - 5 * GRID_H;
	w = 40 * GRID_W;
	h = 10 * GRID_H;
	sizeEx = SIZEEX_PURISTA(SIZE_M); // A macro used to easily set the font size according to some predefined size values and a coefficient. The macro gets the size nearest to the one which was inputted.
};
```

List of available pixelGrid font sizes:

| sizeEx | |  | size | |
| --- | --- | --- | --- | --- |
| #define | Value | #define | Value |
| SIZEEX_XS | 3.0 | SIZE_XS | 3.5 |
| SIZEEX_S | 4.0 | SIZE_S | 4 |
| SIZEEX_M | 4.5 | SIZE_M | 5 |
| SIZEEX_L | 5.0 | SIZE_L | 5 |
| SIZEEX_XL | 6.0 | SIZE_XL | 6 |

## Converting to relative position or pixel position

Since the GUI coordinates are only usable in the game, here are some ways to convert a given screen position to either relative position or pixel position:  
A given screen coordinate on the x axis is given by the equation:

x [=](a___b) <safeZoneX> [+](_) A [*](a___b) <safeZoneW>

Where x is the coordinate from Arma and A is the relative position of that coordinate. When we solve for A we get:

A [=](a___b) (x <-> <safeZoneX>) [/](a___b) <safeZoneW>

We can do the same with the Y coordinate:

y [=](a___b) <safeZoneY> [+](_) B [*](a___b) <safeZoneH>
B [=](a___b) (y <-> <safeZoneY>) [/](a___b) <safeZoneH>

If we want to have the pixel position we can simply use [pixelW](pixelW "pixelW") and [pixelH](pixelH "pixelH") instead of [safeZoneW](safeZoneW "safeZoneW") and [safeZoneH](safeZoneH "safeZoneH"):

x [=](a___b) <safeZoneX> [+](_) C [*](a___b) <pixelW>
C [=](a___b) (x <-> <safeZoneX>) [/](a___b) <pixelW>
y [=](a___b) <safeZoneY> [+](_) D [*](a___b) <pixelH>
D [=](a___b) (y <-> <safeZoneY>) [/](a___b) <pixelH>

Here is an implementation of this calculation in sqf which you can execute in [Eden](offline_stub "Category:Eden Editor"):

<findDisplay> 313 <displayRemoveEventHandler> ["MouseMoving", <missionNamespace> <getVariable> ["EHID", -1]];
EHID [=](a___b) <findDisplay> 313 <displayAddEventHandler> ["MouseMoving", {
<params> ["_display", "_xPos", "_yPos"];
<toFixed> 5;
_mp [=](a___b) <getMousePosition>;
_mp <params> ["_xp", "_yp"];
_mpRel [=](a___b) [
(_xp <-> <safeZoneX>) [/](a___b) <safeZoneW>,
(_yp <-> <safeZoneY>) [/](a___b) <safeZoneH>
];
_mpPixel [=](a___b) [
(_xp <-> <safeZoneX>) [/](a___b) <pixelW>,
(_yp <-> <safeZoneY>) [/](a___b) <pixelH>
] <apply> { <round> [_x](Magic_Variables#x) };
<systemChat> <format> ["Absolute: %1 | Relative: %2 | Pixel: %3", _mp, _mpRel, _mpPixel];
}];

An application of this method can be found in this [BI Forum thread](https://forums.bohemia.net/forums/topic/233823-how-to-recognize-coordinates-of-4-corners-of-screenshot/).

Retrieved from "<https://community.bistudio.com/wiki?title=Arma_3:_GUI_Coordinates&oldid=376721>"

[Category](offline_stub "Special:Categories"):

* [GUI Topics](offline_stub "Category:GUI Topics")