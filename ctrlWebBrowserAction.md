From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.20") [2.20](offline_stub "Category:Introduced with Arma 3 version 2.20")

[LALocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")[LELocal](Multiplayer_Scripting#Locality "Multiplayer Scripting")

Hover & click on the images for description

### Description

Description:
:   Executes an action on a WebBrowser control. The type of parameters depends on the action type. Possible Actions are:

    | Action | Parameter | Result | Description |
    | --- | --- | --- | --- |
    | OpenDevConsole | None | [Nothing](Nothing "Nothing") | Opens a Chrome Developer console for this browser, in a external window. (Only available if -debug start parameter is set) |
    | ExecJS | [String](String "String") | [Nothing](Nothing "Nothing") | Executes Javascript code inside the currently loaded page. |
    | JSDialogResponse | [Boolean](Boolean "Boolean") | [Nothing](Nothing "Nothing") | Respond to a Javascript alert() or confirm(), after triggered by "JSDialog" Eventhandler |
    | OpenDataAsURL | [String](String "String") | [Nothing](Nothing "Nothing") | Displays provided data in browser. This can be used to load HTML from a file and display it in the Browser window. |
    | LoadFile | [String](String "String") | [Nothing](Nothing "Nothing") | Loads file into browser (Equivalent to ["OpenDataAsURL", loadFile "filePathHere"])  _ctrl ctrlWebBrowserAction ["LoadFile", "z\mod\file.html"] is equivalent to _ctrl [ctrlSetURL](ctrlSetURL "ctrlSetURL") "file://z/mod/file.html" |
    | ToBase64 | [String](String "String") | [String](String "String") | Encodes the input string into Base64 (This also works with [controlNull](controlNull "controlNull")) |
    | FromBase64 | [String](String "String") | [String](String "String") | Decodes the input Base64 string (This also works with [controlNull](controlNull "controlNull")) |
    | Deflate | [String](String "String") | [String](String "String") | Compresses the input and returns a Base64 Deflate compressed output with ZLib header (This also works with [controlNull](controlNull "controlNull")) |
    | Inflate | [String](String "String") | [String](String "String") | Takes Base64 encoded, Deflate compressed input data and returns the decompressed output (This also works with [controlNull](controlNull "controlNull")). Output is limited to 1Megabyte. Equivalent Javascript code: is <https://gist.github.com/asidko/9c7064027039411a11323eaf7d8ea2a4#file-gzip-js-L12> but replace 'gzip' with 'deflate' |
    | StopBrowser |  |  | Freezes the currently displayed image (the same image will keep being displayed). Closes the browser and free's all resources of it. This is useful if the Browser is only used to generate a static element and it doesn't need to keep updating it. It saves CPU and Memory resources. |
    | ResumeBrowser |  |  | Unfreezes the browser, and loads the currently set URL (Either that was set before StopBrowser, or which has been set while the browser was paused). Note that when unfreezing, the browser may show one or two black frames while the page is loading. For seemless transition from Paused/Resumed state, you can use a ui2texture and not send any displayUpdate's to it until you consider the resumed browser to be ready. |

Groups:
:   [GUI Control](offline_stub "Category:Command Group: GUI Control")

### Syntax

Syntax:
:   control ctrlWebBrowserAction [Action, ...]

Parameters:
:   control: [Control](Control "Control")
:   Action: [String](String "String")

Return Value:
:   [Nothing](Nothing "Nothing")

### Examples

Example 1:
:   _control ctrlWebBrowserAction ["OpenDataAsURL", <loadFile> "example.html"];

### Additional Information

See also:
:   [ctrlURL](ctrlURL "ctrlURL") [menuSetURL](menuSetURL "menuSetURL")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=ctrlWebBrowserAction&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=ctrlWebBrowserAction&oldid=373181>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 2.20](offline_stub "Category:Introduced with Arma 3 version 2.20")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: GUI Control](offline_stub "Category:Command Group: GUI Control")
* [Scripting Commands: Local Effect](offline_stub "Category:Scripting Commands: Local Effect")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")