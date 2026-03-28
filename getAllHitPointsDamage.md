From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.50") [1.50](offline_stub "Category:Introduced with Arma 3 version 1.50")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Get provided object's hit points damage.

Groups:
:   [Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")

### Syntax

Syntax:
:   getAllHitPointsDamage entity

Parameters:
:   entity: [Object](Object "Object") - object to be queried

Return Value:
:   [Array](Array "Array") - [] if entity is null or has no shape, otherwise [hitpointNames, selectionNames, damageValues]:

    * hitpointNames: [Array](Array "Array") of [Strings](String "String")
    * selectionNames: [Array](Array "Array") of [Strings](String "String")
    * damageValues: [Array](Array "Array") of [Numbers](Number "Number") in range 0..1 - where 0 = no damage, 1 = full damage

    All values in all arrays are ordered accordingly to hit part index for convenience and for use in [setHitIndex](setHitIndex "setHitIndex") and [getHitIndex](getHitIndex "getHitIndex").

### Examples

Example 1:
:   <hint> <str> getAllHitPointsDamage <player>;
    /*
    [
    ["hitface","hitneck","hithead","hitpelvis","hitabdomen","hitdiaphragm","hitchest","hitbody","hitarms","hithands","hitlegs","incapacitated"],
    ["face_hub","neck","head","pelvis","spine1","spine2","spine3","body","arms","hands","legs","body"],
    [0,0,0,0,0,0,0,0,0,0,0,0]
    ]
    */

Example 2:
:   <hint> <str> getAllHitPointsDamage <vehicle> <player>;
    /*
    [
    ["hithull","hitengine","hitengine2","hitavionics","hitfuel","hitfuel2","hitglass1","hitlaileron","hitraileron","hitlcrudder","hitrrudder","hitlcelevator","hitrelevator","#gear_f_lights"],
    ["hithull","hitengine","hitengine2","hitavionics","hitfuel","hitfuel2","hitglass1","hitlaileron","hitraileron","hitlcrudder","hitrrudder","hitlcelevator","hitrelevator"," "],
    [0,0,0,0,0,0,0,0,0,0,0,0,0,0]
    ]
    */

### Additional Information

See also:
:   [setHitPointDamage](setHitPointDamage "setHitPointDamage") [getHitPointDamage](getHitPointDamage "getHitPointDamage") [setHitIndex](setHitIndex "setHitIndex") [getHitIndex](getHitIndex "getHitIndex") [setHit](setHit "setHit") [getHit](getHit "getHit") [setDamage](setDamage "setDamage") [damage](damage "damage")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=getAllHitPointsDamage&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=getAllHitPointsDamage&oldid=376957>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.50](offline_stub "Category:Introduced with Arma 3 version 1.50")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")