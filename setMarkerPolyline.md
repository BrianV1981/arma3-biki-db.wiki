From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.02") [2.02](offline_stub "Category:Introduced with Arma 3 version 2.02")

[GEGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Sets a polyline marker's path.

    ⓘ

    **Multiplayer optimisation:** Global marker commands always broadcast the *entire* marker state over the network.
    As such, the number of network messages exchanged when creating or editing a marker can be reduced by performing all but the last operation using local marker commands, then using a global marker command for the last change (and subsequent global broadcast of all changes applied to the marker).

Groups:
:   [Markers](offline_stub "Category:Command Group: Markers")

### Syntax

Syntax:
:   marker setMarkerPolyline path

Parameters:
:   marker: [String](String "String")
:   path: [Array](Array "Array") of pairs [Number](Number "Number"), [Number](Number "Number") - [x1, y1, x2, y2, ... xn, yn]

    ⚠

    Be aware that this command expects an array with a minimum array size of 4 and that the array count always needs to be dividable by 2 and return a whole number. Code:

    <count> path [>=](a_greater__b) 4 [&&](a____b) <count> path <mod> 2 [==](a____b) 0; // true → valid path

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   Changes "marker_1" into a polyline and draws a sine curve on [player](player "player")'s position:

    // createMarker ["marker_1", [0,0,0]];
    "marker_1" <setMarkerShape> "polyline";
    <private> _return [=](a___b) [] ;
    <for> "_i" <from> 0 <to> 100 <step> 0.1 <do>
    {
    _return <pushBack> (_i [+](_) <getPosASL> <player> [#](a_hash_b) 0);
    _return <pushBack> ((<sin> (_i [*](a___b) 10)) [*](a___b) 10 [+](_) <getPosASL> <player> [#](a_hash_b) 1);
    } ;
    "marker_1" setMarkerPolyline _return;

### Additional Information

See also:
:   [markerPolyline](markerPolyline "markerPolyline") [setMarkerPolylineLocal](setMarkerPolylineLocal "setMarkerPolylineLocal")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=setMarkerPolyline&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=setMarkerPolyline&oldid=370043>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 2.02](offline_stub "Category:Introduced with Arma 3 version 2.02")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Markers](offline_stub "Category:Command Group: Markers")
* [Scripting Commands: Global Effect](offline_stub "Category:Scripting Commands: Global Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")