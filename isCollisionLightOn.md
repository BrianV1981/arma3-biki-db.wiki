From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.32") [1.32](offline_stub "Category:Introduced with Arma 3 version 1.32")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Returns [true](true "true") if vehicle collision lights are on otherwise [false](false "false").

Groups:
:   [Lights](offline_stub "Category:Command Group: Lights")

### Syntax

Syntax:
:   isCollisionLightOn vehicle

Parameters:
:   vehicle: [Object](Object "Object")

Return Value:
:   [Boolean](Boolean "Boolean")

### Examples

Example 1:
:   _collisionLightOn [=](a___b) isCollisionLightOn heli;

### Additional Information

See also:
:   [isEngineOn](isEngineOn "isEngineOn") [isLightOn](isLightOn "isLightOn") [setPilotLight](setPilotLight "setPilotLight") [setCollisionLight](setCollisionLight "setCollisionLight") [isIRLaserOn](isIRLaserOn "isIRLaserOn")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=isCollisionLightOn&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

:   Posted on 2015-04-06 - 08:25 (UTC)

[Killzone_Kid](offline_stub "User:Killzone Kid")
:   Bind Collision light action to UserAction 2

    [this](Magic_Variables#this_2) <addAction> ["", {
    [_this](Magic_Variables#this) <select> 1 <action> [
    ["CollisionLightOn", "CollisionLightOff"] <select> isCollisionLightOn ([_this](Magic_Variables#this) <select> 0),
    [_this](Magic_Variables#this) <select> 0
    ];
    }, "", -10, <false>, <true>, "User2", "_this == driver _target"];

Retrieved from "<https://community.bistudio.com/wiki?title=isCollisionLightOn&oldid=353090>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.32](offline_stub "Category:Introduced with Arma 3 version 1.32")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Lights](offline_stub "Category:Command Group: Lights")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")