From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.92") [1.92](offline_stub "Category:Introduced with Arma 3 version 1.92")

Hover & click on the images for description

### Description

Description:
:   Generate graph y - coordinates of all input values within specific x and y range.

Groups:
:   [Math](offline_stub "Category:Command Group: Math")

### Syntax

Syntax:
:   getGraphValues [[graphMinX, graphMaxX, graphMinY, graphMaxY, valueCount, randomOffset], x1, y1, x2, y2, ...]

Parameters:
:   graphMinX: [Number](Number "Number") - minimum x-axis value
:   graphMaxX: [Number](Number "Number") - maximum x-axis value
:   graphMinY: [Number](Number "Number") - minimum y-axis value
:   graphMaxY: [Number](Number "Number") - maximum y-axis value
:   valueCount: [Number](Number "Number") - number of values the returned array should have
:   randomOffset: [Number](Number "Number") - random range for returned y value
:   xN: [Number](Number "Number") - nth x value
:   yN: [Number](Number "Number") - nth y value

Return Value:
:   [Array](Array "Array") of [Array](Array "Array") of [Numbers](Number "Number") - to format [arrayOfYvalues, arrayOfXvalues]

### Examples

Example 1:
:   <private> _minX [=](a___b) 0;
    <private> _maxX [=](a___b) 10;
    <private> _minY [=](a___b) 0;
    <private> _maxY [=](a___b) 100;
    <private> _count [=](a___b) 11;
    <private> _random [=](a___b) 0;
    getGraphValues [
    [_minX, _maxX, _minY, _maxY, _count, _random],
    0, 5,
    1, 10,
    2, 100,
    3, 50,
    4, 30,
    5, 100,
    6, 10,
    7, 50,
    8, 75,
    9, 100,
    10, 100
    ];
    /*
    returns [[0.05, 0.1, 1, 0.5, 0.3, 1, 0.1, 0.5, 0.75, 1, 1], [0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10]]
    supposedly [array of 1-based Y values, array of X values]
    */

### Additional Information

See also:
:   [decayGraphValues](decayGraphValues "decayGraphValues")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=getGraphValues&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=getGraphValues&oldid=351320>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.92](offline_stub "Category:Introduced with Arma 3 version 1.92")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Math](offline_stub "Category:Command Group: Math")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")