From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.76") [1.76](offline_stub "Category:Introduced with Arma 3 version 1.76")

Hover & click on the images for description

### Description

Description:
:   Returns a random element from the given array according to assigned weights. Engine solution to [BIS_fnc_selectRandomWeighted](BIS_fnc_selectRandomWeighted "BIS fnc selectRandomWeighted"). A few notes:

    * Negative weights are not supported
    * If an item's weight is 0, the item is ignored
    * The weights don't have to total to 1
    * If numbers of items and weights do not match, the shortest array is used
    * A single array Syntax is slightly faster than Alt Syntax

Groups:
:   [Arrays](offline_stub "Category:Command Group: Arrays")

### Syntax

Syntax:
:   selectRandomWeighted valuesAndWeights

Parameters:
:   valuesAndWeights: [Array](Array "Array") with [valueN, weightN]

    * valueN: [Anything](Anything "Anything") - weighted value
    * weightN: [Number](Number "Number") - values relative weight

Return Value:
:   [Anything](Anything "Anything") - random weighted value or [Nothing](Nothing "Nothing") if array is empty or all weights are 0

### Alternative Syntax

Syntax:
:   values selectRandomWeighted weights

Parameters:
:   values: [Array](Array "Array") of [Anything](Anything "Anything")
:   weights: [Array](Array "Array") of [Numbers](Number "Number")

Return Value:
:   [Anything](Anything "Anything") - random weighted value or [Nothing](Nothing "Nothing") if any of arrays is empty or all weights are 0

### Examples

Example 1:
:   <private> _randomWeightedElement [=](a___b) selectRandomWeighted [1,0.1,2,0.2,3,1.3,4,2.4,5,7.5];

Example 2:
:   <private> _randomWeightedElement [=](a___b) [1,2,3,4,5] selectRandomWeighted [0.1,0.2,1.3,2.4,7.5];

### Additional Information

See also:
:   [random](random "random") [select](select "select") [selectRandom](selectRandom "selectRandom") [selectMin](selectMin "selectMin") [selectMax](selectMax "selectMax")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=selectRandomWeighted&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Killzone_Kid](offline_stub "User:Killzone Kid") - [c](offline_stub "Special:Contributions/Killzone Kid")
:   Posted on Jun 26, 2017 - 19:17 (UTC)
:   A 100000 runs of the following code:

    _values [=](a___b) [0,1,2,3,4,5,6,7,8,9];
    _weights [=](a___b) [0.109,0.65,0.01,1.01,1.24,0,1.59,0.09,1.15,0.55];
    _result [=](a___b) _values selectRandomWeighted _weights;

    Gave this result:

    ```
    0 - 0
    0.01 - 144
    0.09 - 1409
    0.109 - 1633
    0.55 - 8673
    0.65 - 10127
    1.01 - 15668
    1.15 - 18059
    1.24 - 19518
    1.59 - 24769
    ```

Retrieved from "<https://community.bistudio.com/wiki?title=selectRandomWeighted&oldid=377677>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.76](offline_stub "Category:Introduced with Arma 3 version 1.76")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Arrays](offline_stub "Category:Command Group: Arrays")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")