From Bohemia Interactive Community

[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")

Hover & click on the images for description

### Description

Description:
:   Function behind the [Secondary Operations Manager](Secondary_Operations_Manager "Secondary Operations Manager") module.

Execution:
:   [call](call "call")

Groups:
:   [Modules](offline_stub "Category:Function Group: Modules")

### Syntax

Syntax:
:   [secops, unit] call BIS_SOM_addSupportRequestFunc

Parameters:
:   secops: [Array](Array "Array") of [Strings](String "String") - values can be:

    * "transport"
    * "aerial_reconnaissance"
    * "supply_drop"
    * "tactical_airstrike"
    * "artillery_barrage"
    * "gunship_run"
:   unit: [Object](Object "Object")

Return Value:
:   *[Return value needed](offline_stub "Category:Maintenance/RV/Return value needed")*

### Examples

Example 1:
:   [["transport", "aerial_reconnaissance", "supply_drop", "tactical_airstrike", "artillery_barrage", "gunship_run"], <player>] <call> BIS_SOM_addSupportRequestFunc;

### Additional Information

See also:
:   [Secondary Operations Manager](Secondary_Operations_Manager "Secondary Operations Manager") [BIS_SOM_requestSecOpFunc](offline_stub "BIS SOM requestSecOpFunc (page does not exist)") [Arma 2: Editor Modules](offline_stub "Category:Arma 2: Editor Modules")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_SOM_addSupportRequestFunc&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_SOM_addSupportRequestFunc&oldid=323682>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 2 version 1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")
* [Arma 2: New Functions](offline_stub "Category:Arma 2: New Functions")
* [Arma 2: Functions](offline_stub "Category:Arma 2: Functions")
* [Function Group: Modules](offline_stub "Category:Function Group: Modules")

Hidden categories:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")
* [Maintenance/RV/Return value needed](offline_stub "Category:Maintenance/RV/Return value needed")