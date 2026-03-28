From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.68") [1.68](offline_stub "Category:Introduced with Arma 3 version 1.68")

Hover & click on the images for description

### Description

Description:
:   Sets activation distance of [Arma 3: Dynamic Simulation](Arma_3__Dynamic_Simulation "Arma 3: Dynamic Simulation") for given category.

Groups:
:   [Dynamic Simulation](offline_stub "Category:Command Group: Dynamic Simulation")

### Syntax

Syntax:
:   category setDynamicSimulationDistance distance

Parameters:
:   category: [String](String "String") - can be one of:

    * "Group" - infantry units. Set to a reasonable distance, player should not see disabled infantry units. Default value 500m
    * "Vehicle" - vehicles with crew. Set to a reasonable distance, player should not see disabled vehicles. Default value 350m
    * "EmptyVehicle" - all vehicles without crew. Separated from Props as Empty Vehicles have often more complex damage states and selective destruction. Their activation distance should be larger than the one used for Props. Default value 250m
    * "Prop" - static objects. Anything from a small tin can to a building. Default value 50m
:   distance: [Number](Number "Number")

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   "Group" setDynamicSimulationDistance 1000;

### Additional Information

See also:
:   [Arma 3: Dynamic Simulation](Arma_3__Dynamic_Simulation "Arma 3: Dynamic Simulation") [dynamicSimulationDistance](dynamicSimulationDistance "dynamicSimulationDistance") [setDynamicSimulationDistanceCoef](setDynamicSimulationDistanceCoef "setDynamicSimulationDistanceCoef") [dynamicSimulationDistanceCoef](dynamicSimulationDistanceCoef "dynamicSimulationDistanceCoef")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=setDynamicSimulationDistance&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Demellion](offline_stub "User:Demellion") - [c](offline_stub "Special:Contributions/Demellion")
:   Posted on Mar 19, 2017 - 19:52 (UTC)
:   Desired distances for "Group" and "Vehicle" must be based on [viewDistance](viewDistance "viewDistance") and [fog](fog "fog") to exclude any rendering problems with frequently moving objects. Example:

    "Group" setDynamicSimulationDistance ((<viewDistance> [*](a___b) 0.8) <-> (<viewDistance> [*](a___b) <fog>)); // 80% of maximum rendering and fog distance

    But that might impair objects simulation if you are using long-scope optics, so there's an even better solution using [cameraView](cameraView "cameraView") with it:

    0 <spawn> {
    <while> { <true> } <do>
    {
    <if> (<cameraView> <isEqualTo> "GUNNER") <then>
    {
    "Group" setDynamicSimulationDistance (<viewDistance> <-> (<viewDistance> [*](a___b) <fog>));
    // Scoped
    }
    <else>
    {
    "Group" setDynamicSimulationDistance ((<viewDistance> [*](a___b) 0.8) <-> (<viewDistance> [*](a___b) <fog>));
    // Not scoped
    };
    <uiSleep> 0.25;
    };
    };

Retrieved from "<https://community.bistudio.com/wiki?title=setDynamicSimulationDistance&oldid=363576>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.68](offline_stub "Category:Introduced with Arma 3 version 1.68")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Dynamic Simulation](offline_stub "Category:Command Group: Dynamic Simulation")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")