From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.96") [1.96](offline_stub "Category:Introduced with Arma 3 version 1.96")

Hover & click on the images for description

### Description

Description:
:   Returns the person piloting the vehicle. If co-pilot is piloting, co-pilot is returned. If you need current pilot of a UAV or UGV, see [UAVControl](UAVControl "UAVControl") command.

Groups:
:   [Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")

### Syntax

Syntax:
:   currentPilot vehicle

Parameters:
:   vehicle: [Object](Object "Object")

Return Value:
:   [Object](Object "Object") - piloting unit or [objNull](objNull "objNull")

### Examples

Example 1:
:   <if> (currentPilot _vehicle [!=](a____b) <driver> _vehicle) <then>
    {
    <hint> "The pilot is not piloting!";
    };

### Additional Information

See also:
:   [driver](driver "driver") [gunner](gunner "gunner") [commander](commander "commander") [effectiveCommander](effectiveCommander "effectiveCommander") [turretUnit](turretUnit "turretUnit") [UAVControl](UAVControl "UAVControl") [enableCopilot](enableCopilot "enableCopilot")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=currentPilot&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[Killzone_Kid](offline_stub "User:Killzone Kid") - [c](offline_stub "Special:Contributions/Killzone Kid")
:   Posted on Aug 20, 2019 - 23:15 (UTC)
:   To return co-pilot units:

    <private> _fnc_getCoPilots [=](a___b)
    {
    <private> _copilotTurrets [=](a___b) <allTurrets> [_this](Magic_Variables#this) <select> { <getNumber> ([[_this](Magic_Variables#this), [_x](Magic_Variables#x)] <call> <BIS_fnc_turretConfig> [>>](config_greater_greater_name) "isCopilot") [>](a_greater_b) 0 };
    <private> _copilots [=](a___b) _copilotTurrets <apply> { [_this](Magic_Variables#this) <turretUnit> [_x](Magic_Variables#x) };
    _copilots;
    };
    <hint> <str> (heli <call> _fnc_getCoPilots);

Retrieved from "<https://community.bistudio.com/wiki?title=currentPilot&oldid=309146>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 1.96](offline_stub "Category:Introduced with Arma 3 version 1.96")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")