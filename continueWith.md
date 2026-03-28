From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.02") [2.02](offline_stub "Category:Introduced with Arma 3 version 2.02")

Hover & click on the images for description

### Description

Description:
:   Skips the current loop iteration, continues with the next one and returns the given value.

Groups:
:   [Program Flow](offline_stub "Category:Command Group: Program Flow")

### Syntax 1

Syntax:
:   continueWith return

Parameters:
:   return: [Anything](Anything "Anything") - value to be returned when iteration is skipped

Return Value:
:   [Anything](Anything "Anything")

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.22") [2.22](offline_stub "Category:Introduced with Arma 3 version 2.22")

### Syntax 2

Syntax:
:   scriptHandle continueWith code

Parameters:
:   scriptHandle: [Script Handle](Script_Handle "Script Handle")
:   code: [Code](Code "Code") - Code to execute once the [Promise](Script_Handle#Promise_Handles "Script Handle") has completed. The code will be executed in [Unscheduled Environment](Scheduler#Unscheduled_Environment "Scheduler").

Return Value:
:   [Nothing](Nothing "Nothing")

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.22") [2.22](offline_stub "Category:Introduced with Arma 3 version 2.22")

### Syntax 3

Syntax:
:   scriptHandle continueWith [code, args]

Parameters:
:   scriptHandle: [Script Handle](Script_Handle "Script Handle")
:   code: [Code](Code "Code") - Code to execute once the [Promise](Script_Handle#Promise_Handles "Script Handle") has completed. The code will be executed in [Unscheduled Environment](Scheduler#Unscheduled_Environment "Scheduler").
:   args: [Anything](Anything "Anything") - Arguments passed into code in _thisArgs variable

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   // results in [2, "TEST", 4]
    <private> _result [=](a___b) [1, 2, 3] <apply> {
    <if> ([_x](Magic_Variables#x) [==](a____b) 2) <then> {
    continueWith "TEST";
    } <else> {
    [_x](Magic_Variables#x) [+](_) 1;
    };
    };

### Additional Information

See also:
:   [continue](continue "continue") [break](break "break") [breakWith](breakWith "breakWith")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=continueWith&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=continueWith&oldid=378202>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 2.02](offline_stub "Category:Introduced with Arma 3 version 2.02")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Program Flow](offline_stub "Category:Command Group: Program Flow")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")