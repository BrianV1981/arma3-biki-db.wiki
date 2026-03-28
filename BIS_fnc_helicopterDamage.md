From Bohemia Interactive Community

[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Handling EH-based helicopter damage, event handler in question being [Da*mm*aged](Arma_3__Event_Handlers#Dammaged "Arma 3: Event Handlers")[sic](offline_stub "Template:sic").

    ⓘ

    Executed script is:

    helicopter <execVM> "hsim\air_h\data\scripts\main_rotor_destruction.sqf";

    helicopter rotor status can be found via variable **HSim_mainRotorDestroyed**:

    _isRotorDestroyed [=](a___b) helicopter <getVariable> ["HSim_mainRotorDestroyed", <false>];

Execution:
:   [call](call "call")

Groups:
:   [Helicopters](offline_stub "Category:Function Group: Helicopters")

### Syntax

Syntax:
:   [helicopter, selection, damage] call BIS_fnc_helicopterDamage

Parameters:
:   helicopter: [Object](Object "Object")
:   selection: [String](String "String") - name of the helicopter selection receiving damage. Must be "main rotor"
:   damage: [Number](Number "Number") - *selection'*s damage. Will only trigger effects if *damage* > 0.999

Return Value:
:   [Boolean](Boolean "Boolean") - [true](true "true") when done

### Examples

Example 1:
:   myHelicopter <addEventHandler> ["Dammaged", { [_this](Magic_Variables#this) <call> BIS_fnc_helicopterDamage; }];

### Additional Information

See also:
:   *[See also needed](offline_stub "Category:Maintenance/RV/See also needed")*

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_helicopterDamage&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_helicopterDamage&oldid=370866>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Take On Helicopters version 1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")
* [Take On Helicopters: New Functions](offline_stub "Category:Take On Helicopters: New Functions")
* [Take On Helicopters: Functions](offline_stub "Category:Take On Helicopters: Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: Helicopters](offline_stub "Category:Function Group: Helicopters")

Hidden categories:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")
* [Maintenance/RV/See also needed](offline_stub "Category:Maintenance/RV/See also needed")