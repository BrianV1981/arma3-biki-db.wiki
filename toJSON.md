From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.18") [2.18](offline_stub "Category:Introduced with Arma 3 version 2.18")

Hover & click on the images for description

### Description

Description:
:   Converts data to [JSON](https://en.wikipedia.org/wiki/JSON).

Groups:
:   [Strings](offline_stub "Category:Command Group: Strings")

### Syntax

Syntax:
:   toJSON data

Parameters:
:   data - Only certain [Data Types](Data_Types "Data Types") are supported:

    * [Boolean](Boolean "Boolean") - serialized as JSON boolean
    * [Number](Number "Number") - serialized as JSON number (floating-point)
    * [String](String "String") - serialized as JSON string
    * [Array](Array "Array") - Serialized as JSON array. Unsupported elements (e.g. [Objects](Object "Object")) are converted to JSON null.
    * [HashMap](HashMap "HashMap") - Serialized as JSON object. Only [String](String "String") keys are supported, other keys are ignored. Unsupported values (e.g. [Objects](Object "Object")) are converted to JSON null.
    * [nil](nil "nil") - serialized as JSON null

      ⚠

      The [nil](nil "nil") value can only be passed as a member of an [Array](Array "Array") or [HashMap](HashMap "HashMap"). It cannot be passed directly as the command would simply not execute.

Return Value:
:   [String](String "String") - JSON string

### Examples

Example 1:
:   <private> _result [=](a___b) toJSON ["this", "is", "an", "array"];

    Result:

    ```
    ["this","is","an","array"]
    ```

Example 2:
:   <private> _hashMap [=](a___b) <createHashMap>;
    _hashMap <set> ["bKey", <true>];
    _hashMap <set> ["sKey", "Hello there"];
    _hashMap <set> ["oKey", <player>];
    _hashMap <set> ["nKey", 42];
    _hashMap <set> ["hKey", ["key1", "key2", "yolo"] <createHashMapFromArray> ["General Kenobi", <true>, "Hello it's me"]];
    toJSON _hashMap;

    Result (formatted for readability):

    ```
    {
    	"bKey": true,
    	"sKey": "Hello there",
    	"oKey": null,
    	"nkey": 42,
    	"hKey": {
    		"key1": "General Kenobi",
    		"key2": true,
    		"yolo": "Hello it's me"
    	}
    }
    ```

Example 4:
:   <private> _jsonPlayer [=](a___b) toJSON <player>; // empty string - [Object](Object "Object") is not supported

### Additional Information

See also:
:   [fromJSON](fromJSON "fromJSON") [toString](toString "toString") [str](str "str")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=toJSON&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=toJSON&oldid=370177>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 2.18](offline_stub "Category:Introduced with Arma 3 version 2.18")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: Strings](offline_stub "Category:Command Group: Strings")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")