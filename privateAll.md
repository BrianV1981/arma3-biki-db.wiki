From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.18") [2.18](offline_stub "Category:Introduced with Arma 3 version 2.18")

Hover & click on the images for description

### Description

Description:
:   Disables the implicit inheritance of local variables, as defined in the parent scope.  
    By default, any local variables defined in a parent scope are available to the lower scope code.  
    After using privateAll, parent scope variables can no longer be accessed implicitly. However, it is still possible to explicitly access parent scope variables using the [import](import "import") command.

Groups:
:   [Variables](offline_stub "Category:Command Group: Variables")

### Syntax

Syntax:
:   privateAll

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   _a [=](a___b) 1;
    _b [=](a___b) 2;
    _c [=](a___b) 3;
    4 <call> {
    // _a, _b and _c from the parent scope are accessible at this point
    <systemChat> <str> [_a, _b, _c]; // prints [1, 2, 3]
    privateAll; // _a, _b and _c from the parent scope can no longer be accessed
    <systemChat> <str> [_a, _b, _c]; // prints [Any, Any, Any]
    <import> ["_a", "_b"]; // _a and _b are now defined as private variables in the current scope; _c is still not defined
    <systemChat> <str> [_a, _b, _c, [_this](Magic_Variables#this)]; // prints [1, 2, Any, 4]
    _a [=](a___b) _a [+](_) 1; // changes the private _a variable in the current scope, but doesn't change the parent scope _a
    };
    <systemChat> <str> _a; // _a is still 1

Example 2:
:   <private> _a [=](a___b) /* ... */;
    <private> _b [=](a___b) /* ... */;
    <private> _c [=](a___b) /* ... */;
    {
    [_x](Magic_Variables#x) <call> {
    privateAll;
    <import> ["_a", "_b"];
    <call> [_this](Magic_Variables#this);
    };
    } <forEach> CustomEventHandlers;

    1. Because of the [import](import "import")-statement, code from CustomEventHandlers can use _a and _b without using [params](params "params") (even if _a and _b were provided via [_this](Magic_Variables#this), which is not the case here).
    2. Code from CustomEventHandlers can only see _a and _b, but no other variables such as _c, [_x](Magic_Variables#x) or [_forEachIndex](Magic_Variables#forEachIndex).
    3. Code from CustomEventHandlers can modify _a and _b (e.g. _a [=](a___b) _b [/](a___b) 2), but only within its own scope (i.e. CustomEventHandlers [#](a_hash_b) (n [+](_) 1) will not see any changes that CustomEventHandlers [#](a_hash_b) n may have made to _a and _b).
    4. The values of _a, _b and _c after the [forEach](forEach "forEach")-loop are guaranteed to be the same as before the [forEach](forEach "forEach")-loop.

    ⚠

    There is one important exception to points 3 and 4: Modifications by reference (e.g. _a <pushBack> 123 where _a is an [Array](Array "Array")) are applied in all scopes. This can be avoided by copying _a before calling the CustomEventHandlers code:
    Show Code

    <private> _a [=](a___b) [/* ... */]; // Note that _a is an array.
    <private> _b [=](a___b) /* ... */;
    <private> _c [=](a___b) /* ... */;
    {
    [_x](Magic_Variables#x) <call> {
    privateAll;
    <import> ["_a", "_b"];
    _a [=](a___b) [+](_)_a; // Copy the array so that the code from CustomEventHandlers can no longer modify the original array.
    <call> [_this](Magic_Variables#this);
    };
    } <forEach> CustomEventHandlers;

### Additional Information

See also:
:   [import](import "import") [private](private "private") [Variables#Scopes](Variables#Scopes "Variables")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=privateAll&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=privateAll&oldid=369773>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 2.18](offline_stub "Category:Introduced with Arma 3 version 2.18")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Variables](offline_stub "Category:Command Group: Variables")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")