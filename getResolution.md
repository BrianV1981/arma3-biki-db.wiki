From Bohemia Interactive Community

[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.55") [1.55](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.55")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Returns an array containing all information about current client screen resolution.

    [![Arma 3](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/48px-Arma_3_logo_black.png)](offline_stub "Arma 3")

    **Render resolution** is not returned by this command.  
    A sampling setting of **50%** means half of native width *and* half of native height, resulting in a render resolution of ***25%*** the original resolution.

    ⚠

    The engine default value for fovTop is **0.75** in case it is needed to calculate difference with custom FOV.

    ⓘ

    The aspectRatio is calculated as fovLeft / fovTop and should be the same as screenW / screenH for undistorted image if the FOV is custom. Some of the common values:

    | 16/9 | 16/10 | 5/4 | 4/3 | 16/9 triple screen |
    | --- | --- | --- | --- | --- |
    | 1.777777(…) | 1.6 | 1.25 | 1.333333(…) | 5.333333(…) |

Groups:
:   [System](offline_stub "Category:Command Group: System")[GUI Control - Positioning](offline_stub "Category:Command Group: GUI Control - Positioning")

### Syntax

Syntax:
:   getResolution

Return Value:
:   [Array](Array "Array") - [screenW, screenH, viewPortW, viewPortH, aspectRatio, uiScale, fovTop, fovLeft, tripleHead, textureQuality]

    * screenW: [Number](Number "Number") - width of the screen in pixels
    * screenH: [Number](Number "Number") - height of the screen in pixels
    * viewPortW: [Number](Number "Number") - width of the **4:3** view port in pixels
    * viewPortH: [Number](Number "Number") - height of the **4:3** view port in pixels
    * aspectRatio: [Number](Number "Number") - screen aspect ratio
    * uiScale: [Number](Number "Number") - the scale of the UI, which affects view port size:

    :   Arma 3

        | Very Small | Small | Normal | Large | Very Large |
        | --- | --- | --- | --- | --- |
        | 0.47 | 0.55 | 0.7 | 0.85 | 1 |

    * [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.94") [1.94](offline_stub "Category:Introduced with Arma 3 version 1.94") fovTop: [Number](Number "Number") - vertical FOV in [radians](rad "rad"), the same as fovTop value from the user profile
    * [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.94") [1.94](offline_stub "Category:Introduced with Arma 3 version 1.94") fovLeft: [Number](Number "Number") - horizontal FOV in [radians](rad "rad"), the same asfovLeft value from the user profile
    * [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.94") [1.94](offline_stub "Category:Introduced with Arma 3 version 1.94") tripleHead: [Boolean](Boolean "Boolean") - [true](true "true") if user has triple head screen (see also [safeZoneXAbs](safeZoneXAbs "safeZoneXAbs"), [safeZoneWAbs](safeZoneWAbs "safeZoneWAbs"))
    * [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.10") [2.10](offline_stub "Category:Introduced with Arma 3 version 2.10") textureQuality: [Number](Number "Number") - current texture quality set in user preferences in 0..1 range, where 0 is lowest, 1 is highest

### Examples

Example 1:
:   <private> _res [=](a___b) getResolution;

    Example result with a single 16:9 monitor:

    [
    1920, // width
    1080, // height
    792, // 2D viewport width
    594, // 2D viewport height
    1.77778, // aspect ratio
    0.55, // UI scale
    0.75, // fovTop
    1.33333, // fovLeft
    <false> // tripleHead
    ]

    Example result with a triple 16:9 monitor setup:

    [
    5760, // width
    1080, // height
    792, // 2D viewport width
    594, // 2D viewport height
    5.33333, // aspect ratio
    0.55 // UI scale
    ]

    Example result on a dedicated server:

    [
    160, // width
    120, // height
    136, // 2D viewport width
    102, // 2D viewport height
    1.33333, // aspect ratio
    0.85 // UI scale
    ]

### Additional Information

See also:
:   [getObjectFOV](getObjectFOV "getObjectFOV") [worldToScreen](worldToScreen "worldToScreen") [screenToWorld](screenToWorld "screenToWorld") [safeZoneX](safeZoneX "safeZoneX") [safeZoneY](safeZoneY "safeZoneY") [safeZoneW](safeZoneW "safeZoneW") [safeZoneH](safeZoneH "safeZoneH")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=getResolution&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Tom_48_97](offline_stub "User:Tom 48 97") - [c](offline_stub "Special:Contributions/Tom 48 97")
:   Posted on Dec 20, 2010 - 05:38 (UTC)
:   This command can be useful to play a video (see this function [BIS_fnc_playVideo](BIS_fnc_playVideo "BIS fnc playVideo")) in the given format if you have compiled it for different UI scale.

Retrieved from "<https://community.bistudio.com/wiki?title=getResolution&oldid=353369>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 2: Operation Arrowhead version 1.55](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.55")
* [Arma 2: Operation Arrowhead: New Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: New Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: System](offline_stub "Category:Command Group: System")
* [Command Group: GUI Control - Positioning](offline_stub "Category:Command Group: GUI Control - Positioning")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")