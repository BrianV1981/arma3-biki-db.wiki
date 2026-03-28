From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Orders an artillery unit to fire a burst on the given position (silently).

Problems:
:   The unit will fire a burst even if the **rounds** parameter is 0 or a negative number.

Groups:
:   [Artillery](offline_stub "Category:Command Group: Artillery")

### Syntax

Syntax:
:   unit doArtilleryFire [position, type, rounds]

Parameters:
:   unit: [Object](Object "Object")
:   position: [PositionAGL](Position#PositionAGL "Position")
:   type: [String](String "String") - magazine class name from [CfgMagazines](Arma_3__CfgMagazines "Arma 3: CfgMagazines") (case sensitive).
:   rounds: [Number](Number "Number")

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   Mortar doArtilleryFire [[3000, 120, 1000], "8Rnd_82mm_Mo_shells", 3];

### Additional Information

See also:
:   [commandArtilleryFire](commandArtilleryFire "commandArtilleryFire") [getArtilleryAmmo](getArtilleryAmmo "getArtilleryAmmo") [getArtilleryETA](getArtilleryETA "getArtilleryETA") [enableEngineArtillery](enableEngineArtillery "enableEngineArtillery") [getArtilleryComputerSettings](getArtilleryComputerSettings "getArtilleryComputerSettings") [shownArtilleryComputer](shownArtilleryComputer "shownArtilleryComputer") [inRangeOfArtillery](inRangeOfArtillery "inRangeOfArtillery") [fire](fire "fire") [doFire](doFire "doFire") [commandFire](commandFire "commandFire") [canFire](canFire "canFire") [fireAtTarget](fireAtTarget "fireAtTarget") [forceWeaponFire](forceWeaponFire "forceWeaponFire") [commandSuppressiveFire](commandSuppressiveFire "commandSuppressiveFire") [doSuppressiveFire](doSuppressiveFire "doSuppressiveFire") [isManualFire](isManualFire "isManualFire")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=doArtilleryFire&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[ansin11](offline_stub "User:Ansin11") - [c](offline_stub "Special:Contributions/ansin11")
:   Posted on Apr 18, 2020 - 14:26 (UTC)
:   [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.98") [1.98](offline_stub "Category:Introduced with Arma 3 version 1.98")

    This command can not fire bursts consisting of more rounds than the given magazine type holds, even if there are several magazines of the same type available. The fire mission issued by this command ends once the artillery unit has to reload.  
      
    **Example:**
      
    The Mk6 Mortar comes with four "8Rnd_82mm_Mo_shells" magazines, giving it a total of 32 HE shells. However, _mortar doArtilleryFire [_somePos, "8Rnd_82mm_Mo_shells", 10]; will only fire 8 rounds instead of 10.  
      
    Similarly, ...

    _mortar doArtilleryFire [_somePos, "8Rnd_82mm_Mo_shells", 7]; // First burst
    <sleep> 20; // Wait until first burst has been fired
    _mortar doArtilleryFire [_somePos, "8Rnd_82mm_Mo_shells", 2]; // Second burst

    ... will only fire 8 rounds total instead of 9; the second round of the second burst is never fired because the artillery unit has to reload after the first round of the second burst.

[Leopard20](offline_stub "User:Leopard20") - [c](offline_stub "Special:Contributions/Leopard20")
:   Posted on Aug 25, 2022 - 21:05 (UTC)
:   After using this command, use [unitReady](unitReady "unitReady") to see if the unit is done firing all rounds:

    _mortar doArtilleryFire [[3000, 120, 1000], "8Rnd_82mm_Mo_shells", 3];
    <waitUntil> {<sleep> 1; <unitReady> _mortar}; // Note: make sure you run this in scheduled environment
    _mortar <sideChat> "Rounds fired!";

Retrieved from "<https://community.bistudio.com/wiki?title=doArtilleryFire&oldid=377401>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Artillery](offline_stub "Category:Command Group: Artillery")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")