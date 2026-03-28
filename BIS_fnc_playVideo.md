From Bohemia Interactive Community

[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.56") [1.56](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.56")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Plays in-game video with a range of options. The function can be [called](call "call") or [spawned](spawn "spawn"). If [spawned](spawn "spawn"), [scriptDone](scriptDone "scriptDone") command can be used to see if video is stopped or finished. If [called](call "call") in scheduled environment, the next line of code will not process until the video is stopped or finished.  
    The function also calls "BIS_fnc_playVideo_started" and "BIS_fnc_playVideo_stopped" Scripted Event Handlers in [missionNamespace](missionNamespace "missionNamespace") - see [BIS_fnc_addScriptedEventHandler](BIS_fnc_addScriptedEventHandler "BIS fnc addScriptedEventHandler") and [Arma 3: Scripted Event Handlers](Arma_3__Scripted_Event_Handlers "Arma 3: Scripted Event Handlers").

    ⓘ

    * to play the video on an object, e.g an in-game screen, see [Example 3](#Example_3)
    * the video can be stopped in a variety of ways - see [Example 4](#Example_4)
    * see [OGV File Format](OGV_File_Format "OGV File Format") for format and conversion information.

Execution:
:   [call](call "call")

Groups:
:   [GUI](offline_stub "Category:Function Group: GUI")

### Syntax

Syntax:
:   [content, size, color, skipVarName, bgColor, keepAspect] spawn BIS_fnc_playVideo

Parameters:
:   content: [String](String "String") - full path to .ogv file
:   size: [Array](Array "Array") of [Numbers](Number "Number") - (Optional, default [[safeZoneX](safeZoneX "safeZoneX"), [safeZoneY](safeZoneY "safeZoneY"), [safeZoneW](safeZoneW "safeZoneW"), [safeZoneH](safeZoneH "safeZoneH")]) screen size in format [x, y, w, h]

    ⓘ

    If the aspect ratio of the size parameter is not the same as the aspect ratio of the video file, black bars will be visibile. The video will not be stretched
:   color: [Array](Array "Array") of [Numbers](Number "Number") - (Optional, default [1,1,1,1]) foreground color in format [r, g, b, a]
:   skipVarName: [String](String "String") - (Optional, default "BIS_fnc_playVideo_skipVideo") [missionNamespace](missionNamespace "missionNamespace") variable to skip the video when variable is [true](true "true")
:   bgColor: [Array](Array "Array") format [Color (RGBA)](Color "Color") - (Optional, default: [0,0,0,1]) background color in format [r, g, b, a]
:   keepAspect: [Boolean](Boolean "Boolean") - (Optional, default [true](true "true")) [true](true "true") to keep original video aspect ratio (background color will fill the void), [false](false "false") to stretch

Return Value:
:   [Boolean](Boolean "Boolean") - [true](true "true")

### Examples

Example 1:
:   <private> _video [=](a___b) ["A3\Missions_F_EPA\video\A_in_intro.ogv"] <spawn> BIS_fnc_playVideo;

Example 2:
:   <private> _video [=](a___b) ["\a3\missions_f_exp\video\exp_m04_v01.ogv"] <call> BIS_fnc_playVideo;

Example 3:
:   _video [=](a___b) "a3\missions_f_exp\video\exp_m07_vout.ogv";
    _screen [=](a___b) "Land_TripodScreen_01_large_F" <createVehicle> (<player> <modelToWorld> [0,10,0]);
    _screen <setObjectTexture> [0, _video];
    [_video, [10, 10]] <call> BIS_fnc_playVideo;

Example 4:
:   How to stop the video:

    * call or spawn the function with an empty string:

      [""] <call> BIS_fnc_playVideo;
    * call or spawn the function with another video:

      ["\a3\missions_f_exp\video\exp_m04_v02.ogv"] <call> BIS_fnc_playVideo;
    * set the variable "BIS_fnc_playVideo_skipVideo" to [true](true "true"):

      <missionNamespace> <setVariable> ["BIS_fnc_playVideo_skipVideo", <true>];
    * set the custom skip variable (*skipVarName*) to [true](true "true"):

      <missionNamespace> <setVariable> ["MyCustomSkipVar", <true>];
      <sleep> 1;
      <missionNamespace> <setVariable> ["MyCustomSkipVar", <nil>]; // so it can be reused later

### Additional Information

See also:
:   [Functions Library](Functions_Library "Functions Library")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_playVideo&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Dedmen](offline_stub "User:Dedmen") - [c](offline_stub "Special:Contributions/Dedmen")
:   Posted on Nov 11, 2019 - 18:31 (UTC)
:   Example ffmpeg command to encode a ogv video which can be played back.

    ffmpeg <->i input.mp4 <->c[:](a___b)v libtheora <->q[:](a___b)v 7 <->c[:](a___b)a libvorbis <->q[:](a___b)a 4 intro.ogv

    See [OGV File Format](OGV_File_Format "OGV File Format").

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_playVideo&oldid=351834>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 2: Operation Arrowhead version 1.56](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.56")
* [Arma 2: Operation Arrowhead: New Functions](offline_stub "Category:Arma 2: Operation Arrowhead: New Functions")
* [Arma 2: Operation Arrowhead: Functions](offline_stub "Category:Arma 2: Operation Arrowhead: Functions")
* [Take On Helicopters: Functions](offline_stub "Category:Take On Helicopters: Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: GUI](offline_stub "Category:Function Group: GUI")
* [Functions: Local Effect](offline_stub "Category:Functions: Local Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")