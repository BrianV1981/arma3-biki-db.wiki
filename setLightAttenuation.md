From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Sets attenuation of light. Standard method of attenuation (1 / (constant + linear*dist + quadratic*dist*dist)).
    *start* param represents distance where the attenuation starts to take effects (dist = distance - start).

Groups:
:   [Lights](offline_stub "Category:Command Group: Lights")

### Syntax

Syntax:
:   light setLightAttenuation [start, constant, linear, quadratic, hardlimitstart, hardlimitend]

Parameters:
:   light: [Object](Object "Object")
:   start: [Number](Number "Number") - distance with 100% intensity, falloff starts here
:   constant: [Number](Number "Number") - constant attenuation coef
:   linear: [Number](Number "Number") - linear attenuation coef
:   quadratic: [Number](Number "Number") - quadratic attenuation coef
:   hardlimitstart: [Number](Number "Number") - (Optional) max distance hard limit start (start of fading of intensity to 0) in m
:   hardlimitend: [Number](Number "Number") - (Optional) max distance hard limit end (end of fading of intensity to 0) in m

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   myLight setLightAttenuation [2, 4, 4, 0, 9, 10];

### Additional Information

See also:
:   [setLightAmbient](setLightAmbient "setLightAmbient") [setLightColor](setLightColor "setLightColor") [lightAttachObject](lightAttachObject "lightAttachObject") [lightDetachObject](lightDetachObject "lightDetachObject") [setLightBrightness](setLightBrightness "setLightBrightness") [setLightIntensity](setLightIntensity "setLightIntensity") [setLightUseFlare](setLightUseFlare "setLightUseFlare") [setLightFlareSize](setLightFlareSize "setLightFlareSize") [setLightFlareMaxDistance](setLightFlareMaxDistance "setLightFlareMaxDistance") [setLightDayLight](setLightDayLight "setLightDayLight")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=setLightAttenuation&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[ffur2007slx2_5](offline_stub "User:Ffur2007slx2 5") - [c](offline_stub "Special:Contributions/ffur2007slx2 5")
:   Posted on Mar 25, 2014 - 12:31 (UTC)
:   (A3 1.14) setLightAttenuation array will present fallowing visual effects:  
      
    [start(SCALAR), constant(SCALAR), linear (SCALAR), quadratic(SCALAR)]  
      
    **start(SCALAR)** – Number can be unlimited, this parameter determines the range that the light source takes effect. Terrain environmental color will be bathed by [setLightAmbient](setLightAmbient "setLightAmbient") within the range and its covered objects will reflect the color by [setLightColor](setLightColor "setLightColor").  
      
    **constant(SCALAR)** – Support signed number, this parameter determines the brightness proportion of the light source, higher the number is, less the brightness will be, vice versa. Any minus value passed will be treated as 0 (100% brightness). In other words, this parameter is related with [setLightBrightness](setLightBrightness "setLightBrightness") and [setLightIntensity](setLightIntensity "setLightIntensity").  
      
    **linear (SCALAR)** – Support signed number, effective range is from 0 ~ 100 (passed minus value will be treated as 0), this parameter determines the concentration of the light source, higher the number is, more will the light concentrate, vice versa. In other words, this parameter will turn the source into spotlight and sharpens its light circle border.  
    Please pay attention to a special value: **4.31918e-005**  
    e.g.  

    // This value will make the light source reach an ultra high effect range. Any initial param set before will be discarded and overwritten.
    _light setLightAttenuation [2, 4, 4.31918e-005, 0];

      
    **quadratic(SCALAR)** – Support signed number (range unlimited, passed minus number will be treated as 0), this parameter determines the range that the light source is visible and its visual presentation looks similar to linear. 0 means the maximum visible range. In further explanation, a less bright source can’t be seen out of the range on the land but still visible on the sea, and a bright enough source won’t be effected by the passed range who is still visible out of the range.  
    Please pay attention to a special value: **4.31918e-005**  
    e.g.  

    // This value will make the light source reach an ultra high effect range. Any initial param set before will be discarded and overwritten.
    _light setLightAttenuation [6, 0, 0, 4.31918e-005];

Retrieved from "<https://community.bistudio.com/wiki?title=setLightAttenuation&oldid=369342>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Lights](offline_stub "Category:Command Group: Lights")
* [Scripting Commands: Local Effect](offline_stub "Category:Scripting Commands: Local Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")