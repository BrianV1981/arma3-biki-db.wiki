From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.12") [2.12](offline_stub "Category:Introduced with Arma 3 version 2.12")

Hover & click on the images for description

### Description

Description:
:   Obtain the current system's video settings.

Groups:
:   [System](offline_stub "Category:Command Group: System")

### Syntax

Syntax:
:   getVideoOptions

Return Value:
:   [HashMap](HashMap "HashMap") - all video settings, the key is always a [String](String "String"), the value can be a [String](String "String"), [Number](Number "Number"), [Boolean](Boolean "Boolean") or [Array](Array "Array") (see [Example 1](#Example_1)).

    ⚠

    vramInfo and monitorResolution keys presence is not guaranteed.

### Examples

Example 1:
:   <private> _videoOptions [=](a___b) getVideoOptions;
    /*
    [
    ["aspectRatioName", "Auto (Stretch)"],
    ["brightness", 1.1],
    ["cloudQualityName", "VeryHigh"],
    ["displayModeName", "FullScreenWindow"],
    ["dynLightsCount", 32],
    ["dynLightsQualityName", "VeryHigh"],
    ["gamma", 1],
    ["guiScale", 0.7],
    ["guiScaleName", "Normal"],
    ["hdrQuality", 16],
    ["hdrQualityName", "Normal"],
    ["monitorResolution", [0, 0, 2304, 1440]], // presence not guaranteed [x, y, width, height]
    ["objectVisibility", 6000],
    ["objQualityName", "VeryHigh"],
    ["overallPresetName", "Custom"],
    ["overallVisibility", 8000],
    ["overrideHazeQuality", -1],
    ["particleQualityName", "High"],
    ["pipQuality", 2048],
    ["pipQualityName", "VeryHigh"],
    ["pipVisibility", 3000],
    ["ppBloom", 1],
    ["ppBrightness", 1],
    ["ppCausticsQualityName","Enabled"], // fixed in 2.18
    ["anisotropicFiltering","VeryHigh"], // fixed in 2.18
    ["atocQuality","All"], // fixed in 2.18
    ["ppColorPresetName", "Custom"],
    ["ppContrast", 1],
    ["ppDOF", 1],
    ["ppFSAA", 1],
    ["ppHazeQualityName", "Standard"],
    ["ppPPAAQualityName", "CMAANormal"],
    ["ppRadialBlur", 1],
    ["ppRotationBlur", 1],
    ["ppSaturation", 1.25],
    ["ppSharpenFilter", 0.75],
    ["ppSSAOQualityName", ""],
    ["refreshRate", 60],
    ["samplingPercentage", 100],
    ["shadowQualityName", "VeryHigh"],
    ["shadowVisibility", 200],
    ["terrainQuality", 3.125],
    ["terrainQualityName", "VeryHigh"],
    ["texQualityName", "VeryHigh"],
    ["vramInfo", ["5.9 GiB", "16 GiB", "0 B", "978 MiB", "5.6 GiB"]], // presence not guaranteed [installedVram, sharedVram, systemVram(, used, max)]
    ["vsync", true],
    ["waterReflectionQualityName", "High"]
    ]
    */

### Additional Information

See also:
:   [getResolution](getResolution "getResolution") [getAudioOptionVolumes](getAudioOptionVolumes "getAudioOptionVolumes") [getSubtitleOptions](getSubtitleOptions "getSubtitleOptions") [getMissionOptions](getMissionOptions "getMissionOptions")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=getVideoOptions&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=getVideoOptions&oldid=376476>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 2.12](offline_stub "Category:Introduced with Arma 3 version 2.12")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: System](offline_stub "Category:Command Group: System")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")