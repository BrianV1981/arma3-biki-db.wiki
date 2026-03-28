From Bohemia Interactive Community

[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Removes object clutter within a set trigger, for use within cutscenes.

Execution:
:   [call](call "call")

Groups:
:   [Scenes](offline_stub "Category:Function Group: Scenes")

### Syntax

Syntax:
:   [trigger, objects, destination] spawn BIS_fnc_sceneAreaClearance

Parameters:
:   trigger: [Object](Object "Object") - trigger to use as center point
:   objects: [Array](Array "Array") - (Optional, default []) list of objects that will be kept during cutscene
:   destination: [Array](Array "Array") in format [Position](Position "Position") - (Optional, default [-5000, 10000, 0]) where to move all unwanted objects

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   [triggerArea1] <spawn> BIS_fnc_sceneAreaClearance;

### Additional Information

See also:
:   *[See also needed](offline_stub "Category:Maintenance/RV/See also needed")*

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_sceneAreaClearance&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

:   Posted on 2014-10-02 - 16:29 (UTC)

[Tryteyker-](offline_stub "User:Tryteyker-")
:   In regards to the 'safe position' where the objects get moved, this is how the function handles it (with default values present):

    <private> _savepos [=](a___b) [_unwantedObjectsTempPosition, 0, 100, 20, 0, 60 [*](a___b) (<pi> [/](a___b) 180), 0] <call> <BIS_fnc_findSafePos>;
    <if> ((_savepos <distance> (<getArray> (<configFile> [>>](config_greater_greater_name) "CfgWorlds" [>>](config_greater_greater_name) <worldName> [>>](config_greater_greater_name) "centerPosition"))) [==](a____b) 0) <then>
    {
    _savepos [=](a___b) _unwantedObjectsTempPosition;
    };
    [_x](Magic_Variables#x) <setPos> _savepos;

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_sceneAreaClearance&oldid=349492>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 2 version 1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")
* [Arma 2: New Functions](offline_stub "Category:Arma 2: New Functions")
* [Arma 2: Functions](offline_stub "Category:Arma 2: Functions")
* [Arma 2: Operation Arrowhead: Functions](offline_stub "Category:Arma 2: Operation Arrowhead: Functions")
* [Take On Helicopters: Functions](offline_stub "Category:Take On Helicopters: Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Scenes](offline_stub "Category:Function Group: Scenes")

Hidden categories:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")
* [Maintenance/RV/See also needed](offline_stub "Category:Maintenance/RV/See also needed")