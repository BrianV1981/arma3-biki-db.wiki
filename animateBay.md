From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.70") [1.70](offline_stub "Category:Introduced with Arma 3 version 1.70")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Forces animation of bay to given state, -1 for reset to engine handling, can cause weapon inoperative, because weapon is released when bay state == 1.

    ⓘ

    While there is no getter to read the animation phase of the given bay, the [animationPhase](animationPhase "animationPhase") command can be used with the individual bay door name from [animationNames](animationNames "animationNames") as a workaround (See [Example 3](#Example_3)).

Groups:
:   [Animations](offline_stub "Category:Command Group: Animations")[Vehicle Loadouts](offline_stub "Category:Command Group: Vehicle Loadouts")

### Syntax

Syntax:
:   vehicle animateBay [bay, animphase, instant]

Parameters:
:   vehicle: [Object](Object "Object")
:   bay: [Number](Number "Number") - bay index (index starts from 1 and different from pylon index)
:   animphase: [Number](Number "Number") - animation phase in range 0..1
:   instant: [Boolean](Boolean "Boolean") - (Optional, default [false](false "false")) animate immediately

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   <vehicle> <player> animateBay [1, 0.5];

Example 2:
:   <vehicle> <player> animateBay [1, 1, <true>];

Example 3:
:   Getter example, here for the UCAV Sentinel:

    ucav animateBay [1, 1];
    // can be checked with
    ucav <animationPhase> "weapons_bay_l_1";
    // or
    ucav <animationPhase> "weapons_bay_l_2";

### Additional Information

See also:
:   [Arma 3: Vehicle Loadouts](Arma_3__Vehicle_Loadouts "Arma 3: Vehicle Loadouts") [getCompatiblePylonMagazines](getCompatiblePylonMagazines "getCompatiblePylonMagazines") [getPylonMagazines](getPylonMagazines "getPylonMagazines") [setAmmoOnPylon](setAmmoOnPylon "setAmmoOnPylon") [ammoOnPylon](ammoOnPylon "ammoOnPylon") [animatePylon](animatePylon "animatePylon") [setPylonsPriority](setPylonsPriority "setPylonsPriority") [setPylonLoadout](setPylonLoadout "setPylonLoadout")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=animateBay&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=animateBay&oldid=347988>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.70](offline_stub "Category:Introduced with Arma 3 version 1.70")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Animations](offline_stub "Category:Command Group: Animations")
* [Command Group: Vehicle Loadouts](offline_stub "Category:Command Group: Vehicle Loadouts")
* [Scripting Commands: Local Effect](offline_stub "Category:Scripting Commands: Local Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")