From Bohemia Interactive Community

Categories: [Introduced with Arma 3 version 1.54](offline_stub "Category:Introduced with Arma 3 version 1.54")[Real Virtuality File Formats](offline_stub "Category:Real Virtuality File Formats")[ArmA: Armed Assault: Addon Configuration](offline_stub "Category:ArmA: Armed Assault: Addon Configuration")[Arma 3: Editing](offline_stub "Category:Arma 3: Editing")

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.54") [1.54](offline_stub "Category:Introduced with Arma 3 version 1.54")

**Meta.cpp** file contains additional information about mods published on Steam Workshop.
This file is automatically created when a mod is published by [Arma 3: Publisher](Arma_3__Publisher "Arma 3: Publisher") to Steam Workshop.

### Attributes

meta.cpp attributes

| Key | Required | Meaning |
| --- | --- | --- |
| protocol | Yes | Version of meta.cpp file content. |
| publishedId | No | Steam Workshop identifier for the mod. If this id is filled in on a server, [Arma 3: Launcher](Arma_3__Launcher "Arma 3: Launcher") set up this mod when user connects to that server. |
| name | No | Steam Workshop item name. |
| timestamp | No | Time of last mod update in [.NET Framework ticks time format](https://docs.microsoft.com/en-us/dotnet/api/system.datetime.tobinary?view=netcore-3.1) (10,000 ticks = 1 millisecond). |
| hashOverride | No | Mod hash override that is send by the server to the client instead of the hash calculated from real mod. The override hash can be calculated by [ModHashCalculator](ModHashCalculator "ModHashCalculator"). |

### Example

```
/// Version of meta.cpp content
protocol = 1;

/// Steam Workshop item id
publishedid = 123456790;

/// Steam Workshop item name
name = "Splendid mod";

/// Time of last update of the Steam Workshop Item (in .NET Framework time format)
timestamp = 9876432101234567890;

/// Mod hash that is send by the server to the client instead of calculated hash)
hashOverride = 1234567890;
```

Retrieved from "<https://community.bistudio.com/wiki?title=Arma_3:_meta.cpp&oldid=373435>"

[Categories](offline_stub "Special:Categories"):

* [Introduced with Arma 3 version 1.54](offline_stub "Category:Introduced with Arma 3 version 1.54")
* [Real Virtuality File Formats](offline_stub "Category:Real Virtuality File Formats")
* [ArmA: Armed Assault: Addon Configuration](offline_stub "Category:ArmA: Armed Assault: Addon Configuration")
* [Arma 3: Editing](offline_stub "Category:Arma 3: Editing")