From Bohemia Interactive Community

(Redirected from [Arma 3 Dynamic Groups](index "Arma 3 Dynamic Groups"))  

Categories: [Arma 3: Editing](offline_stub "Category:Arma 3: Editing")[Introduced with Arma 3 version 1.42](offline_stub "Category:Introduced with Arma 3 version 1.42")

[![Dynamic Groups](/wikidata/images/thumb/a/a2/arma3_DynamicGroups.jpg/300px-arma3_DynamicGroups.jpg)](offline_stub)

Dynamic Groups

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.42") [1.42](offline_stub "Category:Introduced with Arma 3 version 1.42")

## Installation

To add the Dynamic Groups functionality to your mission do the following steps:

Create a file in the mission root directory named [initServer.sqf](Event_Scripts#initServer.sqf "Event Scripts") (if you don't have it there already).
This file is executed only on the server, when the mission starts.

Into this file, copy & paste one of these two lines to make the server initialise the Dynamic Groups framework:

["Initialize"] <call> <BIS_fnc_dynamicGroups>; // initialises the Dynamic Groups framework
// or
["Initialize", [<true>]] <call> <BIS_fnc_dynamicGroups>; // initialises the Dynamic Groups framework and groups led by a player at mission start will be registered

Create another file in the mission root directory named [initPlayerLocal.sqf](Event_Scripts#initPlayerLocal.sqf "Event Scripts") (if you don't have it there already).
This file is executed only by machines which have a human player when the mission starts (every machine but a dedicated server or a [headless client](Arma_3__Headless_Client "Arma 3: Headless Client") - see [hasInterface](hasInterface "hasInterface")).

Into this file, copy & paste one of these two lines to make a client/player initialise the Dynamic Groups framework:

["InitializePlayer", [<player>]] <call> <BIS_fnc_dynamicGroups>; // initialises the player/client side Dynamic Groups framework
// or
["InitializePlayer", [<player>, <true>]] <call> <BIS_fnc_dynamicGroups>; // initialises the player/client side Dynamic Groups framework and registers the player group

## Dynamic Groups Interface Access

The Dynamic Groups interface is tied to the **TeamSwitch** action, and its default keybind is `U`.

## Additional Functionality

If you would like to register a group manually (same as a player clicking the **CREATE** button in the UI) use **RegisterGroup**.
Please note that the leader you pass must be the actual leader of the given group, for example:

<if> (<isServer>) <then>
{
<private> _group [=](a___b) <group> <player>;
<private> _leader [=](a___b) <leader> _group;
<private> _data [=](a___b) [<nil>, "Awesome Group", <false>]; // [<Insignia>, <Group Name>, <Private>]
["RegisterGroup", [_group, _leader, _data]] <call> <BIS_fnc_dynamicGroups>;
};

ⓘ

See [BIS_fnc_dynamicGroups](BIS_fnc_dynamicGroups "BIS fnc dynamicGroups") in the Functions Viewer for more sub-functions and their parameters.

Retrieved from "<https://community.bistudio.com/wiki?title=Arma_3:_Dynamic_Groups&oldid=341445>"

[Categories](offline_stub "Special:Categories"):

* [Arma 3: Editing](offline_stub "Category:Arma 3: Editing")
* [Introduced with Arma 3 version 1.42](offline_stub "Category:Introduced with Arma 3 version 1.42")