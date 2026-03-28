From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Sets custom camera aperture when HDR is enabled. Provided values should be set such as *minimum* &lte; *standard* &lte; *maximum*.

    ⓘ

    * This command has to be executed after mission start: be sure to use e.g <sleep> 0.1; for it to take effect.
    * If HDR is enabled (it is by default), when [setAperture](setAperture "setAperture") value is used it also forces setApertureNew to the following values: [value, value, value, 1]. Execute setApertureNew *after* [setAperture](setAperture "setAperture") to override this default mechanic.

Groups:
:   [Camera Control](offline_stub "Category:Command Group: Camera Control")[Lights](offline_stub "Category:Command Group: Lights")

### Syntax

Syntax:
:   setApertureNew [minimum, standard, maximum, luminance]

Parameters:
:   minimum: [Number](Number "Number") - minimum aperture
:   standard: [Number](Number "Number") - standard aperture
:   maximum: [Number](Number "Number") - maximum aperture
:   luminance: [Number](Number "Number") - standard luminance

Return Value:
:   [Nothing](Nothing "Nothing")

### Alternative Syntax

Syntax:
:   setApertureNew [reset]

Parameters:
:   reset: [Number](Number "Number") - reset to default with -1

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   setApertureNew [0.1, 0.2, 0.3, 1];
    setApertureNew [-1]; // reset to default

Example 2:
:   Simulate eye adjustment at night:

    <setDate> [2016, 8, 10, 4, 0];
    setApertureNew [2, 8, 14, 0.9];

Example 3:
:   Narrower range for a subtler effect:

    <setDate> [2016, 8, 10, 4, 0];
    setApertureNew [2, 5, 9, 0.8];

### Additional Information

See also:
:   [setAperture](setAperture "setAperture") [apertureParams](apertureParams "apertureParams")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=setApertureNew&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Tofof](offline_stub "User:Tofof (page does not exist)") - [c](offline_stub "Special:Contributions/Tofof")
:   Posted on Oct 30, 2016 - 04:54 (UTC)
:   Some notes on [Example 2](#Example_2) - try it outdoors on a piece of ground with high contrasting areas. I suggest the end of a runway, standing among the white painted triangles.  
      
    Look up about 60 degrees above the horizon and toggle between setApertureNew [2, 8, 14, .9]; and the default setting of setAperture -1;. There should be little change -- at least on the date in the example.  
      
    Reset again to setApertureNew [2, 8, 14, .9]; and then pan slowly down until you're basically looking at your feet. The less sky (the main outdoor light source) you see, the 'wider' (toward the 'min' number) the aperture will become. Looking at the ground on a runway, for example, you should be able to easily distinguish the painted white triangles from the unpainted pavement. Again, toggle back to the default aperture. The view should get much darker.  
      
    This setting allows for some natural adjustment based on the amount of visible light in the scene, and is highly encouraged over the default fixed aperature for night missions. When you're standing in the beam of a lighthouse, for example (try near the 'Spartan' on Stratis), you will be basically unable to see anything not illuminated by the beam. Once the beam passes and your vision returns to normal, your immediate surroundings will be dimmer, of course, but you'll be able to see further out.

Retrieved from "<https://community.bistudio.com/wiki?title=setApertureNew&oldid=376403>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Camera Control](offline_stub "Category:Command Group: Camera Control")
* [Command Group: Lights](offline_stub "Category:Command Group: Lights")
* [Scripting Commands: Local Effect](offline_stub "Category:Scripting Commands: Local Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")