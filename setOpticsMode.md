From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.10") [2.10](offline_stub "Category:Introduced with Arma 3 version 2.10")

Hover & click on the images for description

### Description

Description:
:   Sets the optic mode of the current weapon to the given class name or the index.

Groups:
:   [Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")

### Syntax

Syntax:
:   unit setOpticsMode mode

Parameters:
:   unit: [Object](Object "Object")
:   mode: [String](String "String"), [Number](Number "Number") or [Array](Array "Array"):

    * [String](String "String") - class name defined in the optic's OpticsModes config class
    * [Number](Number "Number") - 0-based index of the optic mode with 0 being the default optic mode
    * [Array](Array "Array") with [slotIndex, opticsModeIndexOrClassName]
      + slotIndex: [Number](Number "Number"), can be one of:
        - 0 - Current weapon
        - 1 - Primary weapon
        - 2 - Secondary weapon
        - 3 - Handgun
      + opticsModeIndexOrClassName: [String](String "String") or [Number](Number "Number") as above

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   <player> setOpticsMode "Hamr2Scope"; // Default optic mode for optic_Hamr

Example 2:
:   <player> setOpticsMode 0;

Example 3:
:   <player> setOpticsMode [1, 0]; // reset the optics mode of the player's primary weapon to the default

### Additional Information

See also:
:   [getOpticsMode](getOpticsMode "getOpticsMode")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=setOpticsMode&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=setOpticsMode&oldid=377651>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 2.10](offline_stub "Category:Introduced with Arma 3 version 2.10")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")