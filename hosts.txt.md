From Bohemia Interactive Community

Categories: [Multiplayer Hints and Tips](offline_stub "Category:Multiplayer Hints and Tips")[Operation Flashpoint: Multiplayer](offline_stub "Category:Operation Flashpoint: Multiplayer")[ArmA: Armed Assault: Multiplayer](offline_stub "Category:ArmA: Armed Assault: Multiplayer")[Arma 2: Multiplayer](offline_stub "Category:Arma 2: Multiplayer")[Arma 3: Multiplayer](offline_stub "Category:Arma 3: Multiplayer")[Take On Helicopters](offline_stub "Category:Take On Helicopters")

The **hosts.txt** file is a special file that lists servers for [Real Virtuality](Real_Virtuality "Real Virtuality") games.  
When the multiplayer option is selected, the game will scan the file and list these servers in the multiplayer interface.

## Supported Games

* [Operation Flashpoint](offline_stub "Category:Operation Flashpoint")
* [ArmA: Armed Assault](offline_stub "Category:ArmA: Armed Assault")
* [Arma 2](offline_stub "Category:Arma 2")
* [Arma 2: Operation Arrowhead](offline_stub "Category:Arma 2: Operation Arrowhead")
* [Take On Helicopters](offline_stub "Category:Take On Helicopters")
* [Arma 3](offline_stub "Category:Arma 3")

## Location

The file has to be manually created in the game's root directory and named **hosts.txt**.

## Format

The content of this file is so that each line is a server, defined as follow:

```
server:port
```

* *server* can be an IPv4 address (e.g 192.168.1.33) or a DNS name (e.g arma3.my-server.com)
* *port* is optional and is set to 2302 by default if it is not defined.

There is no limit to the amount of lines in the file.

## Example

```
192.168.1.33
192.168.1.42:2402
arma3.my-server.com
arma3.my-server.com:2302
```

Retrieved from "<https://community.bistudio.com/wiki?title=hosts.txt&oldid=295577>"

[Categories](offline_stub "Special:Categories"):

* [Multiplayer Hints and Tips](offline_stub "Category:Multiplayer Hints and Tips")
* [Operation Flashpoint: Multiplayer](offline_stub "Category:Operation Flashpoint: Multiplayer")
* [ArmA: Armed Assault: Multiplayer](offline_stub "Category:ArmA: Armed Assault: Multiplayer")
* [Arma 2: Multiplayer](offline_stub "Category:Arma 2: Multiplayer")
* [Arma 3: Multiplayer](offline_stub "Category:Arma 3: Multiplayer")
* [Take On Helicopters](offline_stub "Category:Take On Helicopters")