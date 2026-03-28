From Bohemia Interactive Community

[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Returns the target pointed at by the player (usually with cross-hairs). The target has to be known to the player to some degree ([knowsAbout](knowsAbout "knowsAbout") > 0). If target is completely unknown, command returns [objNull](objNull "objNull").  
      
    A valid target could belong to an enemy or a friendly side. Buildings are normally known to player and so are valid targets. Try [nearTargets](nearTargets "nearTargets") to see what else is considered a target.
    While friendly targets are usually known to the player, enemy targets can be totally unknown, especially if "auto-spotting" (or sometimes called "auto-reporting") is switched off. To check if auto-spotting is enabled: <difficultyEnabled> "autospot".  
      
    cursorTarget also returns locked target for the duration of the lock even if there is another target under the cursor. As soon as missile is fired, cursorTarget switches to current known target under cursor or [objNull](objNull "objNull").
    Targeting (`T` in Arma 3) works regardless of the state of "auto-spotting".  
      
    Adding a target to the known list could be done with [reveal](reveal "reveal") command. When auto-spotting is enabled, zooming on the enemy target with cross-hairs usually reveals the target.
    As friendly targets are always known, zooming on friendly target could improve [knowsAbout](knowsAbout "knowsAbout") value.  
      
    [Side Relations](Side_Relations "Side Relations") can also influence target knowledge. For example [east](east "east") target is unknown target for [civilian](civilian "civilian"), but making them friends with [setFriend](setFriend "setFriend") instantly improves [civilian](civilian "civilian") knowledge of the [east](east "east").

Groups:
:   [Object Detection](offline_stub "Category:Command Group: Object Detection")

### Syntax

Syntax:
:   cursorTarget

Return Value:
:   [Object](Object "Object")

### Examples

Example 1:
:   <alive> cursorTarget;

### Additional Information

See also:
:   [cursorObject](cursorObject "cursorObject") [getCursorObjectParams](getCursorObjectParams "getCursorObjectParams") [laserTarget](laserTarget "laserTarget") [nearTargets](nearTargets "nearTargets") [knowsAbout](knowsAbout "knowsAbout") [reveal](reveal "reveal") [lineIntersects](lineIntersects "lineIntersects") [lineIntersectsWith](lineIntersectsWith "lineIntersectsWith") [lineIntersectsObjs](lineIntersectsObjs "lineIntersectsObjs") [lineIntersectsSurfaces](lineIntersectsSurfaces "lineIntersectsSurfaces") [intersect](intersect "intersect") [checkVisibility](checkVisibility "checkVisibility")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=cursorTarget&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[FRL Myke](offline_stub "User:FRL Myke") - [c](offline_stub "Special:Contributions/FRL Myke")
:   Posted on Feb 18, 2011 - 00:28 (UTC)
:   If the player is in a vehicle and a lockable weapon is selected and a target is locked, the locked target will be returned, regardless if it is in sight or not.

[.kju](offline_stub "User:.kju") - [c](offline_stub "Special:Contributions/.kju")
:   Posted on Mar 11, 2011 - 12:48 (UTC)
:   Addition to Myke's note:
    It also works for infantry with launchers that canLock, like Javelin or AA.
    Only the lock cursor must be visible on the target - not a full lock necessarily.

[Lou Montana](offline_stub "User:Lou Montana") - [c](offline_stub "Special:Contributions/Lou Montana")
:   Posted on Jul 11, 2009 - 12:13 (UTC)
:   * Player must [know about](knowsAbout "knowsAbout") what he is pointing to for this command to return something other than <NULL-OBJECT>
    * This command doesn't work through building windows
    * This recognition doesn't work with every object : soldiers, vehicles, big houses are ok, but not trees, plants, road signs or others little things

[Killzone_Kid](offline_stub "User:Killzone Kid") - [c](offline_stub "Special:Contributions/Killzone Kid")
:   Posted on Aug 23, 2013 - 22:16 (UTC)
:   To add to [User:Lou Montana](offline_stub "User:Lou Montana")'s note, use [reveal](reveal "reveal") command on the object you want to be detected with cursorTarget when pointing at it.
    Without it, distant units are most likely to return [objNull](objNull "objNull") even if you shoot and hit them.  
      
    Units that have been previously subjected to [enableSimulation](enableSimulation "enableSimulation") false; or [enableSimulationGlobal](enableSimulationGlobal "enableSimulationGlobal") false; may stay unrecognised for a long time even after simulation was re-enabled, returning [objNull](objNull "objNull") as cursorTarget.
    Force revealing units with [reveal](reveal "reveal") command usually solves the problem. For example:

    { <player> <reveal> [_x](Magic_Variables#x) } <forEach> <allUnits>;

[DreadedEntity](offline_stub "User:DreadedEntity") - [c](offline_stub "Special:Contributions/DreadedEntity")
:   Posted on Dec 03, 2014 - 18:40 (UTC)
:   cursorTarget seems to change when your cursor enters an object's [boundingBox](boundingBox "boundingBox").
    Because of this, if the player is **inside** the [boundingBox](boundingBox "boundingBox"), the object will always be the current cursorTarget if the player is not looking at another object, although sometimes the object will remain the cursorTarget even if the player does.

[Pierre MGI](offline_stub "User:Pierre MGI") - [c](offline_stub "Special:Contributions/Pierre MGI")
:   Posted on Apr 21, 2015 - 03:53 (UTC)
:   cursorTarget will not return enemy units, even very close, if "autoreport" is disabled in game difficulty settings, and if player is alone.
    However, when enemy units open fire on player, the cursortarget becomes functional on these units. If player is in a group, cursortarget is also functional (report by other units).

[Pierre MGI](offline_stub "User:Pierre MGI") - [c](offline_stub "Special:Contributions/Pierre MGI")
:   Posted on Feb 05, 2016 - 20:38 (UTC)
:   CursorTarget will return a <Null_Object> for all of thus which have a disabled simulation (_object enableSimulation false).

Retrieved from "<https://community.bistudio.com/wiki?title=cursorTarget&oldid=373164>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 2 version 1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")
* [Arma 2: New Scripting Commands](offline_stub "Category:Arma 2: New Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Object Detection](offline_stub "Category:Command Group: Object Detection")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")