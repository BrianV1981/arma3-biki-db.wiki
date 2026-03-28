From Bohemia Interactive Community

Category: [2D Editor](Category_2D_Editor "Category:2D Editor")

[Take On Helicopters](Category_Take_On_Helicopters "Category:Take On Helicopters") presents the players with a powerful - and sometimes overwhelming - Editor.

The goal of this section is to introduce new players to the basics, and show some veteran users a little of the new features introduced by this project.

* Below you will find a step-by-step guide to creating [sample mission 1](Take_On_Helicopters__Sample_Mission_1 "Take On Helicopters: Sample Mission 1")
* You can find and download the scenario itself [here](http://takeonthegame.com/take-on-editing/)!
  + *note, unzip the file, and put the directory:*`SampleMission.United_States_H`*into your TKOH user profile's mission directory:*`[USER]\Documents\Take On Helicopters\missions\`
* We also used this scenario as the basis for a video guide, which you can find here: [[1]](http://www.youtube.com/watch?v=wcSgRoSJGZk)
* Once you've completed part one, we've created [sample mission 2](Take_On_Helicopters__Sample_Mission_2 "Take On Helicopters: Sample Mission 2")
  + Part 2 builds upon this mission, and introduces more advanced techniques!

## Sample Mission 1 - Guide

### Getting Started

1. **Pick Seattle**
   * Select "Singleplayer" > "Editor" > "Seattle" to open up the editor screen.
2. **Editor interface**
   * We've updated the community wiki page, which explains the basic principles, icons, etc: [Mission Editor](Mission_Editor "Mission Editor")

* [![Seattle Terrain in the Editor menu](/wikidata/images/thumb/2/2c/tkoh_FIG_Started.jpg/120px-tkoh_FIG_Started.jpg)](File_tkoh_FIG_Started.jpg "Seattle Terrain in the Editor menu")

  Seattle Terrain in the Editor menu

### Creating the Mission

1. **Create a Save**
   * Select the "Save" Icon (or press Ctrl + S) to open the save dialogue
   * Enter a save-name to store your mission as [Mission Folder](Mission_Editor__External#Mission_Folder "Mission Editor: External").
2. **Place the Heliport**
   * Select the "Modules" Icon (or press F7)
   * Double-click anywhere on the map, pick "Heliport", and click "OK".
   * This will spawn (create) the 'heliport composition' (3D objects of hangar, landing pads, etc) and also set up some other simple things, which will make designing your mission easier (we needn't go into detail now).
   * The 'Heliport' is spawned near the marker '(H)WT42'. You should be familiar with this from playing the Career Mode and Challenges.
3. **Place a Unit**
   * Find the Heliport (WT42)
     + *note, if you select the "Textures" Icon, you can toggle hiding/revealing the ground textures - useful for placing objects!*
   * Select the "Units" Icon (or press F1), and double click near the heliport to open the "Insert Unit" Interface.
   * Choose a player, by setting: Side ("civilian"), Faction ("Story"), Class ("People"), and Unit ("Tom Larkin").
     + *note, you can choose any character you like by changing the selections here.*
   * In the "Variable Name" field, enter *hsim_Player*, and click "OK".
     + *note, this will assign an identity to the unit.*
4. **Place a Helicopter**
   * With "Units" still selected, double click at the heliport again to open the "Insert Unit" interface.
   * place an empty heavy helicopter, by setting: Side ("Empty", Class ("Helicopters (Heavy)") and Unit ("Larkin Aviation [Story]")
     + *note, you needn't be to precise about where you place this, as the 'Heliport Module' will set it up for you*
5. **Synchronize!**
   * Select the Synchronize Icon (or press F5)
   * Click and hold on where you placed the 'Heliport Module', drag your cursor to the helicopter, and release.
   * You should see a thin line drawn between the two symbols, which shows they are 'synchronized'.
     + *note, here you're connecting up the game's logic, telling the heliport which is the helicopter you want the player to fly.*
6. **Place a Ship**
   * Scroll the map nearby in Elliot bay, select the Unit Icon, and double click in the water to open the "Insert Unit" interface.
   * Place an empty ship, by setting: Side ("Empty"), Class ("Ships"), Unit ("Cargo Ship [empty, blue]").
     + *note: you can change the orientation of the ship by clicking and holding the LMB, holding the 'Shift' key, and moving the mouse*
7. **Preview the Mission**
   * Save the mission (Ctrl-S or the "Save" Icon) and click "Preview"
   * You should start, at the heliport, in a heavy helicopter, and might be able to see the ship you placed.
   * If you don't, something is wrong, and you should check to see if you've made an error!

* [![Modules interface with heliport selected](/wikidata/images/thumb/9/93/tkoh_FIG_Modules.jpg/120px-tkoh_FIG_Modules.jpg)](File_tkoh_FIG_Modules.jpg "Modules interface with heliport selected")

  Modules interface with heliport selected
* [![Unit interface with Player selected](/wikidata/images/thumb/3/38/tkoh_FIG_Player.jpg/120px-tkoh_FIG_Player.jpg)](File_tkoh_FIG_Player.jpg "Unit interface with Player selected")

  Unit interface with Player selected
* [![Unit interface with heavy heli selected](/wikidata/images/thumb/2/2c/tkoh_FIG_HeavyHeli.jpg/120px-tkoh_FIG_HeavyHeli.jpg)](File_tkoh_FIG_HeavyHeli.jpg "Unit interface with heavy heli selected")

  Unit interface with heavy heli selected
* [![Unit interface with Player selected](/wikidata/images/thumb/b/ba/tkoh_FIG_Sync.jpg/120px-tkoh_FIG_Sync.jpg)](File_tkoh_FIG_Sync.jpg "Unit interface with Player selected")

  Unit interface with Player selected
* [![Unit interface with a ship selected](/wikidata/images/thumb/2/29/tkoh_FIG_Ship.jpg/120px-tkoh_FIG_Ship.jpg)](File_tkoh_FIG_Ship.jpg "Unit interface with a ship selected")

  Unit interface with a ship selected
* [![A heavy helicopter facing Seattle](/wikidata/images/thumb/6/68/tkoh_FIG_Preview1.jpg/120px-tkoh_FIG_Preview1.jpg)](File_tkoh_FIG_Preview1.jpg "A heavy helicopter facing Seattle")

  A heavy helicopter facing Seattle

### Creating the Gameplay

1. **Place a Container Crate**
   * With the Unit Icon still selected double click nearby the ship to open the "Insert Unit" interface.
   * Place a crate, by setting: Side ("Empty"), Class ("Objects (Military)"), Unit ("Container in net"), and click "OK".
   * Zoom in the view and move the object, by clicking, holding, and dragging it, so it is positioned directly above the empty ship.
   * To make it sit on the deck, we now need to raise the object by around two meters. Double click on the crate the open the "Edit Unit" Interface.
   * In the 'initialisation' field, type [this](Magic_Variables#this_2) <setPos> [<position> [this](Magic_Variables#this_2) <select> 0, <position> [this](Magic_Variables#this_2) <select> 1, 2] and click "OK".
     + *note, this is an example of a scripting command, what we're doing is setting the position of the object, relative to where you place it, by adding 2 to the Z-axis of the object in 3D space*
2. **Place a Trigger**
   * Select the "Trigger" Icon (or press F3) and double click somewhere nearby the ship and cargo.
   * We want to enlarge the 'area' of the trigger by setting Axis a (100) and Axis b (100).
3. **Group the Trigger with the Player**
   * Select the "Group" Icon (or press F2), click and hold the trigger, drag your cursor above the Player, and release.
   * You should see a thin, highlighted line showing the trigger is now grouped with the unit.
     + *note, here, you're grouping the trigger with the unit, this sets the 'activation' of the trigger to this vehicle.*
4. **Set an Effect**
   * Double click on the trigger to open the "Edit Trigger" interface.
   * In the "On Act.:" field, type

     <setWind> [10,10,<true>];

     and click OK.
     + *note, here, we're triggering a [scripting command](Category_Scripting_Commands_Take_On_Helicopters "Category:Scripting Commands Take On Helicopters") that forces the wind to blow, which will make picking up the cargo a bit more of a challenge!*
5. **Create a Waypoint**
   * Select the "Waypoint" Icon (or press F4), and then click on the Player unit, Tom Larkin.
   * Scroll back over to the "Container in Net" object, and double click to select it, and open the "Insert Waypoint" interface.
     + *note, make sure you select the Container, not the ship!*
   * Select "SCRIPTED - HELICOPTERS" in the Category selection box, and "ATTACH SLINGLOAD" in the "Select Type" box.
   * Enter '6' in the "Completion Radius" field, and '[5]' in the Arguments field, and click OK.
     + *note, here we're changing some basic conditions of a slingload task, which are explained in better detail [here](BIS_fnc_wpSlingLoadAttach "BIS fnc wpSlingLoadAttach")*
6. **Create another Waypoint**
   * With the "Waypoint" Icon still selected, scroll back to the heliport, find an open patch of ground, and double click to open the Insert Waypoint interface.
     + *note, toggling the 'Textures' icon can help here.*
   * Select "SCRIPTED - HELICOPTERS" in the Category selection box, and "DETACH SLINGLOAD" in the "Select Type" box, and click OK.
     + *note, you should notice that the waypoint order field now reads '1', which means it happens after the first waypoint, '0',*
7. **Preview the Mission**
   * Save the mission (Ctrl-S or the "Save" Icon) and click "Preview"
     + *note, be sure to select Preview and not "Continue", which resumes your previous state.*
   * You should start, at the heliport, in a heavy helicopter, and might be able to see the ship you placed.
   * You should have a waypoint (if you have them visible) to go pick up the cargo.
   * When you get near you might see a PiP screen appear (if you have it enabled).
   * Hovering low over the cargo will trigger the attach.
   * You should then be prompted to fly back and drop off the cargo.
   * If you don't, something is wrong, and you should check to see if you've made an error!

* [![Screenshot of the Edit Unit interface with a cargo and init script](/wikidata/images/thumb/5/57/tkoh_FIG_Script1.jpg/120px-tkoh_FIG_Script1.jpg)](File_tkoh_FIG_Script1.jpg "Screenshot of the Edit Unit interface with a cargo and init script")

  Screenshot of the Edit Unit interface with a cargo and init script
* [![Insert Trigger Interface edited axis variables](/wikidata/images/thumb/7/7e/tkoh_FIG_Trigger1.jpg/120px-tkoh_FIG_Trigger1.jpg)](File_tkoh_FIG_Trigger1.jpg "Insert Trigger Interface edited axis variables")

  Insert Trigger Interface edited axis variables
* [![Connecting the unit to the trigger](/wikidata/images/thumb/6/6d/tkoh_FIG_Group1.jpg/120px-tkoh_FIG_Group1.jpg)](File_tkoh_FIG_Group1.jpg "Connecting the unit to the trigger")

  Connecting the unit to the trigger
* [![Insert Trigger Interface with edited On Act. variables](/wikidata/images/thumb/2/24/tkoh_FIG_Trigger2.jpg/120px-tkoh_FIG_Trigger2.jpg)](File_tkoh_FIG_Trigger2.jpg "Insert Trigger Interface with edited On Act. variables")

  Insert Trigger Interface with edited On Act. variables
* [![Insert Waypoint Interface with scripted slingload attach](/wikidata/images/thumb/c/cd/tkoh_FIG_Waypoint1.jpg/120px-tkoh_FIG_Waypoint1.jpg)](File_tkoh_FIG_Waypoint1.jpg "Insert Waypoint Interface with scripted slingload attach")

  Insert Waypoint Interface with scripted slingload attach
* [![Insert Waypoint Interface with scripted slingload detach](/wikidata/images/thumb/4/4a/tkoh_FIG_Waypoint2.jpg/120px-tkoh_FIG_Waypoint2.jpg)](File_tkoh_FIG_Waypoint2.jpg "Insert Waypoint Interface with scripted slingload detach")

  Insert Waypoint Interface with scripted slingload detach

### Finishing the Mission

1. **Create a Final Waypoint**
   * With the Waypoints Icon still selected, double click near the '(H)WT42' symbol (which is where a helipad is positioned) to open the Insert Waypoint interface.
   * Select "SCRIPTED - HELICOPTERS" in the Category selection box, and "LAND" in the "Select Type" box.
   * To trigger the end of the mission, type in the "On Act.:" field

     <endMission> "DEFAULT"

     + *note: there are different types of ending, but you can learn more elsewhere!*
2. **Add some Markers**
   * Select the "Markers" Icon (or press F6), and double click near the ship to open the "Insert Marker" interface.
   * Enter a Name ("hsim_PickUp") and Text ("Pick Up").
     + *note, the "Text" field is visible in game via the map.*
   * repeat the process by adding another marker to the drop-off point.
3. **Enter some Briefing info**
   * Double click on the Time & Date to open the "Intel" interface.
   * Enter a Name for your mission and, if you like, a description.
     + *note, the description is only visible in Multiplayer, the single-player overview is defined elsewhere*

* [![Insert Waypoint Interface with scripted land](/wikidata/images/thumb/1/11/tkoh_FIG_Waypoint3.jpg/120px-tkoh_FIG_Waypoint3.jpg)](File_tkoh_FIG_Waypoint3.jpg "Insert Waypoint Interface with scripted land")

  Insert Waypoint Interface with scripted land
* [![Insert Marker Interface](/wikidata/images/thumb/5/5b/tkoh_FIG_Markers.jpg/120px-tkoh_FIG_Markers.jpg)](File_tkoh_FIG_Markers.jpg "Insert Marker Interface")

  Insert Marker Interface
* [![Intel interface](/wikidata/images/thumb/1/18/tkoh_FIG_Intel.jpg/120px-tkoh_FIG_Intel.jpg)](File_tkoh_FIG_Intel.jpg "Intel interface")

  Intel interface

[Sample mission 2](Sample_Mission_2 "Sample Mission 2") is designed to specifically build upon the techniques introduced in this mission.

Retrieved from "<https://community.bistudio.com/wiki?title=2D_Editor:_Take_On_Helicopters_Sample_Mission&oldid=347373>"

[Category](Special_Categories "Special:Categories"):

* [2D Editor](Category_2D_Editor "Category:2D Editor")