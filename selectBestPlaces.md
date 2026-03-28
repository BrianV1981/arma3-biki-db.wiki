From Bohemia Interactive Community

[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Find the places with the maximum value of *expression* in the given area. Places can be on water. Results are sorted by value. Search pattern is randomised every command execution.

Groups:
:   [Mission Information](offline_stub "Category:Command Group: Mission Information")

### Syntax

Syntax:
:   selectBestPlaces [position, radius, expression, precision, sourcesCount]

Parameters:
:   position: [Object](Object "Object"), [Position3D](Position#Introduction "Position") or [Position2D](Position#Introduction "Position")
:   radius: [Number](Number "Number")
:   expression: [String](String "String") - arithmetic expression. [Simple expression](Simple_Expression "Simple Expression") var names containing values from 0 to 1 depending on location (see also [Ambient Parameters](Ambient_Parameters "Ambient Parameters")):

    * forest
    * trees
    * meadow
    * hills
    * houses
    * sea
    * coast
    * night
    * rain
    * windy
    * deadBody
    * waterDepth
    * camDepth
:   precision: [Number](Number "Number")
:   sourcesCount: [Number](Number "Number") - max results to return. The maximum possible is the number of random samples, which is **n = (2 * radius / precision)^2**

Return Value:
:   [Array](Array "Array") with [[position: [Position2D](Position#Introduction "Position"), expressionResult: [Number](Number "Number")], ...]

### Examples

Example 1:
:   myPlaces [=](a___b) selectBestPlaces [<position> <player>, 50, "meadow + 2*hills", 1, 5];

### Additional Information

See also:
:   [getEnvSoundController](getEnvSoundController "getEnvSoundController") [getAllEnvSoundControllers](getAllEnvSoundControllers "getAllEnvSoundControllers") [findEmptyPosition](findEmptyPosition "findEmptyPosition") [isFlatEmpty](isFlatEmpty "isFlatEmpty") [Ambient Parameters](Ambient_Parameters "Ambient Parameters")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=selectBestPlaces&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Rübe](offline_stub "User:Rübe") - [c](offline_stub "Special:Contributions/Rübe")
:   Posted on Jul 17, 2010 - 18:39 (UTC)
:   see <http://forums.bistudio.com/showthread.php?t=93897> for some more information (though neither official, nor complete).
    The most important information is the list of useable keywords for the expression which is: **forest, trees, meadow, hills, houses, sea, night, rain, windy** and **deadBody**.
    The keyword will be replaced by the actual value at the given sample position and thus the expression gets evaluated.
    For example the following expression (which returns high values in forest) *"forest + trees - meadow - houses - (10 * sea)"* might be transformed to *0 + 0.1 - 0.7 - 0 - (10 * 0)* which is - with it is result of -0.6 - not in the forest, though there are some tree(s) around. You get the idea.  
    Also note that you may aswell check such an expression value at a single position by passing a low radius and a sourceCount of 1, which is often just as useful as retrieving multiple (and already sorted) positions.  
    Also do not underestimate the keywords *night*, *rain* or *windy*, for if you couple them with the other keywords, you can easily get a highly dynamic system at a very low cost.
    (this, btw., is how animals "choose" where and when to spawn)

[ffur2007slx2_5](offline_stub "User:Ffur2007slx2 5") - [c](offline_stub "Special:Contributions/ffur2007slx2 5")
:   Posted on Apr 03, 2014 - 16:10 (UTC)
:   In Arma 3 ver 1.14 Two new expressions are available: **waterDepth**(0-1) and **camDepth**(0-1), along with three simple operators: **interpolate**, **randomGen** and **factor** that can be used together with expressions. E.g.

    p [=](a___b) selectBestPlaces [
    <position> <player>,
    500,
    "(2 * (waterDepth interpolate [1,16,0,1]) * ((0.1+houses factor [0.1,0.8]) * (randomGen 1 + houses)))",
    1,
    1
    ];

    **A**lgorithm randomGen:
    `randomGen A(number): randomly generate a float number from 0 - A`
    **A**lgorithm factor:
    `A(number) factor [p,q] =
    p< A <q: [(A -p)/(q-p)]`
    **A**lgorithm interpolate:
    `A(number) interpolate [p,q,r,s] =
    A <=p:r
    A >=q:s
    p< A <q: [(A -p)/(q-p)]*(s-r) +r`

[Killzone_Kid](offline_stub "User:Killzone Kid") - [c](offline_stub "Special:Contributions/Killzone Kid")
:   Posted on Jun 15, 2015 - 13:27 (UTC)
:   *precision* seems to have range 0 - 100. At very low values the command is extremely slow. 100 makes it quite fast. It looks like *precision* is some kind of grid search size.
    Large chunks make the search faster but less accurate.   
      
    Resulting array is [] if *sourcesCount* is 0 or  *expression* is "". In all other cases it seems that result is array of arrays of the set max count.
    The sole indication of successful search is *expressionResult* value when it is > 0.

[Tankbuster](offline_stub "User:Tankbuster") - [c](offline_stub "Special:Contributions/Tankbuster")
:   Posted on Jun 04, 2017 - 20:51 (UTC)
:   Results are sorted by value, that is, the result of the expression.
    They are sorted in descending order, so in the case of waterdepth, the deepest water will be found at the locations at the start of the returned array and the shallowest water will be found at the locations at the end.

Retrieved from "<https://community.bistudio.com/wiki?title=selectBestPlaces&oldid=377620>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 2 version 1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")
* [Arma 2: New Scripting Commands](offline_stub "Category:Arma 2: New Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Mission Information](offline_stub "Category:Command Group: Mission Information")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")