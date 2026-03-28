From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.20") [1.20](offline_stub "Category:Introduced with Arma 3 version 1.20")

Hover & click on the images for description

### Description

Description:
:   Advanced hint call, creates hint itself.  
    This function gets parameters from variable **BIS_fnc_advHint_hint** in format [class, fullText, shortText, shortDur, shortHideCond, fullDur, fullHideCond, showFull, sound]:

    * class: [String](String "String") - class of hint
    * fullText: [String](String "String") - structured text of full hint
    * shortText: [String](String "String") - structured text of short hint
    * shortDur: [Number](Number "Number") - duration of short hint in seconds
    * hideCond: [String](String "String") - condition for hiding of short hint (default: "false")
    * fullDur: [Number](Number "Number") - duration of full hint in seconds
    * fullHideCond: [String](String "String") - condition for hiding of full hint (default: "false")
    * showFull: [Boolean](Boolean "Boolean") - true shows directly full hint (default: [false](false "false"))
    * sound: [Boolean](Boolean "Boolean") - true for using of sound (default: [true](true "true"))

Execution:
:   [call](call "call")

Groups:
:   [GUI](offline_stub "Category:Function Group: GUI")

### Syntax

Syntax:
:   fullText call BIS_fnc_advHintCall

Parameters:
:   fullText: [Boolean](Boolean "Boolean") - [true](true "true") to show full text, [false](false "false") to only show small hint notification

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   <false> <call> BIS_fnc_advHintCall;

### Additional Information

See also:
:   [BIS_fnc_advHint](BIS_fnc_advHint "BIS fnc advHint") [BIS_fnc_advHintFormat](BIS_fnc_advHintFormat "BIS fnc advHintFormat") [BIS_fnc_advHintArg](BIS_fnc_advHintArg "BIS fnc advHintArg")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=BIS_fnc_advHintCall&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=BIS_fnc_advHintCall&oldid=363987>"

[Categories](offline_stub "Special:Categories"):

* [Functions](offline_stub "Category:Functions")
* [Introduced with Arma 3 version 1.20](offline_stub "Category:Introduced with Arma 3 version 1.20")
* [Arma 3: New Functions](offline_stub "Category:Arma 3: New Functions")
* [Arma 3: Functions](offline_stub "Category:Arma 3: Functions")
* [Function Group: GUI](offline_stub "Category:Function Group: GUI")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")