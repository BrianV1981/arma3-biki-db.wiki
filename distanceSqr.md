From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Computes the [squared distance](https://en.wikipedia.org/wiki/Euclidean_distance#Squared_Euclidean_distance) between two objects or positions.
    This command is faster than [distance](distance "distance") by saving a [square root](sqrt "sqrt") operation, useful for mass-checking distance without the need of the distance value itself.

Groups:
:   [Math - Geometry](offline_stub "Category:Command Group: Math - Geometry")

### Syntax

Syntax:
:   var1 distanceSqr var2

Parameters:
:   var1: [Object](Object "Object") or [Position](Position "Position")
:   var2: [Object](Object "Object") or [Position](Position "Position")

Return Value:
:   [Number](Number "Number") - distance in meters or 1e10 if distance cannot be calculated

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.18") [2.18](offline_stub "Category:Introduced with Arma 3 version 2.18")

### Alternative Syntax

Syntax:
:   a distanceSqr b

Parameters:
:   a: [Number](Number "Number")
:   b: [Number](Number "Number")

Return Value:
:   [Number](Number "Number") - distance c calculated as c [=](a___b) a [*](a___b) a [+](_) b [*](a___b) b

### Examples

Example 1:
:   <private> _distanceSquared [=](a___b) 5 [*](a___b) 5;
    <if> (<player> distanceSqr <leader> <player> [<](a_less_b) _distanceSquared) <then> // similar to player distance leader player < 5
    {
    <hint> "You are less than 5m from the leader!";
    };

Example 2:
:   <private> _distance [=](a___b) <sqrt> ((x2 <-> x1) [^](a___b) 2 [+](_) (y2 <-> y1) [^](a___b) 2 [+](_) (z2 <-> z1) [^](a___b) 2);
    <private> _distanceSqr [=](a___b) (x2 <-> x1) [^](a___b) 2 [+](_) (y2 <-> y1) [^](a___b) 2 [+](_) (z2 <-> z1) [^](a___b) 2;
    _distance [=](a___b) [x1, y1, z1] <distance> [x2, y2, z2];
    _distanceSqr [=](a___b) [x1, y1, z1] distanceSqr [x2, y2, z2];
    _distance [=](a___b) <sqrt> ([x1, y1, z1] distanceSqr [x2, y2, z2]);
    _distanceSqr [=](a___b) ([x1, y1, z1] <distance> [x2, y2, z2]) [^](a___b) 2;

### Additional Information

See also:
:   [distance](distance "distance") [vectorDistanceSqr](vectorDistanceSqr "vectorDistanceSqr") [distance2D](distance2D "distance2D")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=distanceSqr&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=distanceSqr&oldid=352357>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Math - Geometry](offline_stub "Category:Command Group: Math - Geometry")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")