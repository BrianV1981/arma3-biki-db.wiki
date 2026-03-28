From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.42") [1.42](offline_stub "Category:Introduced with Arma 3 version 1.42")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Returns true if weapon is currently deployed.

Groups:
:   [Weapons](offline_stub "Category:Command Group: Weapons")

### Syntax

Syntax:
:   isWeaponDeployed unit

Parameters:
:   unit: [Object](Object "Object")

Return Value:
:   [Boolean](Boolean "Boolean")

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.06") [2.06](offline_stub "Category:Introduced with Arma 3 version 2.06")

### Alternative Syntax

Syntax:
:   isWeaponDeployed [unit, onGround]

Parameters:
:   unit: [Object](Object "Object")
:   onGround: [Boolean](Boolean "Boolean") - (Optional) [true](true "true") to check if deployed on ground, [false](false "false") to check if deployed on object. Omitted - same as main syntax.

Return Value:
:   [Boolean](Boolean "Boolean")

### Examples

Example 1:
:   _dep [=](a___b) isWeaponDeployed <player>;

Example 2:
:   _depOnObj [=](a___b) isWeaponDeployed [<player>, <false>];

### Additional Information

See also:
:   [isWeaponRested](isWeaponRested "isWeaponRested") [canDeployWeapon](canDeployWeapon "canDeployWeapon")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=isWeaponDeployed&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[AgentRev](offline_stub "User:AgentRev") - [c](offline_stub "Special:Contributions/AgentRev")
:   Posted on Jul 01, 2015 - 16:44 (UTC)
:   You can force a unit out of bipod or resting with:

    _unit <playMove> "";

[Beno 83au](offline_stub "User:Beno 83au") - [c](offline_stub "Special:Contributions/Beno 83au")
:   Posted on Mar 04, 2017 - 03:58 (UTC)
:   [playMove](playMove "playMove"), as well as [switchMove](switchMove "switchMove"), appears to not work when forcing a player out of being deployed. A more reliable method is:

    _player <setPos> (_player <modelToWorld> [0,0,0]);

Retrieved from "<https://community.bistudio.com/wiki?title=isWeaponDeployed&oldid=321095>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.42](offline_stub "Category:Introduced with Arma 3 version 1.42")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Weapons](offline_stub "Category:Command Group: Weapons")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")