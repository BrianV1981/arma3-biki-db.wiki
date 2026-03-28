From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.54") [1.54](offline_stub "Category:Introduced with Arma 3 version 1.54")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Sets a coefficient for animation speed (0.5 will play animations half the speed, 2 twice the speed).  
    Doesn't affect upper body animations (reloading, etc.)

Groups:
:   [Animations](offline_stub "Category:Command Group: Animations")[Stamina System](offline_stub "Category:Command Group: Stamina System")

### Syntax

Syntax:
:   unit setAnimSpeedCoef coef

Parameters:
:   unit: [Object](Object "Object")
:   coef: [Number](Number "Number")

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   <player> setAnimSpeedCoef 0.75;

### Additional Information

See also:
:   [Arma 3: Stamina](Arma_3__Stamina "Arma 3: Stamina") [getAnimSpeedCoef](getAnimSpeedCoef "getAnimSpeedCoef") [setAccTime](setAccTime "setAccTime")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=setAnimSpeedCoef&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

:   Posted on 2016-11-14 - 03:30

[Demellion](offline_stub "User:Demellion")
:   Increasing animation speed of a unit also increases its run/walk speed (thanks to [Killzone_Kid](offline_stub "User:Killzone Kid"))

:   Posted on 2016-11-27 - 02:02

[Demellion](offline_stub "User:Demellion")
:   Setting negative values with this makes animations act in reverse or make you stuck sliding in unknown directions.
:   Posted on 2018-11-07 - 08:39 (UTC)

[DrSova](offline_stub "User:DrSova")
:   Didn't work on animals (A3 1.84.144923)

:   Posted on 2019-11-14 - 14:09 (UTC)

[nomisum](offline_stub "User:Nomisum")
:   Must be executed on all clients to work properly in MP (otherwise only movement speed is adjusted, not animation itself)

[Waffle SS.](offline_stub "User:Waffle SS.") - [c](offline_stub "Special:Contributions/Waffle SS.")
:   Posted on Oct 30, 2021 - 19:41 (UTC)
:   For animation speed to control unit speed, this must be executed on the local client.
    Non-local clients can set a speed less than the local client's.
    Non-local clients using an animation speed greater than the local client's may result in the animation freezing.

Retrieved from "<https://community.bistudio.com/wiki?title=setAnimSpeedCoef&oldid=353131>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.54](offline_stub "Category:Introduced with Arma 3 version 1.54")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Animations](offline_stub "Category:Command Group: Animations")
* [Command Group: Stamina System](offline_stub "Category:Command Group: Stamina System")
* [Scripting Commands: Local Effect](offline_stub "Category:Scripting Commands: Local Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")