From Bohemia Interactive Community

(Redirected from [setWantedRpmRTD](index "setWantedRpmRTD"))

[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.34") [1.34](offline_stub "Category:Introduced with Arma 3 version 1.34")

Hover & click on the images for description

### Description

Description:
:   Tell the helicopter engine RPMs to reach the given value within a period of time. The simulation will try to reach the RPMs, but it does not guarantee it will reach the precise value!

    * engine index 0: engine #1
    * engine index 1: engine #2
    * engine index 2: engine #3
    * engine index -1: all engines

    [![Advanced Helicopter Flight Model](/wikidata/images/thumb/8/85/BIS_Helicopter_DLC_Icon_v2.png/35px-BIS_Helicopter_DLC_Icon_v2.png)](Arma_3__Advanced_Helicopter_Flight_Model "Advanced Helicopter Flight Model")

    For this command to have any effect, the [Advanced Flight Model](Arma_3__Advanced_Helicopter_Flight_Model "Arma 3: Advanced Helicopter Flight Model") (AFM) has to be enabled. AFM status can be checked with [difficultyEnabledRTD](difficultyEnabledRTD "difficultyEnabledRTD").

Groups:
:   [RTD](offline_stub "Category:Command Group: RTD")

### Syntax

Syntax:
:   helicopterRTD setWantedRPMRTD [value, time, engineIndex]

Parameters:
:   helicopterRTD : [ObjectRTD](Object "Object") - helicopter
:   value : [Number](Number "Number") - engine RPMs
:   time : [Number](Number "Number") - time to reach desired RPMs (seconds)
:   engineIndex : [Number](Number "Number") - engine index

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   <vehicle> <player> setWantedRPMRTD [2500, 30, 0];

### Additional Information

See also:
:   [setEngineRPMRTD](setEngineRPMRTD "setEngineRPMRTD")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=setWantedRPMRTD&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=setWantedRPMRTD&oldid=377768>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Take On Helicopters version 1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")
* [Take On Helicopters: New Scripting Commands](offline_stub "Category:Take On Helicopters: New Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: RTD](offline_stub "Category:Command Group: RTD")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")