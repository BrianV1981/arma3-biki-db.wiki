From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.18") [2.18](offline_stub "Category:Introduced with Arma 3 version 2.18")

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Synchronises hitpoints values and total damage across current network clients as well as JIP.
    Possible uses after executing script commands such as [setHit](setHit "setHit"), [setHitIndex](setHitIndex "setHitIndex"), [setHitPointDamage](setHitPointDamage "setHitPointDamage") or in conjunction with [HandleDamage](Arma_3__Event_Handlers#HandleDamage "Arma 3: Event Handlers") event handler (see [Example 2](#Example_2)).

Multiplayer:
:   Static buildings synchronisation should be executed on the [server](isServer "isServer") as the server is the authority in building damage and you would want every client in MP to have the same level of damage as the server has.

Groups:
:   [Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")

### Syntax

Syntax:
:   forceHitPointsDamageSync entity

Parameters:
:   entity: [Object](Object "Object") - entity

Return Value:
:   [Boolean](Boolean "Boolean") - [true](true "true") if sync was attempted

### Examples

Example 1:
:   forceHitPointsDamageSync house1;

Example 2:
:   house1 <addEventHandler> ["HandleDamage",
    {
    <if> (<isServer> [&&](a____b) { [_this](Magic_Variables#this) <select> 9 [==](a____b) 2 }) <then> { ([_this](Magic_Variables#this) <select> 0) <spawn> { forceHitPointsDamageSync [_this](Magic_Variables#this); } };
    <if> ([_this](Magic_Variables#this) <select> 7 <find> "glass" [>=](a_greater__b) 0) <then> { [_this](Magic_Variables#this) <select> 2 } <else> { 0 };
    }];

### Additional Information

See also:
:   [getHit](getHit "getHit") [getHitPointDamage](getHitPointDamage "getHitPointDamage") [setHitPointDamage](setHitPointDamage "setHitPointDamage") [damage](damage "damage") [setDamage](setDamage "setDamage") [setFuel](setFuel "setFuel") [setAmmo](setAmmo "setAmmo") [getHitIndex](getHitIndex "getHitIndex") [setHitIndex](setHitIndex "setHitIndex")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=forceHitPointsDamageSync&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=forceHitPointsDamageSync&oldid=370215>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 2.18](offline_stub "Category:Introduced with Arma 3 version 2.18")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")
* [Scripting Commands: Global Effect](offline_stub "Category:Scripting Commands: Global Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")