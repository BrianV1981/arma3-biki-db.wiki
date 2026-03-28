From Bohemia Interactive Community

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.14") [2.14](offline_stub "Category:Introduced with Arma 3 version 2.14")

Hover & click on the images for description

### Description

Description:
:   Create a [HashMap](HashMap "HashMap") with an [Object-Oriented Programming](https://en.wikipedia.org/wiki/Object-oriented_programming) behaviour.  
    Inside a object, Methods (if they are called correctly, either by engine or via [call - Syntax 3](call#Syntax_3 "call")) will have the objects instance inside the [_self](Magic_Variables#self) variable.  
    The Destructor ("#delete" method) will be executed when the last reference to the objects variable gets deleted. (Except when the mission is ended and all variables are deleted at once)  
      
    Inheritance: HashMap objects support a simple form of Inheritance.  
    It behaves similar to the [merge](merge "merge") command with overwriteExisting enabled. Sub-class methods and properties with same name, overwrite their Base-class values.  
    Constructor/Destructor/Clone methods will be merged together and executed in sequence.  
    Flags entry will use overwrite behaviour.

Groups:
:   [HashMap](offline_stub "Category:Command Group: HashMap")

### Syntax

Syntax:
:   createHashMapObject [classDefinition, constructorArguments]

Parameters:
:   classDefinition: [HashMap](HashMap "HashMap") or [Array](Array "Array") of [Arrays](Array "Array"), format [name, value]:
    *name* can be anything like any other [HashMap](HashMap "HashMap"), but it must be a [String](String "String") for it to be used like an OOP object method (see [call - Syntax 3](call#Syntax_3 "call")).  
    Some special values, starting with #, are reserved and expect a specific *value* type (they are all optional):

    * "#create": [Code](Code "Code") - this is the hashmap object's constructor
    * "#clone": [Code](Code "Code") - this is code happening when cloning is done on this hashmap object
    * "#delete": [Code](Code "Code") - this is the hashmap object's destructor. It will always be executed inside [missionNamespace](missionNamespace "missionNamespace").
    * "#str": [Code](Code "Code") - code that is used to evaluate what is displayed when the [str](str "str") function is called on the object - **must** return [String](String "String")
    * "#flags": [Array](Array "Array") of [Strings](String "String") - case-*in*sensitive flags regarding this hashmap object
      + "noCopy": forbids copying, [+](_)_hashMapObject will throw an error
      + "sealed": prevents from adding and removing any keys - key values can still be edited
      + "unscheduled": all methods (including #clone and #create) will be executed in [unscheduled environment](Scheduler#Unscheduled_Environment "Scheduler")
    * "#base": [Array](Array "Array") or [HashMap](HashMap "HashMap") - declaration of base class for inheritance
    * "#type": [String](String "String") - can be used to give a object a "type name", on inheritance types will be merged into an [Array](Array "Array")

    Note that all entries beginning with # are reserved, the engine might use these internally without their use being documented.
:   constructorArguments: [Anything](Anything "Anything") - (Optional, default [Nothing](Nothing "Nothing")) passed as [_this](Magic_Variables#this) argument to the "#create" method.

Return Value:
:   [HashMap](HashMap "HashMap")

### Examples

Example 1:
:   <private> _declaration [=](a___b) [
    ["#flags", ["sealed"]],
    ["#create", { <hint> "Hello!" }],
    ["#clone", { <hint> "We were copied!" }],
    ["#delete", { <hint> "Goodbye" }],
    ["#str", { "My HashMap Object" }],
    ["Method", { <hint> "Method has been called" }]
    ];
    <private> _hashMapObject [=](a___b) createHashMapObject [_declaration]; // hints "Hello!"
    _hashMapObject <call> ["Method"]; // hints "Method has been called"
    <hint> <str> _hashMapObject; // hints "My HashMap Object"
    <private> _shallowCopy [=](a___b) _hashMapObject; // no hint
    <private> _deepCopy [=](a___b) [+](_)_hashMapObject; // hints "We were copied!"
    // at the end of the scope, _hashMapObject is deleted and hints "Goodbye"

Example 2:
:   Inheritance constructor/destructor/copy orderings:

    <private> _animalDeclaration [=](a___b) [
    ["#type", "IAnimal"],
    ["#create", { <systemChat> "Animal Init" }],
    ["#clone", { <systemChat> "Animal Copied" }],
    ["#delete", { <systemChat> "Animal Bye" }]
    ];
    <private> _pigDeclaration [=](a___b) [
    ["#base", _animalDeclaration],
    ["#type", "Pig"],
    ["#create", { <systemChat> "Pig Init" }],
    ["#clone", { <systemChat> "Pig Copied" }],
    ["#delete", { <systemChat> "Pig Bye" }]
    ];
    <private> _smolPigDeclaration [=](a___b) [
    ["#base", _pigDeclaration],
    ["#type", "SmolPig"],
    ["#create", { <systemChat> "SmolPig Init" }],
    ["#clone", { <systemChat> "Smol Copied" }],
    ["#delete", { <systemChat> "Smol Bye" }]
    ];
    <private> _smolPigInstance [=](a___b) createHashMapObject [_smolPigDeclaration]; // prints "Animal Init", "Pig Init", "SmolPig Init"
    <private> _copy [=](a___b) [+](_)_smolPigInstance; // prints "Animal Copied", "Pig Copied", "SmolPig Copied"
    _copy [=](a___b) <nil>; // prints "SmolPig Bye", "Pig Bye", "Animal Bye"

Example 3:
:   Inheritance type checking:

    <private> _animalDeclaration [=](a___b) [
    ["#type", "IAnimal"],
    ["FurType", { "None" }] // default implementation
    ];
    <private> _pigDeclaration [=](a___b) [
    ["#base", _animalDeclaration],
    ["#type", "Pig"],
    ["FurType", { "Bristles" }] // override the base class method
    ];
    <private> _catDeclaration [=](a___b) [
    ["#base", _animalDeclaration],
    ["#type", "Cat"],
    ["FurType", { "Hair" }] // override the base class method
    ];
    <private> _instance [=](a___b) createHashMapObject [<selectRandom> [_pigDeclaration, _catDeclaration]];
    <if> ("IAnimal" <in> (_instance <get> "#type")) <then> // check if a object instance is or inherits from a specific type
    {
    _instance <call> ["FurType"]; // now that we know it implements IAnimal, we know that "FurType" method will be present
    };

Example 4:
:   Destructor:

    <private> _temporaryVehicle [=](a___b) [
    ["#create", {
    <params> ["_vehicleType", "_vehiclePos", "_lifetimeSeconds"]; // handle constructor arguments
    <private> _newVehicle [=](a___b) _vehicleType <createVehicle> _vehiclePos;
    [_self](Magic_Variables#self) <set> ["MyVehicle", _newVehicle]; // Store the vehicle inside the object for later
    // because _self is passed as parameter, it will be referenced by the spawned script until it ends.
    [_lifetimeSeconds, [_self](Magic_Variables#self)] <spawn> { <params> ["_lifetimeSeconds", "_self"]; <sleep> _lifetimeSeconds; };
    }],
    ["#delete", {
    <deleteVehicle> ([_self](Magic_Variables#self) <get> "MyVehicle"); // delete the vehicle when we go away
    }],
    ["MyVehicle", <objNull>] // placeholder, this is not needed
    ];
    // create a temporary RoadCone, at player position, that will delete itself after 5 seconds.
    createHashMapObject [_temporaryVehicle, ["RoadCone_F", <getPos> <player>, 5]];

### Additional Information

See also:
:   [call](call "call") [createHashMap](createHashMap "createHashMap")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=createHashMapObject&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=createHashMapObject&oldid=377952>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 3 version 2.14](offline_stub "Category:Introduced with Arma 3 version 2.14")
* [Arma 3: New Scripting Commands](offline_stub "Category:Arma 3: New Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: HashMap](offline_stub "Category:Command Group: HashMap")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")