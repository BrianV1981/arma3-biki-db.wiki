From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.18") [2.18](offline_stub "Category:Introduced with Arma 3 version 2.18")

Hover & click on the images for description

### Description

Description:
:   Return a list of all existing cameras.

Groups:
:   [Camera Control](offline_stub "Category:Command Group: Camera Control")

### Syntax

Syntax:
:   allCameras

Return Value:
:   [Array](Array "Array") of [Arrays](Array "Array") with [camera, r2tInfos, isPrimary, effectName, viewMode, TIindex]

    * camera: [Object](Object "Object") - the camera itself (see [camCreate](camCreate "camCreate"))
    * r2tInfos: [Array](Array "Array") of [Arrays](Array "Array") with [r2tName, r2tEffectName, ppEffectType, TIindex]
      + r2tName: [String](String "String") - the camera's RTT name (see [cameraEffect](cameraEffect "cameraEffect"))
      + r2tEffectName: [String](String "String") - see [cameraEffect](cameraEffect "cameraEffect") for possible values
      + ppEffectType: [String](String "String") - one of Normal, NightVision, Thermal, Colors, Mirror, ChromAber or FilmGrain
      + TIIndex: [Number](Number "Number") - see [setCamUseTI](setCamUseTI "setCamUseTI") for possible values
    * isPrimary: [Boolean](Boolean "Boolean") - whether or not this camera is the current main one
    * effectName: [String](String "String") - (Optional, only available if *isPrimary* is [true](true "true")) see [cameraEffect](cameraEffect "cameraEffect") for possible values
    * viewMode: [Number](Number "Number") - (Optional, only available if *isPrimary* is [true](true "true")) 0 = normal, 1 = NVG, 2 = TI, 3 = NVG + TI
    * TIIndex: [Number](Number "Number") - (Optional, only available if *isPrimary* is [true](true "true")) see [setCamUseTI](setCamUseTI "setCamUseTI") for possible values

### Examples

Example 1:
:   {
    <params> ["_camera", "_r2tInfos", "_isPrimary", "_ppEffectName", "_viewMode", "_TIindex"];
    {
    <params>["_r2tName", "_ppEffectName", "_ppEffectType", "_TIindex"];
    } <forEach> _r2tInfos;
    } <forEach> allCameras;

Example 2:
:   <private> _allCamerasInfo [=](a___b) allCameras;
    {
    <params> ["_camera", "", "_isPrimary"];
    <if> ([!](__a)_isPrimary) <then> { <camDestroy> _camera };
    } <forEach> _allCamerasInfo;

### Additional Information

See also:
:   [camCreate](camCreate "camCreate") [camDestroy](camDestroy "camDestroy")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=allCameras&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=allCameras&oldid=376999>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 2.18](offline_stub "Category:Introduced with Arma 3 version 2.18")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Camera Control](offline_stub "Category:Command Group: Camera Control")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")