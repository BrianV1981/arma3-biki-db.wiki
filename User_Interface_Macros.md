From Bohemia Interactive Community

(Redirected from [User Interface Macros](index "User Interface Macros"))  

Category: [Take On Helicopters: Editing](offline_stub "Category:Take On Helicopters: Editing")

Take On Helicopters offers unbinarized user interface macros and parent classes for anybody who wants to include them in their [Config.cpp](Config.cpp "Config.cpp") or [Description.ext](Description.ext "Description.ext").

Knowledge of [PreProcessor Commands](PreProcessor_Commands "PreProcessor Commands") is required for use.

## defineDIKCodes.inc

```
#include "\hsim\UI_H\hpp\defineDIKCodes.inc"
```

DIK codes of every keyboard key. Useful for [User Interface Event Handlers](User_Interface_Event_Handlers "User Interface Event Handlers") and button shortcuts.

### Sample code

```
shortcuts[] = {INPUT_CTRL_OFFSET + DIK_P}; //--- Button is activated when Ctrl+S is pressed
```

## defineResincl.inc

```
#include "\hsim\UI_H\hpp\defineResincl.inc"
```

Latest defined [constants](Arma__GUI_Configuration#Constants "Arma: GUI Configuration") for use in [Display](Display "Display") and [Control](Control "Control") classes. Amongst others contains control types, colors, grids

### Sample code

```
style = ST_LEFT + ST_MULTI; //--- Text in control can contain multiple lines and is alligned to left
```

## defineCommon.inc

*Requires defineResincl.inc*

```
#include "\hsim\UI_H\hpp\defineCommon.inc"
```

Game specific [grids](offline_stub "User Interface Grids (page does not exist)"), [colors](User_Interface_Colors "User Interface Colors"), text sizes etc.

### Sample code

```
//--- Control position alligned to defined grid
x = 1 * GUI_GRID_W + GUI_GRID_X;
y = 18 * GUI_GRID_H + GUI_GRID_Y;
w = 10 * GUI_GRID_W;
h = 1 * GUI_GRID_H;
```

## rscCommon.inc

*Requires defineResincl.inc and defineCommon.inc*

```
#include "\hsim\UI_H\hpp\rscCommon.inc"
```

Basic [parent classes](Arma__GUI_Configuration#Controls "Arma: GUI Configuration").

### Sample code

```
//--- Control inherited from RscText base class
class textColorG : RscText
{
};
```

Retrieved from "<https://community.bistudio.com/wiki?title=Take_On_Helicopters:_User_Interface_Macros&oldid=370434>"

[Category](offline_stub "Special:Categories"):

* [Take On Helicopters: Editing](offline_stub "Category:Take On Helicopters: Editing")