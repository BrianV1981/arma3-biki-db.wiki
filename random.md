From Bohemia Interactive Community

[![Logo A0.png](/wikidata/images/thumb/0/04/Logo_A0.png/30px-Logo_A0.png)](offline_stub "Category:Introduced with Operation Flashpoint version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint version 1.00")[![ofpe logo.png](/wikidata/images/thumb/b/b3/ofpe_logo.png/30px-ofpe_logo.png)](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00")[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   |  |  |
    | --- | --- |
    | [Syntax 2](#Syntax_2)'s distribution | [Syntax 2](#Syntax_2)'s distribution if *mid* is off-centre |

    |  |  |
    | --- | --- |
    | [Syntax 1](#Syntax_1) | generates a random floating point value |
    | [Syntax 2](#Syntax_2) | generates a [Gaussian Distribution](https://en.wikipedia.org/wiki/Normal_distribution)[[1]](#cite_note-1). It uses the same method as [setTriggerTimeout](setTriggerTimeout "setTriggerTimeout") command and is quite useful for e.g spawning loot, making more valuable items more rare |
    | [Syntax 3](#Syntax_3) | generates a [seed-based](https://en.wikipedia.org/wiki/Random_seed) random number |
    | [Syntax 4](#Syntax_4) | generates a [seed-based](https://en.wikipedia.org/wiki/Random_seed) random noise (**not** Perlin) texture based on provided seed and returning the value at supplied coordinates |

Groups:
:   [Math](offline_stub "Category:Command Group: Math")

### Syntax 1

Syntax:
:   random x

Parameters:
:   x: [Number](Number "Number")

Return Value:
:   [Number](Number "Number") from 0 (included) to *x*, **ex**cluded

    ⚠

    *x* was accidentally **in**cluded due to a bug introduced in [![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/22px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00") and fixed in [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.18") [2.18](offline_stub "Category:Introduced with Arma 3 version 2.18").

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.56") [1.56](offline_stub "Category:Introduced with Arma 3 version 1.56")

### Syntax 2

Syntax:
:   random [min, mid, max]

Parameters:
:   min: [Number](Number "Number")
:   mid: [Number](Number "Number")
:   max: [Number](Number "Number")

Return Value:
:   [Number](Number "Number") in range from *min* to *max*, weighted by *mid* - **can** be higher than max (maximum value is min + max - mid)

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.68") [1.68](offline_stub "Category:Introduced with Arma 3 version 1.68")

### Syntax 3

Syntax:
:   seed random x

Parameters:
:   seed: [Number](Number "Number") - an **integer**. Any float value will be truncated (e.g -0.9, -0.1, 0.1 or 0.9 will be read as **0**)
:   x: [Number](Number "Number")

Return Value:
:   [Number](Number "Number") from 0 (included) to *x* (**in**cluded)

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.68") [1.68](offline_stub "Category:Introduced with Arma 3 version 1.68")

### Syntax 4

Syntax:
:   seed random [x, y]

Parameters:
:   seed: [Number](Number "Number")
:   x: [Number](Number "Number") - x texture position
:   y: [Number](Number "Number") - y texture position

Return Value:
:   [Number](Number "Number") from 0 (included) to 1 (**ex**cluded)

### Examples

Example 1:
:   _rNumber [=](a___b) random 1;

Example 2:
:   _rNumber [=](a___b) random -10;

Example 3:
:   Generate a random position inside a circle (see also [Example Code: Random Area Distribution](Example_Code__Random_Area_Distribution "Example Code: Random Area Distribution"))

    _center <getPos> [_radius [*](a___b) <sqrt> random 1, random 360];

Example 4:
:   Select a random value from an array:

    _array [=](a___b) ["apples", "pears", "bananas", "M16"];
    _random [=](a___b) _array <select> <floor> random <count> _array; // before Arma 2
    _random [=](a___b) _array <call> <BIS_fnc_selectRandom>; // since Arma 2
    _random [=](a___b) <selectRandom> _array; // since Arma 3 v1.56

Example 5:
:   Visualisation of [Syntax 4](#Syntax_4) (warning, it takes a bit to execute and draw):  

    [![](/wikidata/images/thumb/f/fa/A3_random_syntax4.png/300px-A3_random_syntax4.png)](offline_stub)

    Result

    <private> _parent [=](a___b) <call> <BIS_fnc_displayMission>;
    <if> (<is3DEN>) <then> { _parent [=](a___b) <findDisplay> 313 };
    <private> _display [=](a___b) _parent <createDisplay> "RscDisplayEmpty";
    <private> _background [=](a___b) _disp <ctrlCreate> ["RscBackground", -1];
    <private> _coef [=](a___b) 0.1;
    <for> "_x" <from> 1 <to> 100 <do>
    {
    <for> "_y" <from> 1 <to> 100 <do>
    {
    <private> _random [=](a___b) 0 random [[_x](Magic_Variables#x) [*](a___b) _coef, [_y](Magic_Variables#y) [*](a___b) _coef];
    <private> _dot [=](a___b) _display <ctrlCreate> ["RscBackground", -1];
    _dot <ctrlSetPosition> [0.5 [+](_) <pixelW> [*](a___b) [_x](Magic_Variables#x), 0.5 [+](_) <pixelH> [*](a___b) [_y](Magic_Variables#y), <pixelW>, <pixelH>];
    _dot <ctrlSetBackgroundColor> [_random, _random, _random, 1];
    _dot <ctrlCommit> 0;
    };
    };

### Additional Information

See also:
:   [selectRandom](selectRandom "selectRandom") [selectRandomWeighted](selectRandomWeighted "selectRandomWeighted") [Example Code: Random Area Distribution](Example_Code__Random_Area_Distribution "Example Code: Random Area Distribution")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=random&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Hcpookie](offline_stub "User:Hcpookie") - [c](offline_stub "Special:Contributions/Hcpookie")
:   Posted on Jul 12, 2015 - 20:32 (UTC)
:   Random selections including negative numbers can be obtained via:

    _xRnd [=](a___b) <round> (random 200) <-> 100;

    This will yield numbers between -100 and 100.

    * Be careful using random numbers in multiplayer, each client will come up with a different result. See multiplayer tutorials for more general information about locality.
    * The number returned is unlikely to be a whole number.

    To return a whole number use either **[round](round "round")**, **[ceil](ceil "ceil")** or **[floor](floor "floor")** together with random

    x [=](a___b) <round> (random 5) // will return 0, 1, 2, 3, 4 or 5. (non-uniform distribution, 0 and 5 are half as likely to be selected than any of the other numbers)
    x [=](a___b) <floor> (random 5) // will return 0, 1, 2, 3 or 4. (uniform distribution, all numbers have the same probability of being selected)
    x [=](a___b) <ceil> (random 5) // will return 0, 1, 2, 3, 4 or 5. (0 is very unlikely, but possible, as ceil 0 is 0)

[Lou Montana](offline_stub "User:Lou Montana") - [c](offline_stub "Special:Contributions/Lou Montana")
:   Posted on Jul 22, 2018 - 12:58 (UTC)
:   Repartition comparison

    | Formula | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
    | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
    | <floor> random 10 | 10% | 10% | 10% | 10% | 10% | 10% | 10% | 10% | 10% | 10% |
    | <floor> random [0, 5, 10] | 0% | 2% | 7% | 17% | 25% | 25% | 17% | 7% | 2% | 0% |
    | <floor> random [0, 10, 0] | 0% | 0% | 1% | 2% | 5% | 9% | 14% | 19% | 24% | 26% |
    | <floor> random [0, 10, 5] | 0% | 0% | 0% | 1% | 2% | 5% | 9% | 16% | 28% | 38% |

1. [↑](#cite_ref-1) Technically, it is a rescaled [Bates distribution](https://en.wikipedia.org/wiki/Bates_distribution) with n = 4.
   The distribution is split in two at its midpoint and scaled linearly such that its maximum lies at the specified midpoint.

Retrieved from "<https://community.bistudio.com/wiki?title=random&oldid=377710>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Operation Flashpoint version 1.00](offline_stub "Category:Introduced with Operation Flashpoint version 1.00")
* [Operation Flashpoint: New Scripting Commands](offline_stub "Category:Operation Flashpoint: New Scripting Commands")
* [Operation Flashpoint: Scripting Commands](offline_stub "Category:Operation Flashpoint: Scripting Commands")
* [Operation Flashpoint: Elite: Scripting Commands](offline_stub "Category:Operation Flashpoint: Elite: Scripting Commands")
* [ArmA: Armed Assault: Scripting Commands](offline_stub "Category:ArmA: Armed Assault: Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Math](offline_stub "Category:Command Group: Math")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")