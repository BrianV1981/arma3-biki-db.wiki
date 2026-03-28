From Bohemia Interactive Community

Category: [Arma Scripting Tutorials](offline_stub "Category:Arma Scripting Tutorials")

🕖

This information is **obsolete** as of Arma 3 v2.02. Reason: For better peformance (faster access and write speeds) you can use [HashMaps](HashMap "HashMap") instead.

A Scripted Database is a simple way to manage information with ingame functions from Bohemia Interactive and has been introduced in [Take On Helicopters](Take_On_Helicopters "Take On Helicopters").
Instead of using file operations it is a semi persistent sqf database. This means that the database is only available during the mission and can be modified with ingame commands.
The downside is that it will be wiped when the mission ends or the game/server crashes. To make the database persistent you can save it periodically to the [profileNamespace](profileNamespace "profileNamespace").

## Functions

A list of all functions which are used to operate the database can be found here: [Database functions](offline_stub "Category:Function Group: Database").
The functions in which you should be interested in are:

* [BIS_fnc_dbValueSet](BIS_fnc_dbValueSet "BIS fnc dbValueSet")
* [BIS_fnc_dbValueReturn](BIS_fnc_dbValueReturn "BIS fnc dbValueReturn")

And to a certain extent:

* [BIS_fnc_dbClassList](BIS_fnc_dbClassList "BIS fnc dbClassList")
* [BIS_fnc_dbClassRemove](BIS_fnc_dbClassRemove "BIS fnc dbClassRemove")
* [BIS_fnc_dbClassReturn](BIS_fnc_dbClassReturn "BIS fnc dbClassReturn")
* [BIS_fnc_dbClassSet](BIS_fnc_dbClassSet "BIS fnc dbClassSet")
* [BIS_fnc_dbImportXML](BIS_fnc_dbImportXML "BIS fnc dbImportXML")
* [BIS_fnc_dbValueList](BIS_fnc_dbValueList "BIS fnc dbValueList")

## Database Creation

There are theoretically three options:

### Empty Array Declaration

The most straightforward option. Simply add TAG_database [=](a___b) []; to any script where you want to declare the database, eg [initServer.sqf](Event_Scripts#initServer.sqf "Event Scripts").

### XML Import

[BIS_fnc_dbImportXML](BIS_fnc_dbImportXML "BIS fnc dbImportXML") can convert the content of an xml file into an array which has the format of a Scripted Database. An xml file can be way easier to read than a nested array. Just keep in mind that you can't modify the xml file from within the game, meaning that once the mission restarts the default database from that file will be loaded and not the database which existed at the end of a mission.

### Config Import

A config can either be [Description.ext](Description.ext "Description.ext") ([mission config](missionConfigFile "missionConfigFile")), the [Campaign Description.ext](Campaign_Description.ext "Campaign Description.ext") ([campaign config](campaignConfigFile "campaignConfigFile")) or an addon's [config.bin/.cpp](Config.cpp_bin_File_Format "Config.cpp/bin File Format") ([global config](configFile "configFile")). The [BIS_fnc_dbImportConfig](BIS_fnc_dbImportConfig "BIS fnc dbImportConfig") function can import the config classes from the config but not the values. This makes this function a bit useless as the same can be achieved with the other options but even better. Writing to the config is also only possible from outside the game and not with commands.

## Database Operation

### Classes And Values

The Scripted Database consists of classes and values. Classes can be identified by the class symbol "#" while the symbol for values is "&". The sole purpose of [BIS_fnc_dbSymbolClass](BIS_fnc_dbSymbolClass "BIS fnc dbSymbolClass") and [BIS_fnc_dbSymbolValue](BIS_fnc_dbSymbolValue "BIS fnc dbSymbolValue") is to return this sign. While the class is followed by an array which contains values, the value is only followed by its content which can be any data type. After the values content might follow another value or the array for that class can end. Here is an example of what the database looks like:

["#PLAYERS", ["#1234", ["&NAME", "Bob", "&KILLS", 20, "&RANK", "Sergent"], ["#5678", ["&NAME", "Davis", "&KILLS", 0, "&RANK", "Private"]]]

Let's format that a bit differently:

[
"#PLAYERS", // The uppermost class containing information about the players
[
"#1234", // An imaginary user id to identify a player without doubt
[
// Following here are some stats that the player has
"&NAME", "Bob",
"&KILLS", 20,
"&RANK", "Sergeant"
],
"#5678",
[
"&NAME", "Davis",
"&KILLS", 0,
"&RANK", "Private"
],
]
]

### Values Access

To get the content of a value you can use the [BIS_fnc_dbValueReturn](BIS_fnc_dbValueReturn "BIS fnc dbValueReturn") function. The first parameter is the database from which the value should be returned.
The second one is the path where the value is located. If the function can not find the specified value you can set a default return value with the third parameter similar to [getVariable](getVariable "getVariable").
The following code displays the rank the player currently has in the database and if no value exists it will mark the player's rank as "PRIVATE":

<private> _puid [=](a___b) <getPlayerUID> <player>;
<private> _rank [=](a___b) [TAG_database, ["players", _puid, "rank"], "PRIVATE"] <call> <BIS_fnc_dbValueReturn>;
<hint> _rank;

If you ever worked with configs then you might notice the similarity between the array and the config paths. This is how you access a config value:

<getText> (<missionConfigFile> [>>](config_greater_greater_name) "Players" [>>](config_greater_greater_name) <getPlayerUID> <player> [>>](config_greater_greater_name) "rank");

So while the config is not editable the database is, which leads us to...

### Values Editing

Values can be edited with the function [BIS_fnc_dbValueSet](BIS_fnc_dbValueSet "BIS fnc dbValueSet"). Continuing with the example from above the player was just promoted and a new rank has to be set in the database (array TAG_database):

<private> _newRank [=](a___b) <rank> <player>;
<private> _puid [=](a___b) <getPlayerUID> <player>;
[TAG_database, ["players", _puid, "rank"], _newRank] <call> <BIS_fnc_dbValueSet>;

The previous database array will be overwritten by the function, see the [set](set "set") command.

Retrieved from "<https://community.bistudio.com/wiki?title=Arma_3:_Scripted_Database&oldid=376300>"

[Category](offline_stub "Special:Categories"):

* [Arma Scripting Tutorials](offline_stub "Category:Arma Scripting Tutorials")