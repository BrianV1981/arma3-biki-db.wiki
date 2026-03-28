From Bohemia Interactive Community

[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Returns sorted array of targets, **known** to the enquirer (including own troops), where the accuracy coefficient reflects how close the result matches the query. This command could be CPU intensive.

Groups:
:   [Object Detection](offline_stub "Category:Command Group: Object Detection")

### Syntax

Syntax:
:   enquirer targetsQuery [targetIgnore, targetSide, targetType, targetPosition, targetMaxAge]

Parameters:
:   enquirer: [Object](Object "Object") - for whom the query will be made
:   targetIgnore: [Object](Object "Object") - target object to exclude from results. [objNull](objNull "objNull") - return every target
:   targetSide: [Side](Side "Side") - desired side of the target. [sideUnknown](sideUnknown "sideUnknown") - any side
:   targetType: [String](String "String") - desired target [typeOf](typeOf "typeOf"). "" - any type
:   targetPosition: [Position2D](Position#Introduction "Position") or [Position3D](Position#Introduction "Position") - desired target position (only [x,y] is considered). Position tolerance is 200m from the actual position of the target. [] - any position
:   targetMaxAge: [Number](Number "Number") - desired max age of the target. This will limit returned results to the targets younger than specified age. 0 - any age

Return Value:
:   [Array](Array "Array") of [Arrays](Array "Array") with [accuracy, target, targetSide, targetType, targetPosition, targetAge]

    * accuracy: [Number](Number "Number") in range 0..1 - a coefficient, which reflects how close the returned result to the query filter. (1 - best match)
    * target: [Object](Object "Object") - the actual target object
    * targetSide: [Side](Side "Side") - side of the target
    * targetType: [String](String "String") - target [typeOf](typeOf "typeOf")
    * targetPosition: [Array](Array "Array") - [x,y] of the target
    * targetAge: [Number](Number "Number") - the actual target age in seconds (can be negative)

### Examples

Example 1:
:   Return all known targets for player:

    _targets [=](a___b) <player> targetsQuery [<objNull>, <sideUnknown>, "", [], 0];

Example 2:
:   Prioritise all known OPFOR targets and return targets less than 10 seconds old:

    _targets [=](a___b) <player> targetsQuery [<objNull>, <east>, "", [], 10];

### Additional Information

See also:
:   [targets](targets "targets") [nearTargets](nearTargets "nearTargets") [targetsAggregate](targetsAggregate "targetsAggregate") [targetKnowledge](targetKnowledge "targetKnowledge") [knowsAbout](knowsAbout "knowsAbout") [reveal](reveal "reveal") [forgetTarget](forgetTarget "forgetTarget") [setTargetAge](setTargetAge "setTargetAge") [getHideFrom](getHideFrom "getHideFrom")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=targetsQuery&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=targetsQuery&oldid=377711>"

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