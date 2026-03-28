From Bohemia Interactive Community

(Redirected from [SafeZoneH](index "SafeZoneH"))

[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   [![safezone.jpg](/wikidata/images/thumb/a/ac/safezone.jpg/600px-safezone.jpg)](offline_stub)

    Returns the height of the screen in screen measurement units.
    Taken from top left corner of the default viewport (0,0) of the screen and going in the same direction as the Y axis, the value will be positive but resulting Y will end up beyond the bottom border.
    Therefore in order to calculate Y of the bottom screen border, the length of [safeZoneY](safeZoneY "safeZoneY") must be subtracted from safeZoneH, but because it is negative, it must be added instead.

    _screenBottomBorderY [=](a___b) safeZoneH [+](_) <safeZoneY>. The measurement units depend on the current screen resolution [getResolution](getResolution "getResolution"). See also [SafeZone](SafeZone "SafeZone").

Groups:
:   [GUI Control - Positioning](offline_stub "Category:Command Group: GUI Control - Positioning")

### Syntax

Syntax:
:   safeZoneH

Return Value:
:   [Number](Number "Number") - height of the screen in screen measurement units

### Examples

Example 1:
:   _screenHeight [=](a___b) safeZoneH;

Example 2:
:   _screenTopBorderY [=](a___b) <safeZoneY>;
    _screenBottomBorderY [=](a___b) safeZoneH [+](_) <safeZoneY>;

Example 3:
:   Create control 50% wide, 30% tall, centered on screen:

    <private> _ctrl [=](a___b) <findDisplay> 46 <createDisplay> "RscDisplayEmpty" <ctrlCreate> ["RscText", -1];
    _ctrl <ctrlSetBackgroundColor> [1,0,0,0.5];
    <private> _ctrlWidth [=](a___b) 0.5 [*](a___b) <safeZoneW>; // 50% of screen width
    <private> _ctrlHeight [=](a___b) 0.3 [*](a___b) safeZoneH; // 30% of screen height
    _ctrl <ctrlSetPositionW> _ctrlWidth;
    _ctrl <ctrlSetPositionH> _ctrlHeight;
    _ctrl <ctrlSetPositionX> ((<safeZoneW> <-> _ctrlWidth) [/](a___b) 2 [+](_) <safeZoneX>); // center it horizontally
    _ctrl <ctrlSetPositionY> ((safeZoneH <-> _ctrlHeight) [/](a___b) 2 [+](_) <safeZoneY>); // center it vertically
    _ctrl <ctrlCommit> 0;

### Additional Information

See also:
:   [SafeZone](SafeZone "SafeZone") [safeZoneX](safeZoneX "safeZoneX") [safeZoneY](safeZoneY "safeZoneY") [safeZoneW](safeZoneW "safeZoneW") [safeZoneXAbs](safeZoneXAbs "safeZoneXAbs") [safeZoneWAbs](safeZoneWAbs "safeZoneWAbs")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=safeZoneH&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=safeZoneH&oldid=369130>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 2 version 1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")
* [Arma 2: New Scripting Commands](offline_stub "Category:Arma 2: New Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: GUI Control - Positioning](offline_stub "Category:Command Group: GUI Control - Positioning")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")