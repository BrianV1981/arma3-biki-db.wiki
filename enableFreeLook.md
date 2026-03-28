From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.22") [2.22](offline_stub "Category:Introduced with Arma 3 version 2.22")

Hover & click on the images for description

### Description

Description:
:   Enables or disables the freelook toggle (2x Alt)

Groups:
:   [Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")

### Syntax

Syntax:
:   enableFreeLook enable

Parameters:
:   [Boolean](Boolean "Boolean") - enable or disable the toggle

Return Value:
:   [Boolean](Boolean "Boolean") - Previous state

### Examples

Example 1:
:   enableFreeLook <true>;

Example 2:
:   // a function to get the current state without making changes
    <private> _fnc_isFreeLookToggled [=](a___b)
    {
    <private> _oldState [=](a___b) enableFreeLook <true>; // enable temporarily; get state
    enableFreeLook _oldState;
    _oldState; // return the state
    };
    <private> _isFreeLookToggled [=](a___b) <call> _fnc_isFreeLookToggled;
    // a function to toggle the state
    <private> _fnc_toggleFreeLook [=](a___b)
    {
    enableFreeLook [!](__a)enableFreeLook <false>;
    };
    <call> _fnc_toggleFreeLook; // toggle it (if enabled->disable it, and vice versa)

### Additional Information

See also:
:   [freeLook](freeLook "freeLook")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=enableFreeLook&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=enableFreeLook&oldid=378222>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 2.22](offline_stub "Category:Introduced with Arma 3 version 2.22")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Object Manipulation](offline_stub "Category:Command Group: Object Manipulation")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")