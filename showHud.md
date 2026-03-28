From Bohemia Interactive Community

(Redirected from [showHud](index "showHud"))

[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Enable / disable showing of HUD. Defines visibility of weapon crosshair and any informational tags that appear when pointing the weapon at an object as well as availability of the default action menu. Unfortunately, it also hides icons drawn with [drawIcon3D](drawIcon3D "drawIcon3D").

    [![Arma 3](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/48px-Arma_3_logo_black.png)](offline_stub "Arma 3")

    **Since Arma 3 v1.50** there is a Description.ext's [showHUD[]](Description.ext#showHUD "Description.ext") array param that is identical in format to the extended showHUD command.

    When present, it will disable showHUD command entirely, allowing mission makers to permanently alter visibility of some HUD elements.  
    **Since Arma 3 v2.04** it is possible to force drawing of [drawIcon3D](drawIcon3D "drawIcon3D") icons when HUD is hidden.
    The icons will also show when custom camera is [created](camCreate "camCreate") and the view is switched to it via [switchCamera](switchCamera "switchCamera") or [cameraEffect](cameraEffect "cameraEffect") provided [cameraEffectEnableHUD](cameraEffectEnableHUD "cameraEffectEnableHUD") is enabled.

    For more information see [drawIcon3D](drawIcon3D "drawIcon3D").

Groups:
:   [Interaction](offline_stub "Category:Command Group: Interaction")

### Syntax

Syntax:
:   showHUD enable

Parameters:
:   enable: [Boolean](Boolean "Boolean")

Return Value:
:   [Nothing](Nothing "Nothing")

### Alternative Syntax

Syntax:
:   showHUD [scriptedHUD, info, radar, compass, direction, menu, group, cursors, panels, kills, showIcon3D]

Parameters:
:   scriptedHUD: [Boolean](Boolean "Boolean") - show scripted HUD such as weapon crosshair, action menu and overlays created with [cutRsc](cutRsc "cutRsc") and [titleRsc](titleRsc "titleRsc"). Same as showHUD's first syntax
:   info: [Boolean](Boolean "Boolean") - (Optional, default [true](true "true")) show vehicle, soldier and weapon info
:   radar: [Boolean](Boolean "Boolean") - (Optional, default [true](true "true")) show vehicle radar
:   compass: [Boolean](Boolean "Boolean") - (Optional, default [true](true "true")) show vehicle compass
:   direction: [Boolean](Boolean "Boolean") - (Optional, default [true](true "true")) show tank direction indicator. Not present in vanilla Arma 3
:   menu: [Boolean](Boolean "Boolean") - (Optional, default [true](true "true")) show commanding menu (HC related menus)
:   group: [Boolean](Boolean "Boolean") - (Optional, default [true](true "true")) show group info bar (Squad leader info bar)
:   cursors: [Boolean](Boolean "Boolean") - (Optional, default [true](true "true")) show HUD weapon cursors (connected with scripted HUD)

since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/25px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.70") [1.70](offline_stub "Category:Introduced with Arma 3 version 1.70")
:   panels: [Boolean](Boolean "Boolean") - (Optional, default [true](true "true")) show [Arma 3: Custom Info](Arma_3__Custom_Info "Arma 3: Custom Info")
:   kills: [Boolean](Boolean "Boolean") - (Optional, default [true](true "true")) show "x killed by y" [systemChat](systemChat "systemChat") messages

since [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/25px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.04") [2.04](offline_stub "Category:Introduced with Arma 3 version 2.04")
:   showIcon3D: [Boolean](Boolean "Boolean") - (Optional, default [false](false "false")) show icons drawn with [drawIcon3D](drawIcon3D "drawIcon3D") even when the HUD is hidden

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   showHUD <false>;

Example 2:
:   Hide vehicle radar and compass:

    showHUD [
    <true>, // scriptedHUD
    <true>, // info
    <false>, // radar
    <false>, // compass
    <true>, // direction
    <true>, // menu
    <true>, // group
    <true>, // cursors
    <true>, // panels
    <true>, // kills
    <true> // showIcon3D
    ];

Example 3:
:   Check if HUD visibility is hardcoded in mission config and showHUD command is overridden:

    <private> _disabledShowHUD [=](a___b) <isArray> (<missionConfigFile> [>>](config_greater_greater_name) "showHUD");

### Additional Information

See also:
:   [shownHUD](shownHUD "shownHUD") [showCinemaBorder](showCinemaBorder "showCinemaBorder") [showSubtitles](showSubtitles "showSubtitles") [showWatch](showWatch "showWatch") [showRadio](showRadio "showRadio") [showMap](showMap "showMap") [showGPS](showGPS "showGPS") [showCompass](showCompass "showCompass") [showPad](showPad "showPad")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=showHUD&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Killzone_Kid](offline_stub "User:Killzone Kid") - [c](offline_stub "Special:Contributions/Killzone Kid")
:   Posted on Aug 17, 2015 - 19:08 (UTC)
:   The "cursors" parameter controls visibility of the action menu as well as weapon cursors.
    However if 1st param "hud" hides and disables action menu, param "cursors" only hides it. So you get invisible action menu that is fully operational.
    [inGameUISetEventHandler](inGameUISetEventHandler "inGameUISetEventHandler") will still fire on interaction, giving the information about selected item on the action menu even if you cannot see it.
    Unfortunately it also hides icons drawn with [drawIcon3D](drawIcon3D "drawIcon3D").

[POLPOX](offline_stub "User:POLPOX") - [c](offline_stub "Special:Contributions/POLPOX")
:   Posted on Mar 01, 2020 - 14:33 (UTC)
:   showHUD <false>;

    removes [Contact](Arma_3_Contact "Arma 3 Contact")'s compass that is shown at the top of the screen.

Retrieved from "<https://community.bistudio.com/wiki?title=showHUD&oldid=377971>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 2 version 1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")
* [Arma 2: New Scripting Commands](offline_stub "Category:Arma 2: New Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Interaction](offline_stub "Category:Command Group: Interaction")
* [Scripting Commands: Local Effect](offline_stub "Category:Scripting Commands: Local Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")