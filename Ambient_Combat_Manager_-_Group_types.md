From Bohemia Interactive Community

Category: [Arma 2: Editing](offline_stub "Category:Arma 2: Editing")

By default the ACM will select group types from *CfgGroups*, but you may want to use only a number of specific group types.
You have the possibility of overriding the group type database with your own database, by using two functions.

```
// You can pass both actual CfgGroups Config entries or class name Strings.
[<ACM reference | Object>, <types | Array of Configs and / or Strings>] call BIS_ACM_addGroupClassesFunc;
```

```
// Passing an empty types Array will completely disable the custom database and switch back to the default.
[<ACM reference | Object>, <types | Array of Configs and / or Strings>] call BIS_ACM_removeGroupClassesFunc;
```

ⓘ

See [Category:CfgGroups](offline_stub "Category:CfgGroups") for possible group values and config paths.

Rest of the ACM functions: [Ambient Combat Manager - Functions](Ambient_Combat_Manager_-_Functions "Ambient Combat Manager - Functions")

Retrieved from "<https://community.bistudio.com/wiki?title=Ambient_Combat_Manager_-_Group_types&oldid=364477>"

[Category](offline_stub "Special:Categories"):

* [Arma 2: Editing](offline_stub "Category:Arma 2: Editing")