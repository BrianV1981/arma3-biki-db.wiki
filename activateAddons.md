From Bohemia Interactive Community

[![ofpe logo.png](/wikidata/images/thumb/b/b3/ofpe_logo.png/30px-ofpe_logo.png)](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00") [1.00](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00")[![Logo A1 black.png](/wikidata/images/thumb/e/ef/Logo_A1_black.png/30px-Logo_A1_black.png)](offline_stub "Category:Introduced with Armed Assault version 1.00") [1.00](offline_stub "Category:Introduced with Armed Assault version 1.00")[![Logo A2.png](/wikidata/images/thumb/9/97/Logo_A2.png/30px-Logo_A2.png)](offline_stub "Category:Introduced with Arma 2 version 1.00") [1.00](offline_stub "Category:Introduced with Arma 2 version 1.00")[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50") [1.50](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.50")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Activates the listed addons.

Groups:
:   [Mods and Addons](offline_stub "Category:Command Group: Mods and Addons")

### Syntax

Syntax:
:   activateAddons addonsList

Parameters:
:   addonsList: [Array](Array "Array") of [Strings](String "String")

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   activateAddons ["BISOFP"];

### Additional Information

See also:
:   [unitAddons](unitAddons "unitAddons") [activatedAddons](activatedAddons "activatedAddons")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=activateAddons&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

[WGL.Q](offline_stub "User:WGL.Q") - [c](offline_stub "Special:Contributions/WGL.Q")
:   Posted on Jan 21, 2009 - 12:37 (UTC)
:   Be aware that addon's string is the CfgPatches class of the desired addon to preload.

[UNN](offline_stub "User:UNN") - [c](offline_stub "Special:Contributions/UNN")
:   Posted on May 10, 2009 - 11:17 (UTC)
:   This command will activate addons that are referenced via scripts but not included in a missions required addons section. If executed from a configs init event with the [call](call "call") command, it will effectively override a missions required addons, preventing them from being activated (Appears to only happen in multi player).
    To activate the passed addons along with those defined in the mission.sqm, execute the command from a configs init event using [spawn](spawn "spawn") or [execVM](execVM "execVM").

[Sa-Matra](offline_stub "User:Sa-Matra") - [c](offline_stub "Special:Contributions/Sa-Matra")
:   Posted on Jul 03, 2022 - 08:43 (UTC)
:   Here is a handy function to call before you do [createVehicle](createVehicle "createVehicle") or other create* command during missing init scripts, which should activate missing addons without having to worry about re-adding previously added addons.

    fnc_prepareClassAddons [=](a___b) {
    <private> _class [=](a___b) <toLower> [_this](Magic_Variables#this);
    // To avoid double checks
    <if>(<isNil>"var_addonCheckedClasses") <then> {var_addonCheckedClasses [=](a___b) <createHashMap>;};
    <if>(_class <in> var_addonCheckedClasses) <exitWith> {};
    // Finding missing addons
    <private> _needed [=](a___b) <unitAddons> _class <apply> {<toLower> [_x](Magic_Variables#x)};
    <private> _active [=](a___b) <activatedAddons>;
    <private> _missing [=](a___b) _needed <-> (_needed <arrayIntersect> _active);
    <if>(<count> _missing [>](a_greater_b) 0) <then> {
    // Adding everything again, engine will figure it out itself
    _active <append> _missing;
    activateAddons _active;
    };
    var_addonCheckedClasses <set> [_class, _needed];
    };

    Usage would be "Land_BurntGarbage_01_F" <call> fnc_prepareClassAddons.

Retrieved from "<https://community.bistudio.com/wiki?title=activateAddons&oldid=370473>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Operation Flashpoint: Elite version 1.00](offline_stub "Category:Introduced with Operation Flashpoint: Elite version 1.00")
* [Operation Flashpoint: Elite: New Scripting Commands](offline_stub "Category:Operation Flashpoint: Elite: New Scripting Commands")
* [Operation Flashpoint: Elite: Scripting Commands](offline_stub "Category:Operation Flashpoint: Elite: Scripting Commands")
* [ArmA: Armed Assault: Scripting Commands](offline_stub "Category:ArmA: Armed Assault: Scripting Commands")
* [Arma 2: Scripting Commands](offline_stub "Category:Arma 2: Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Mods and Addons](offline_stub "Category:Command Group: Mods and Addons")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")