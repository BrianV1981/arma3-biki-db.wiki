From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.64") [1.64](offline_stub "Category:Introduced with Arma 3 version 1.64")

[GAGlobal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Get the state of **or** enable/disable an audio feature. Available features are "lowpass" and "building_interior".

    * [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.14") [2.14](offline_stub "Category:Introduced with Arma 3 version 2.14") it is possible to enable "building_interior" on an object placed in a building.
    * [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.14") [2.14](offline_stub "Category:Introduced with Arma 3 version 2.14") if 'enable' argument is omitted, the command returns the current state of the feature.

Multiplayer:
:   To use this command on objects in multiplayer, [remoteExec](remoteExec "remoteExec") it globally with JIP queue enabled:

    [_obj, ["building_interior", <true>]] <remoteExec> ["enableAudioFeature", 0, _obj];

Groups:
:   [Sounds](offline_stub "Category:Command Group: Sounds")

### Syntax

Syntax:
:   enableAudioFeature [feature, enable]

Parameters:
:   feature: [String](String "String") - "lowpass" or "building_interior"
:   enable: [Boolean](Boolean "Boolean") - (Optional, getter if not provided) [true](true "true") enable, [false](false "false"), disable

Return Value:
:   [Boolean](Boolean "Boolean") - previous state

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.14") [2.14](offline_stub "Category:Introduced with Arma 3 version 2.14")

### Alternative Syntax

Syntax:
:   object enableAudioFeature [feature, enable]

Parameters:
:   object: [Object](Object "Object")
:   feature: [String](String "String") - "building_interior" or "building_exterior" only (mutually exclusive)
:   enable: [Boolean](Boolean "Boolean") - (Optional, getter if not provided) [true](true "true") enable, [false](false "false"), disable

Return Value:
:   [Boolean](Boolean "Boolean") - previous state

### Examples

Example 1:
:   <private> _prevState [=](a___b) enableAudioFeature ["lowpass", <true>];

Example 2:
:   <private> _prevState [=](a___b) pallet enableAudioFeature ["building_interior", <true>];

Example 3:
:   <private> _currState [=](a___b) pallet enableAudioFeature ["building_interior"];
    <private> _prevState [=](a___b) pallet enableAudioFeature ["building_interior", [!](__a)_currState];
    <hint> <str> (_currState [==](a____b) _prevState); // true
    <private> _currState [=](a___b) pallet enableAudioFeature ["building_interior"];
    <hint> <str> (_currState [==](a____b) _prevState); // false

### Additional Information

See also:
:   [insideBuilding](insideBuilding "insideBuilding")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=enableAudioFeature&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=enableAudioFeature&oldid=363491>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.64](offline_stub "Category:Introduced with Arma 3 version 1.64")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Sounds](offline_stub "Category:Command Group: Sounds")
* [Scripting Commands: Local Effect](offline_stub "Category:Scripting Commands: Local Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")