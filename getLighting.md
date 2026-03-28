From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.00") [2.00](offline_stub "Category:Introduced with Arma 3 version 2.00")

Hover & click on the images for description

### Description

Description:
:   Gets general environment's light settings.

Groups:
:   [Lights](offline_stub "Category:Command Group: Lights")

### Syntax

Syntax:
:   getLighting

Return Value:
:   [Array](Array "Array") with [ambientLightColor, ambientLightBrightness, lightDirection, starsVisibility]

    * ambientLightColor: [Color (RGB)](Color "Color")
    * ambientLightBrightness: [Number](Number "Number")
    * lightDirection: [Vector3D](Vector3D "Vector3D")
    * starsVisibility: [Number](Number "Number")

### Examples

Example 1:
:   getLighting; // returns [[0.646753,0.781818,1],28526.2,[-0.0167152,0.211598,-0.977214],0]

Example 2:
:   getLighting <params> ["_ambientLightColour", "_ambientLightBrightness", "_lightDirection", "_starsVisibility"];

### Additional Information

See also:
:   [getLightingAt](getLightingAt "getLightingAt") [moonPhase](moonPhase "moonPhase") [Light Source Tutorial](Light_Source_Tutorial "Light Source Tutorial")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=getLighting&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[POLPOX](offline_stub "User:POLPOX") - [c](offline_stub "Special:Contributions/POLPOX")
:   Posted on Sep 18, 2023 - 13:20 (UTC)
:   Possible to check if a position is in a shadow.

    [<player>,"VIEW"] <checkVisibility> [<eyePos> <player>,<eyePos> <player> <vectorDiff> ((getLighting[#](a_hash_b)2) <vectorMultiply> 200)]

Retrieved from "<https://community.bistudio.com/wiki?title=getLighting&oldid=377678>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 2.00](offline_stub "Category:Introduced with Arma 3 version 2.00")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Lights](offline_stub "Category:Command Group: Lights")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")