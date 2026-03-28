From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.16") [1.16](offline_stub "Category:Introduced with Arma 3 version 1.16")

[SEServer](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Register objects which can be edited by a curator.

Groups:
:   [Curator](offline_stub "Category:Command Group: Curator")

### Syntax

Syntax:
:   curatorObj addCuratorEditableObjects [objects, addCrew]

Parameters:
:   curatorObj: [Object](Object "Object") - curator module
:   objects: [Array](Array "Array") of [Objects](Object "Object")
:   addCrew: [Boolean](Boolean "Boolean")

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   MyCuratorModule addCuratorEditableObjects [[MyCar], <true>];

### Additional Information

See also:
:   [Arma 3: Curator](Arma_3__Curator "Arma 3: Curator") [allCurators](allCurators "allCurators") [removeCuratorEditableObjects](removeCuratorEditableObjects "removeCuratorEditableObjects") [curatorEditableObjects](curatorEditableObjects "curatorEditableObjects")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=addCuratorEditableObjects&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[R3vo](offline_stub "User:R3vo") - [c](offline_stub "Special:Contributions/R3vo")
:   Posted on Jul 23, 2020 - 10:29 (UTC)
:   To continuously make all created objects editable for all Zeus use the following code:

    <if> (<isServer>) <then>
    {
    0 <spawn>
    {
    <while> { <true> } <do>
    {
    {
    [_x](Magic_Variables#x) addCuratorEditableObjects
    [
    <entities> [[], ["Logic"], <true> /* include vehicle crew */, <true> /* exclude dead bodies */],
    <true>
    ];
    } <count> <allCurators>;
    <sleep> 60; // change to whatever fits your needs
    };
    };
    };

[POLPOX](offline_stub "User:POLPOX") - [c](offline_stub "Special:Contributions/POLPOX")
:   Posted on Jun 12, 2025 - 11:05 (UTC)
:   Modernized script of R3vo's concept for efficient solution.

    <if> (<isServer>) <then> {
    <addMissionEventHandler> ["EntityCreated",{
    {
    [_x](Magic_Variables#x) addCuratorEditableObjects [
    [[_this](Magic_Variables#this)], <true>
    ];
    } <forEach> <allCurators>;
    }];
    };

Retrieved from "<https://community.bistudio.com/wiki?title=addCuratorEditableObjects&oldid=377067>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.16](offline_stub "Category:Introduced with Arma 3 version 1.16")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Curator](offline_stub "Category:Command Group: Curator")
* [Scripting Commands: Server Execution](offline_stub "Category:Scripting Commands: Server Execution")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")