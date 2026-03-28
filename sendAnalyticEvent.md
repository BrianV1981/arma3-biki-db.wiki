From Bohemia Interactive Community

[![argo-logo.png](/wikidata/images/thumb/1/1e/argo-logo.png/30px-argo-logo.png)](offline_stub "Category:Introduced with Argo version 1.00") [1.00](offline_stub "Category:Introduced with Argo version 1.00")

Hover & click on the images for description

### Description

Description:
:   Generates new analytics events with given values, acceptable value types are string, scalar and bool.

Multiplayer:
:   ⓘ

    Analytics are reserved to official server instances (server or client).

Groups:
:   [Argo](offline_stub "Category:Command Group: Argo")

### Syntax

Syntax:
:   sendAnalyticEvent [eventName, keyValuePairs]

Parameters:
:   eventName: [String](String "String") - *unknown possible values*
:   keyValuePairs: [Array](Array "Array") with [key, value]

    * key: [String](String "String") - entry's name
    * value: [String](String "String"), [Number](Number "Number"), [Boolean](Boolean "Boolean") or [Array](Array "Array") - entry's value; if an [Array](Array "Array"), inserts its content at the end of *keyValuePairs*; if any other [Data Type](Data_Types "Data Types"), it is ignored

Return Value:
:   [Boolean](Boolean "Boolean") - [true](true "true") when done (not if the analytics were sent), [false](false "false") if the provided array is wrong

### Examples

Example 1:
:   <if> (<onOfficialServer>) <then>
    {
    sendAnalyticEvent ["EventName", ["key1", <false>], ["key2", 1], ["key3", "two"]];
    };

### Additional Information

See also:
:   [onOfficialServer](onOfficialServer "onOfficialServer") [sendCloudRequest](sendCloudRequest "sendCloudRequest") [sendCloudRequestClient](sendCloudRequestClient "sendCloudRequestClient") [sendCloudRequestServer](sendCloudRequestServer "sendCloudRequestServer")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=sendAnalyticEvent&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=sendAnalyticEvent&oldid=377899>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Argo version 1.00](offline_stub "Category:Introduced with Argo version 1.00")
* [Argo: New Scripting Commands](offline_stub "Category:Argo: New Scripting Commands")
* [Argo: Scripting Commands](offline_stub "Category:Argo: Scripting Commands")
* [Command Group: Argo](offline_stub "Category:Command Group: Argo")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")