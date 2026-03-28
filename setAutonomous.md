From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.16") [1.16](offline_stub "Category:Introduced with Arma 3 version 1.16")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Sets UAV autonomous mode.

Groups:
:   [Remote Control](offline_stub "Category:Command Group: Remote Control")

### Syntax

Syntax:
:   uav setAutonomous bool

Parameters:
:   uav: [Object](Object "Object")
:   bool: [Boolean](Boolean "Boolean")

Return Value:
:   [Boolean](Boolean "Boolean") - whether the operation was successful. Returns [false](false "false") when the object is not a uav.

### Examples

Example 1:
:   uav setAutonomous <true>;

### Additional Information

See also:
:   [isAutonomous](isAutonomous "isAutonomous") [disableAI](disableAI "disableAI") [enableAI](enableAI "enableAI") [checkAIFeature](checkAIFeature "checkAIFeature")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=setAutonomous&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Sa-Matra](offline_stub "User:Sa-Matra") - [c](offline_stub "Special:Contributions/Sa-Matra")
:   Posted on Apr 30, 2023 - 04:00 (UTC)
:   This command effectively does [disableAI](disableAI "disableAI") on this list of features: ["ANIM","AUTOTARGET","CHECKVISIBLE","FSM","MOVE","PATH","TARGET","WEAPONAIM"], the effect is local, just like [disableAI](disableAI "disableAI"). If at least one of these AI features is disabled, then "Autonomous" checkbox in UAV Terminal will be turned off, [isAutonomous](isAutonomous "isAutonomous") will return false, you won't be able to give it waypoints, despite UAV still being mostly autonomous.

Retrieved from "<https://community.bistudio.com/wiki?title=setAutonomous&oldid=364993>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.16](offline_stub "Category:Introduced with Arma 3 version 1.16")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Remote Control](offline_stub "Category:Command Group: Remote Control")
* [Scripting Commands: Local Effect](offline_stub "Category:Scripting Commands: Local Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")