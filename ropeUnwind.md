From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.34") [1.34](offline_stub "Category:Introduced with Arma 3 version 1.34")

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Increases or decreases the rope length by the given amount. Use relative parameter for changing rope length +/- from current length.

    ⓘ

    Rope length can be in range 0.5..100 metres.

Groups:
:   [Ropes and Sling Loading](offline_stub "Category:Command Group: Ropes and Sling Loading")

### Syntax

Syntax:
:   ropeUnwind [rope, speed, length, relative]

Parameters:
:   rope: [Object](Object "Object") - rope object
:   speed: [Number](Number "Number") - animation speed in m/s with which to lengthen or shorten the rope, in range 0.01..20
:   length: [Number](Number "Number") - the amount of length change in meters, in range: 0.1..100
:   relative: [Boolean](Boolean "Boolean") - (Optional) [true](true "true") will add or subtract given length from current rope length, [false](false "false") will resize the rope to the given length

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   ropeUnwind [<ropes> heli1 <select> 0, 3, 10]; // set rope length to 10m at 3m/s

Example 2:
:   ropeUnwind [<ropes> heli1 <select> 0, 3, -5, <true>]; // decrease rope length by 5m at 3m/s

### Additional Information

See also:
:   [ropes](ropes "ropes") [canSlingLoad](canSlingLoad "canSlingLoad") [enableRopeAttach](enableRopeAttach "enableRopeAttach") [getSlingLoad](getSlingLoad "getSlingLoad") [ropeAttachedObjects](ropeAttachedObjects "ropeAttachedObjects") [ropeAttachTo](ropeAttachTo "ropeAttachTo") [ropeDestroy](ropeDestroy "ropeDestroy") [ropeLength](ropeLength "ropeLength") [ropeUnwound](ropeUnwound "ropeUnwound") [ropeAttachedTo](ropeAttachedTo "ropeAttachedTo") [ropeCreate](ropeCreate "ropeCreate") [ropeDetach](ropeDetach "ropeDetach") [ropeAttachEnabled](ropeAttachEnabled "ropeAttachEnabled") [ropeCut](ropeCut "ropeCut") [ropeEndPosition](ropeEndPosition "ropeEndPosition") [setSlingLoad](setSlingLoad "setSlingLoad") [slingLoadAssistantShown](slingLoadAssistantShown "slingLoadAssistantShown")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=ropeUnwind&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Tajin](offline_stub "User:Tajin") - [c](offline_stub "Special:Contributions/Tajin")
:   Posted on Nov 08, 2014 - 15:28 (UTC)
:   Unwinding speed is not linear but instead automatically accelerates at the beginning and slows down at the end.  
    The speed also only seems to have no effect when pulling the rope in. (unless the end of the rope is not attached to anything)  
    High unwinding speeds (over ~250) can cause your cargo to get stuck in midair.

Retrieved from "<https://community.bistudio.com/wiki?title=ropeUnwind&oldid=363666>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.34](offline_stub "Category:Introduced with Arma 3 version 1.34")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Ropes and Sling Loading](offline_stub "Category:Command Group: Ropes and Sling Loading")
* [Scripting Commands: Global Effect](offline_stub "Category:Scripting Commands: Global Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")