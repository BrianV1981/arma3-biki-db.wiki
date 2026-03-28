From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.32") [1.32](offline_stub "Category:Introduced with Arma 3 version 1.32")

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Switches headlights of a vehicle on/off. Note that the vehicle has to be [local](Multiplayer_Scripting#Locality "Multiplayer Scripting"), for global variant use [Arma 3: Actions](Arma_3__Actions "Arma 3: Actions") "[LightOn](Arma_3_Actions#LightOn "Arma 3 Actions")"/"[LightOff](Arma_3_Actions#LightOff "Arma 3 Actions")"

Groups:
:   [Lights](offline_stub "Category:Command Group: Lights")

### Syntax

Syntax:
:   vehicle setPilotLight set

Parameters:
:   vehicle: [Object](Object "Object")
:   set: [Boolean](Boolean "Boolean")

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   car setPilotLight <true>;

### Additional Information

See also:
:   [isLightOn](isLightOn "isLightOn") [isCollisionLightOn](isCollisionLightOn "isCollisionLightOn") [setCollisionLight](setCollisionLight "setCollisionLight") [isIRLaserOn](isIRLaserOn "isIRLaserOn")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=setPilotLight&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

:   Posted on 2018-09-28 - 04:03 (UTC)

[HazJ](offline_stub "User:HazJ")
:   This command will not work when using [enableSimulation](enableSimulation "enableSimulation") FALSE before this command is executed. However collision lights still do using [setCollisionLight](setCollisionLight "setCollisionLight").

    // Workaround - Put in object init field
    [this](Magic_Variables#this_2) setPilotLight <true>;
    [this](Magic_Variables#this_2) <setCollisionLight> <true>;
    [[this](Magic_Variables#this_2)] <spawn> {
    <sleep> 0.001;
    ([_this](Magic_Variables#this) <select> 0) <enableSimulation> <false>;
    };

Retrieved from "<https://community.bistudio.com/wiki?title=setPilotLight&oldid=369321>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.32](offline_stub "Category:Introduced with Arma 3 version 1.32")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Lights](offline_stub "Category:Command Group: Lights")
* [Scripting Commands: Global Effect](offline_stub "Category:Scripting Commands: Global Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")