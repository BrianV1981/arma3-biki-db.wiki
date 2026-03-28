From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.16") [1.16](offline_stub "Category:Introduced with Arma 3 version 1.16")

Hover & click on the images for description

### Description

Description:
:   Zeus lightning strike.

    ⚠

    Note that the *target* object will be deleted by the function (part of how Zeus modules work) if it can be edited by any curators (which is checked by the [objectCurators](objectCurators "objectCurators") command).

Execution:
:   **[spawn](spawn "spawn")**

Groups:
:   [Modules](offline_stub "Category:Function Group: Modules")

### Syntax

Syntax:
:   [target, nil, activate] call BIS_fnc_moduleLightning

Parameters:
:   target: [Object](Object "Object") - where the lightning bolt hits - **will** be deleted by the function!
:   nil: [Nothing](Nothing "Nothing") - not used
:   activate: [Boolean](Boolean "Boolean") - [true](true "true") to activate, [false](false "false") does nothing

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   <player> <addAction>
    [
    "Eat that!",
    {
    <private> _tempTarget [=](a___b) <createSimpleObject> ["Land_HelipadEmpty_F", <getPosASL> <cursorTarget>];
    [_tempTarget, <nil>, <true>] <spawn> BIS_fnc_moduleLightning;
    <cursorTarget> <setDamage> 1;
    },
    [],
    1.5,
    <true>,
    <true>,
    "",
    "!isNull cursorTarget"
    ];

Example 2:
:   [] <spawn> // Who gets hit first? ;-)
    {
    {
    <private> _tempTarget [=](a___b) <createSimpleObject> ["Land_HelipadEmpty_F", <getPosASL> [_x](Magic_Variables#x)];
    [_tempTarget, <nil>, <true>] <spawn> BIS_fnc_moduleLightning;
    <sleep> (1 [+](_) <random> 4);
    } <forEach> (<allPlayers> <call> <BIS_fnc_arrayShuffle>);
    };

### Additional Information

See also:
:   [Arma 3 Zeus](Arma_3_Zeus "Arma 3 Zeus")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_moduleLightning&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Smith.UA](offline_stub "User:Smith.UA") - [c](offline_stub "Special:Contributions/Smith.UA")
:   Posted on Jun 26, 2025 - 12:00 (UTC)
:   Please note that the function makes the visual effects (lightning model and light) visible only to the client on which the function was executed.  
    The explosion sound, crater and damage will only be generated (globally) on the client where the target is local or the target curator is local to the client.  
      
    If you want to call lightning globally, you must call this function on all clients:  

    // consider remoteExec limitations by CfgRemoteExec
    [target, <nil>, <true>] <remoteExec> ["BIS_fnc_moduleLightning"];

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_moduleLightning&oldid=373909>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.16](offline_stub "Category:Introduced with Arma 3 version 1.16")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Modules](offline_stub "Category:Function Group: Modules")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")