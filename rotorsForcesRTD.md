From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.34") [1.34](offline_stub "Category:Introduced with Arma 3 version 1.34")

Hover & click on the images for description

### Description

Description:
:   Returns force produced by rotors.

    [![Advanced Helicopter Flight Model](/wikidata/images/thumb/8/85/BIS_Helicopter_DLC_Icon_v2.png/35px-BIS_Helicopter_DLC_Icon_v2.png)](Arma_3__Advanced_Helicopter_Flight_Model "Advanced Helicopter Flight Model")

    For this command to have any effect, the [Advanced Flight Model](Arma_3__Advanced_Helicopter_Flight_Model "Arma 3: Advanced Helicopter Flight Model") (AFM) has to be enabled. AFM status can be checked with [difficultyEnabledRTD](difficultyEnabledRTD "difficultyEnabledRTD").

Groups:
:   [RTD](offline_stub "Category:Command Group: RTD")

### Syntax

Syntax:
:   rotorsForcesRTD helicopter

Parameters:
:   helicopter: [Object](Object "Object")

Return Value:
:   [Array](Array "Array") of [Array](Array "Array") of [Numbers](Number "Number")

### Examples

Example 1:
:   _rotorForces [=](a___b) rotorsForcesRTD _taru; // Returns [[-465.981,351.941,45960.5],[-469.079,397.451,46933.3]]

### Additional Information

See also:
:   [rotorsRpmRTD](rotorsRpmRTD "rotorsRpmRTD") [weightRTD](weightRTD "weightRTD") [wingsForcesRTD](wingsForcesRTD "wingsForcesRTD") [airDensityRTD](airDensityRTD "airDensityRTD")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=rotorsForcesRTD&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Benargee](offline_stub "User:Benargee") - [c](offline_stub "Special:Contributions/Benargee")
:   Posted on Nov 04, 2014 - 02:00 (UTC)
:   There is no official information I can find on what these values mean. According to my testing on the Mi-290 Taru, here is what I have come up with:
    `[
    [rotor 1 roll +right/-left, rotor 1 pitch +down/-up, rotor 1 collective +up/-down],
    [rotor 2 roll +right/-left, rotor 2 pitch +down/-up, rotor 2 collective +up/-down]
    ]`
    When yawing left and right, rotor 1 and 2 collective differ from each other. This is normal behaviour with coaxial rotors. Yawing right increase rotor 1 collective and decreases rotor 2 collective. Yawing left does the opposite. Rotor 1 in this example seems to be the bottom rotor.

Retrieved from "<https://community.bistudio.com/wiki?title=rotorsForcesRTD&oldid=377137>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.34](offline_stub "Category:Introduced with Arma 3 version 1.34")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: RTD](offline_stub "Category:Command Group: RTD")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")