From Bohemia Interactive Community

[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Enables / disables an entity's ability to receive damage.
    This command does not prevent the entity from taking scripted damage from commands such as [setDamage](setDamage "setDamage"), [setHit](setHit "setHit"), [setHitIndex](setHitIndex "setHitIndex") or [setHitPointDamage](setHitPointDamage "setHitPointDamage").

    ⓘ

    This command only supports entities (Entity is a [child class](Class_Inheritance "Class Inheritance") of Object, i.e. all entities are objects, but not all objects are entities).
    Consequently, there are objects that are not affected by this command, for example terrain vegetation such as trees.

Multiplayer:
:   ⚠

    This command has to be executed where the object is [local](Multiplayer_Scripting#Locality "Multiplayer Scripting").

    Its effect will only last as long as the object does not change locality.

    If the object changes locality, the command needs to be executed again on the new [owner](owner "owner")'s machine to maintain the effect.

Alias:
:   [allowDammage](allowDammage "allowDammage")

Groups:
:   [Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")

### Syntax

Syntax:
:   entity allowDamage allow

Parameters:
:   entity: [Object](Object "Object")
:   allow: [Boolean](Boolean "Boolean")

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   <player> allowDamage <false>;

### Additional Information

See also:
:   [isDamageAllowed](isDamageAllowed "isDamageAllowed") [setDamage](setDamage "setDamage") [setHit](setHit "setHit") [setHitIndex](setHitIndex "setHitIndex") [setHitPointDamage](setHitPointDamage "setHitPointDamage") [damage](damage "damage")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=allowDamage&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[AgentRev01](offline_stub "User:AgentRev01") - [c](offline_stub "Special:Contributions/AgentRev01")
:   Posted on Sep 02, 2013 - 18:26 (UTC)
:   _object allowDamage <false>;

    has the same effect as

    _object <addEventHandler> ["HandleDamage", { 0 }];

    **except for buildings that are native to the map**; for those, the effects of HandleDamage will not sync properly across all clients, even if added to the building on every client and the server.

Retrieved from "<https://community.bistudio.com/wiki?title=allowDamage&oldid=378125>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 2 version 1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")
* [Arma 2: New Scripting Commands](offline_stub "Category:Arma 2: New Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")
* [Scripting Commands: Global Effect](offline_stub "Category:Scripting Commands: Global Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")