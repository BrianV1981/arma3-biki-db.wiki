From Bohemia Interactive Community

(Redirected from [Modfolders](index "Modfolders"))  

Categories: [ArmA: Armed Assault: Tips](offline_stub "Category:ArmA: Armed Assault: Tips")[Startup Parameters](offline_stub "Category:Startup Parameters")

[![Arma 3](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/48px-Arma_3_logo_black.png)](offline_stub "Arma 3")

While most of the following information is still valid for Arma 3, it is recommended to use the [Arma 3: Launcher](Arma_3__Launcher "Arma 3: Launcher") for mod management.

Custom **mod folders** is a concept that was introduced with Operation Flashpoint. It allows addon makers and players to completely change most aspects of the game.
They were introduced with the release Operation Flashpoint: Resistance, which also became the first total conversion.

ⓘ

It has become a common practice to start mod folder names with a "@" in front of the name to distinguish them from other files in the Arma directory. However, this is '*optional*.

[![150](/wikidata/images/2/27/A3_Adding_Mod_Folders.jpg)](offline_stub "150")

### Making it Work

To load and use a mod folder it has to be added to the game's  [Startup Parameters](offline_stub "Category:Startup Parameters") "-mod".
This is done by creating a new executable shortcut and editing the startup parameters.

If for example you are trying to load a mod named @test the startup command might look like this:

C:\Program Files\Codemasters\OperationFlashpoint\FLASHPOINTRESISTANCE.EXE" -mod=@test

To load several mods separate their names with the "**;**" character.  
C:\Program Files\Codemasters\OperationFlashpoint\FLASHPOINTRESISTANCE.EXE" -mod=@test;@test2

### How it Works

The "-mod" parameter defines a path the engine will use to load data files when loading the game.

⚠

If running Operation Flashpoint, it is important to remember that the *RES* mod will automatically be added first to the list of mod folders.

A mod folder can contain all the data that your Arma install folder can contain. This includes missions, campaigns, and addons subfolders, etc.
The most common use of mod folders is to organize addon .pbo files.

### Addon Mod Folders

Since most players today have a very large number of extra addons installed it has become a common practice to divide them into addon mod folders.
The benefit of this practice is that the engine only has to load the addons in the mod folders specified by the player, lowering memory usage significantly.
To create an addon mod folder simple pick a name and create the directories "@myname\Addons\" in the game's directory.
Next place all addons you want in this mod folder into this directory and add "@myname" to your "-mod" list when these addons are needed.

To make this easier you might wish to create several shortcuts loading different mod folders.

The main drawback of this technique is that it is hard for other players in multiplayer games to know what kind of changes you are playing with as mod folders can be used to make beneficial configuration changes to the game, in other words cheat.

### Conflicting Addons / Addon Load Order

Since Armed Assault, it is possible for addons to modify classes in other addons, including those in the game's core "addons". If the user installs two addons that try to modify the same property of a given class (for example, the model property of the basic soldier class), then obviously both addons can not work as intended (together in the same install, that is).

In these cases, there is almost nothing that the user can do to determine which addon takes "priority". Inside of the addons themselves is a property called "requiredAddons", which determines addon load order, regardless of mod folder order. See [CfgPatches](CfgPatches "CfgPatches").

Retrieved from "<https://community.bistudio.com/wiki?title=Arma:_Mod_Folders&oldid=352128>"

[Categories](offline_stub "Special:Categories"):

* [ArmA: Armed Assault: Tips](offline_stub "Category:ArmA: Armed Assault: Tips")
* [Startup Parameters](offline_stub "Category:Startup Parameters")