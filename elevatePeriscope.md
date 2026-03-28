From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.00") [2.00](offline_stub "Category:Introduced with Arma 3 version 2.00")

Hover & click on the images for description

### Description

Description:
:   Elevates periscope of a vehicle. Vehicles in Arma 3 which are compatible with this tech are Strider, remote laser designators, the robot arm on Eddie, etc.
    Please note that SDV submarine has a different periscope, which is just an animated selection and could be raised and lowered with [animate](animate "animate") command.

    ⓘ

    * a user can immediately override any elevation in progress by using assigned keyboard keys. To block user input see the *blockUserInput* parameter.
    * a [PeriscopeElevationChanged](Arma_3__Event_Handlers#PeriscopeElevationChanged "Arma 3: Event Handlers") entity event handler is also provided.

Groups:
:   [Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")[Animations](offline_stub "Category:Command Group: Animations")

### Syntax

Syntax:
:   vehicle elevatePeriscope [turret, elevation, speed, blockUserInput]

Parameters:
:   vehicle: [Object](Object "Object") - vehicle with periscope tech
:   turret: [Turret Path](Turret_Path "Turret Path") - turret on which periscope is located
:   elevation: [Number](Number "Number") - elevation range 0..1
:   speed: [Number](Number "Number") or [Boolean](Boolean "Boolean") - (Optional, default -1) config anim speed multiplier, 2 - twice as fast, 0.5 - twice as slow, etc. -1 - default config speed. If [true](true "true") is used as param, the change in elevation is almost instant
:   blockUserInput: [Boolean](Boolean "Boolean") - (Optional, default [false](false "false")) [true](true "true") to disable user ability to control periscope with keyboard. The change is persistent unless set to [false](false "false") again

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   _eddie elevatePeriscope [[0], 0.75, 0.1];

### Additional Information

See also:
:   [periscopeElevation](periscopeElevation "periscopeElevation") [animate](animate "animate") [PeriscopeElevationChanged Event Handler](Arma_3__Event_Handlers#PeriscopeElevationChanged "Arma 3: Event Handlers")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=elevatePeriscope&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=elevatePeriscope&oldid=377904>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 2.00](offline_stub "Category:Introduced with Arma 3 version 2.00")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")
* [Command Group: Animations](offline_stub "Category:Command Group: Animations")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")