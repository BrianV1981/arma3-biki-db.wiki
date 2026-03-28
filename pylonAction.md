From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.22") [2.22](offline_stub "Category:Introduced with Arma 3 version 2.22")

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

⚠

Only available in [Development](Arma_3__Steam_Branches#Arma_3 "Arma 3: Steam Branches") branch(es) until its release with Arma 3 patch **v2.22**.

### Description

Description:
:   Executes an action on a specific pylon. MP effect and locality depend on the specific action.  
      
    Components and their actions:  
    CameraComponent

    * SetLightState (arg bool, ret none)
    * GetLightState (arg none, ret bool)

      
    TransportPylonsComponent (pylon index -1, no component name, no component index)  

    * GetLastFiredPylonIndex (no arg, ret scalar), returns the pylon index (note this is script index, which is 1-based) that last fired the gun, or -1 if the last firing was not from a pylon (can be used in Fired eventhandler)

      
    All pylons (Not on a component)  

    * animateSource - Arg local, effect global. See [animateSource](animateSource "animateSource") pylonAction [vehicle player, 1, "animateSource", ["extendBoxSource", 1]];

Groups:
:   [Vehicle Loadouts](offline_stub "Category:Command Group: Vehicle Loadouts")

### Syntax

Syntax:
:   pylonAction [vehicle, pylon, actionPath(, arguments)]

Parameters:
:   vehicle: [Object](Object "Object") - The object carrying the pylon
:   pylon: [Number](Number "Number") or [String](String "String") - pylon index (index starts from 1) or pylon name (see [Example 1](#Example_1)). Or -1 to access the TransportPylonsComponent of the vehicle
:   actionPath: [String](String "String") - The path to reach the specific component to send the action to.  
    actionPath is a "." delimited address of the component and action (like animation sources). Or (without a "." a command to the pylon directly)  
    arguments and return type depends on the final action  
    ActionPath examples  
    "CameraComponent.0.SetLightState" with argument bool, returns nothing.  
    "CameraComponent.0.GetLightState" with no argument, returns bool.  
    "CameraComponent.*.SetLightState" wildcard executes the action all components of that type (if there are multiple). Note the return value will be the value of the last executed action

Return Value:
:   [Anything](Anything "Anything") - Depends on action

### Examples

Examples:
:   *[Example needed](offline_stub "Category:Maintenance/RV/Example needed")*

### Additional Information

See also:
:   [Arma_3:_Vehicle_Loadouts](Arma_3__Vehicle_Loadouts "Arma 3: Vehicle Loadouts") [See also needed](https://community.bistudio.com/wiki/Category:Maintenance/RV/See_also_needed)

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=pylonAction&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=pylonAction&oldid=378173>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 2.22](offline_stub "Category:Introduced with Arma 3 version 2.22")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Arma 3: Scripting Commands: Development Branch](offline_stub "Category:Arma 3: Scripting Commands: Development Branch")
* [Command Group: Vehicle Loadouts](offline_stub "Category:Command Group: Vehicle Loadouts")
* [Scripting Commands: Local Effect](offline_stub "Category:Scripting Commands: Local Effect")

Hidden categories:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")
* [Maintenance/RV/Example needed](offline_stub "Category:Maintenance/RV/Example needed")