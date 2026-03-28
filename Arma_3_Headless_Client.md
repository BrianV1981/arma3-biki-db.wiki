From Bohemia Interactive Community

(Redirected from [Arma 3 Headless Client](index "Arma 3 Headless Client"))  

Categories: [Arma 3: Tutorials](offline_stub "Category:Arma 3: Tutorials")[Arma 3: Multiplayer](offline_stub "Category:Arma 3: Multiplayer")

* Headless Client is used to offload AI calculations from the server instance
* Headless Client is integrated into game client and dedicated server executable (Windows and Linux, use -client parameter)
* The server doesn't allow arbitrary connections from headless clients if you do not define the headless clients IPs in the **server.cfg**, the below value defines accepted IP Addresses from Headless Clients.

Multiple Connections and Addresses are allowed in the case of more than one Headless Client

```
headlessClients[] = { "xxx.xxx.xxx.xxx", ... };
```

Additionally to define clients with *unlimited* bandwidth and *nearly no latency* you must include theirs IPs in the **server.cfg** too:

```
localClient[] = { "127.0.0.1", ... };
```

* Missions need to be changed a little to support headless clients:
  + extract AI to separate AI script
  + edit init.sqf to execute an extracted AI on headless client
  + place headless client unit
* in scripts the headless clients may be identified by its name, multiple headless clients are supported

Headless Clients are rather similar to players:

* The [Array](Array "Array") returned by the [allPlayers](allPlayers "allPlayers") command also contains Headless Clients.
* The [player](player "player") command returns the Headless Client Entity on the Headless Client's machine.
* Using [isPlayer](isPlayer "isPlayer") with a Headless Client Entity returns [true](true "true") if a Headless Client is connected to the corresponding slot.
* Headless Clients execute [init.sqf](Event_Scripts#init.sqf "Event Scripts") and [initPlayerLocal.sqf](Event_Scripts#initPlayerLocal.sqf "Event Scripts").
* Headless Clients trigger [initPlayerServer.sqf](Event_Scripts#initPlayerServer.sqf "Event Scripts").

## Spawning the AI

1. Add a **Headless Client** entity to the mission:
   1. Add a player unit
   2. Then you can insert a Headless Client unit: `SIDE: Game Logic, CLASS: Virtual Entities, UNIT: Headless Client, CONTROL: Playable, NAME: somename`
   3. Don't forget to set NAME property, it is necessary for the Headless Client to work correctly. The name can also be used to identify Headless Clients in scripts (by checking it against [player](player "player")).
   4. Each Headless Client unit will add one Headless Client slot - missions may contain multiple Headless Client units
2. Create a script that will spawn AI (in the examples below we will use "init_HC.sqf"). To execute it on the Headless Client you have the two following options.

   Execute the script at mission start

   * This method will make your mission spawn the AI **only if** a Headless Client is present. However it is the most simple to set up.
   1. Add the following to the beginning of [init.sqf](Event_Scripts#init.sqf "Event Scripts"):

      <if> ([!](__a)<hasInterface> [&&](a____b) [!](__a)<isServer>) <then>
      {
      <execVM> "init_HC.sqf";
      };

   Execute the script via a mission parameter

   * If you intend to share your mission this method is more desirable as it means players do not need a Headless Client to play it.
   1. First define a [function](Arma_3__Functions_Library "Arma 3: Functions Library") to be used to run the headless client script file. Here's what it should look like in [description.ext](Description.ext "Description.ext"):

      ```
      class cfgFunctions
      {
      	class myTag
      	{
      		class myCategory
      		{
      			class myFunction {};
      		};
      	};
      };
      ```

      The reason we want to define a function is because it can be used within the mission parameter framework to execute the AI spawning script as soon as possible while still allowing the mission to reliably work with or without a headless client.
   2. Add the following code to your function:

      <if> (([_this](Magic_Variables#this) <select> 0) [==](a____b) 1) <then>
      { // Run on the HC only
      <if> [!](__a)(<isServer> <or> <hasInterface>) <then>
      {
      <execVM> "init_HC.sqf";
      };
      } <else> {
      // Run on the server only
      <if> (<isServer>) <then>
      {
      <execVM> "init_HC.sqf";
      };
      };

      This code will be passed the value of the mission parameter defined in the next step, which is where the magic variable _this comes from. It executes the AI spawning script based on the value of the parameter and whether the local machine is the server or a headless client.
   3. Finally define a [mission parameter](Mission_Parameters "Mission Parameters") that players can use to enable/disable use of the headless client. Here's what it should look like in [description.ext](Description.ext "Description.ext"):

      ```
      class params
      {
      	class headlessClient
      	{
      		title = "Headless Client";
      		texts[] = {"Disabled","Enabled"};
      		values[] = {0, 1};
      		default = 0;
      		function = "myTag_fnc_myFunction";
      		isGlobal = 1;
      	};
      };
      ```

The two important values here are "function" and "isGlobal". The function value must correspond to the name of the function defined in step 1. The isGlobal value must be set to 1 so that the function is ran by all machines. This means that the function is executed on any headless clients as well as the server so that it can decide where it is suitable to execute the AI spawning script (based on the value of the parameter).

1. Repeat step 1 for the amount of Headless Clients your mission is designed to use. For multiple you must use the NAME property from step 1 to identify them individually within init_HC.sqf

## Server

1. add headless client IP address into server.cfg (you can use more than one address):

   ```
   headlessClients[] = { "xxx.xxx.xxx.xxx", "xxx.xxx.xxx.xxx", "xxx.xxx.xxx.xxx" };
   ```
2. to run Arma 3 Dedicated Server use one of these commands:`Windows: arma3server.exe -config=server.cfg  
   Windows: arma3.exe -server -config=server.cfg  
   Linux: arma3server -config=server.cfg`

## Headless Client

1. to run Arma 3 Headless Client use one of these commands:`Windows: arma3server.exe -client -connect=xxx.xxx.xxx.xxx -password=yourpass  
   Windows: arma3.exe -client -connect=xxx.xxx.xxx.xxx -password=yourpass  
   Linux: arma3server -client -connect=xxx.xxx.xxx.xxx -password=yourpass`
2. your client will be automatically connected to a free headless client slot
3. you can run arbitrary number of headless clients on the same machine

## Overview of running options

* Main game executable (Windows only)`arma3.exe  
  arma3.exe -server  
  arma3.exe -client`
* Windows server executable`arma3server.exe  
  arma3server.exe -client`
* Linux server executable`arma3server  
  arma3server -client`

## Mods

Headless Clients are excluded from signature verification, therefore any mod can be used with the "-mod=" option.

"-serverMod=" does not work when used alongside "-client".

## GUI

* Headless clients can be seen in the Role assignment display when creating a MP game
  + If you are admin (host)
    - You will see HCs listed in the Players list on the right
    - You will see a category called Virtual (it can contain both Zeus and HCs) on the left
    - Note: HCs are automatically assigned to their slots
  + If you are normal player
    - You won't see any HCs anywhere
    - You won't see any Virtual category (if the mission contains Zeus then there will be Zeus category)
* In-game UI
  + HCs are listed with other players only if you are admin (map, tasks, kill statistics, ...)

## See Also

* [Arma 3: Server Config File](Arma_3__Server_Config_File "Arma 3: Server Config File")
* [Headless Client Guide by Monsoon](https://www.dropbox.com/s/1n5a8entg3hvj5z/A3_hc_tutorial.pdf?dl=0)

Retrieved from "<https://community.bistudio.com/wiki?title=Arma_3:_Headless_Client&oldid=352522>"

[Categories](offline_stub "Special:Categories"):

* [Arma 3: Tutorials](offline_stub "Category:Arma 3: Tutorials")
* [Arma 3: Multiplayer](offline_stub "Category:Arma 3: Multiplayer")