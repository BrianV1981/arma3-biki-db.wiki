From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.92") [1.92](offline_stub "Category:Introduced with Arma 3 version 1.92")

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Triggers a munition such as shells, bullets, missiles, rockets, mines and bombs (*shotSubmunition/shotShell/shotBullet/shotMissile/shotRocket*) as if it did hit.
    If ammo uses submunition, then creation of submunition will be triggered. Since Arma 3 v 2.22 it is possible to manipulate mine timer, cook grenades and alter missile trigger distance.

Groups:
:   [Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")

### Syntax

Syntax:
:   triggerAmmo munition

Parameters:
:   munition: [Object](Object "Object")

Return Value:
:   [Nothing](Nothing "Nothing")

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.22") [2.22](offline_stub "Category:Introduced with Arma 3 version 2.22")

### Alternative Syntax

Syntax:
:   triggerAmmo [munition, timeLeft, distanceLeft]

Parameters:
:   munition: [Object](Object "Object") - ammo. If 'timeLeft' and 'distanceLeft' are not provided, the action is identical to the main syntax.
:   timeLeft: [Number](Number "Number") - (Optional) 'timeToExplosion' (see [getShotInfo](getShotInfo "getShotInfo")). Can only be set to <= relevant config value. Default: -1 - ignore.
:   distanceLeft: [Number](Number "Number") - (Optional) 'fuseDistanceLeft' (see [getShotInfo](getShotInfo "getShotInfo")). Can only be set to <= relevant config value. Default: -1 - ignore.

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   triggerAmmo bomb1;

Example 2:
:   <player> <addEventHandler> ["FiredMan", {triggerAmmo [[_this](Magic_Variables#this) <select> 6, 1]}]; // explodes handgrenade or sets smoke on smokegrenade 1 sec after the throw.

### Additional Information

See also:
:   [getShotParents](getShotParents "getShotParents") ["Fired" Event Handler](Arma_3__Event_Handlers#Fired "Arma 3: Event Handlers")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=triggerAmmo&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=triggerAmmo&oldid=377211>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.92](offline_stub "Category:Introduced with Arma 3 version 1.92")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")