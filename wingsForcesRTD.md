From Bohemia Interactive Community

[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.34") [1.34](offline_stub "Category:Introduced with Arma 3 version 1.34")

Hover & click on the images for description

### Description

Description:
:   [![Advanced Helicopter Flight Model](/wikidata/images/thumb/8/85/BIS_Helicopter_DLC_Icon_v2.png/35px-BIS_Helicopter_DLC_Icon_v2.png)](Arma_3__Advanced_Helicopter_Flight_Model "Advanced Helicopter Flight Model")

    For this command to have any effect, the [Advanced Flight Model](Arma_3__Advanced_Helicopter_Flight_Model "Arma 3: Advanced Helicopter Flight Model") (AFM) has to be enabled. AFM status can be checked with [difficultyEnabledRTD](difficultyEnabledRTD "difficultyEnabledRTD").

    Returns force produced by wings.

Groups:
:   [RTD](offline_stub "Category:Command Group: RTD")

### Syntax

Syntax:
:   wingsForcesRTD RTD_helicopter

Parameters:
:   RTD_helicopter: [Object](Object "Object")

Return Value:
:   [Array](Array "Array")

### Examples

Example 1:
:   _wingForce [=](a___b) wingsForcesRTD _rtdHelo;

### Additional Information

See also:
:   [isObjectRTD](isObjectRTD "isObjectRTD") [enginesRpmRTD](enginesRpmRTD "enginesRpmRTD") [enginesTorqueRTD](enginesTorqueRTD "enginesTorqueRTD") [airDensityRTD](airDensityRTD "airDensityRTD") [wind](wind "wind") [windDir](windDir "windDir") [windStr](windStr "windStr")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=wingsForcesRTD&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

:   Posted on 2015-03-19 - 20:37 (UTC)

[Douggem](offline_stub "User:Douggem")
:   Advanced helicopter flight model MUST be enabled for this function to work, otherwise it returns an empty array.
    Returns a 3x3 two-dimensional array. In the editor while climbing in a little bird, it returned this:

    [[0.3993577, 11.72865, -30.21434], [0.3053164, 11.17272, -30.17695], [94.33984, 51.3513, -40.4908]]

Retrieved from "<https://community.bistudio.com/wiki?title=wingsForcesRTD&oldid=341020>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Take On Helicopters version 1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")
* [Take On Helicopters: New Scripting Commands](offline_stub "Category:Take On Helicopters: New Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: RTD](offline_stub "Category:Command Group: RTD")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")