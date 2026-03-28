From Bohemia Interactive Community

(Redirected from [External Scripting Quickstart (ArmA 2)](index "External Scripting Quickstart (ArmA 2)"))  

Category: [Arma 2: Tutorials](offline_stub "Category:Arma 2: Tutorials")

ⓘ

See also [Introduction to Arma Scripting](Introduction_to_Arma_Scripting "Introduction to Arma Scripting").

So you want to dive into the wonderful world of [external scripting](Script_File "Script File") for [Arma 2](offline_stub "Category:Arma 2") or [Arma 2: Operation Arrowhead](Arma_2__Operation_Arrowhead "Arma 2: Operation Arrowhead")?
No problem! Simply follow the steps below to create a very simple, and hopefully amusing, external script.

## Quickstart

1. Open the [mission editor](Arma_2__Mission_Editor "Arma 2: Mission Editor") and place a player unit. Save the mission. This step will create a new mission folder.
2. Shut down Arma 2, or use `Alt` + `↹ Tab` to minimize it while you work on your script.
3. Create a text file using Windows Notepad or a similar *basic* text editor.
4. In the text file, type the code below. Don't forget the semicolons! (You may copy-and-paste the code if you wish, but when learning to script, it may be helpful to type the code by hand.)

   <sleep> 1;
   <hint> "I think";
   <sleep> 3;
   <hint> "Therefore, I am!";
   <sleep> 4;
   <player> <setDamage> 1;
5. Save the text file to the mission folder that you created in Step 1. The mission folder should be *My Documents>>ArmA2>>Missions>>MissionName*, or *My Documents>>Arma 2 Other Profiles>>Your Username>>missions>>MissionName*.
6. Rename the text file *myFirstScript.sqf* . Be sure that the file extension is changed to .sqf!
7. Enter the Arma 2 mission editor once again, and load the mission you created in Step 1.
8. Create a trigger. Under "Activation," select "Radio Alpha." In the "On Act." field, type

   scriptHandle [=](a___b) 0 <execVM> "myFirstScript.sqf"

   When the trigger is activated, this line of code will tell the game to execute myFirstScript.sqf.
9. Save and preview the mission.
10. Press Radio Alpha (0-0-1). This should activate the external script. Two "hints" should display below your ammo readout. Then, your character will drop dead a few seconds later (from the profundity of his philosophical insight).

If it doesn't work, check to make sure that you typed everything correctly. Enable script error reports with the -showScriptErrors [startup parameter](Arma_2__Startup_Parameters "Arma 2: Startup Parameters"), and see if the error report tells you anything.

## Where do I Go from Here?

Wherever you want to! Experiment with writing different code in the script file you've created. One variation you can try is creating a unit named *rene* and replacing *player* with *rene* in the script. Now watch what happens!

But you can do much more with scripting than displaying text and making people die! If you've ever entered little lines of code into initialization fields or "on activation" trigger fields, then you already know some scripting commands. All of those commands will work in external scripts, too. There are also some commands that work only in external scripts, like *[sleep](sleep "sleep")*, which creates a time delay.

All of the scripting commands are documented  [here at the BIKI](offline_stub "Category:Arma 2: Scripting Commands") and also at [OFPEC](http://www.ofpec.com/COMREF/). If you have a question, try searching the [Official Forums](http://forums.bistudio.com/) and the [OFPEC forums](http://www.ofpec.com/forum/).

Here are some fun commands for beginners:

* [setDamage](setDamage "setDamage")
* [addWeapon](addWeapon "addWeapon") / [removeWeapon](removeWeapon "removeWeapon")
* [addMagazine](addMagazine "addMagazine") / [removeMagazine](removeMagazine "removeMagazine")
* [setPosATL](setPosATL "setPosATL")
* [getPosATL](getPosATL "getPosATL")

## If Something Goes Wrong

If you run into a bug, don't fret! Once again, enable script error reports with the -showScriptErrors [startup parameter](Arma_2__Startup_Parameters "Arma 2: Startup Parameters"), and see if the error report tells you anything. Also, all script errors are recorded in log files called arma2.rpt and arma2OA.rpt found under *Documents and Settings >> Username >> Local Settings >> Application Data >> Arma 2* and *>> Arma 2 OA*.

## See Also

* [Scripting](Scripting "Scripting")
* [Script File](Script_File "Script File")
* [Introduction to Arma Scripting](Introduction_to_Arma_Scripting "Introduction to Arma Scripting")
* [Arma 2: Editing](Arma_2__Editing "Arma 2: Editing")
* [SQF Syntax](SQF_Syntax "SQF Syntax")
* [Debugging Techniques](Debugging_Techniques "Debugging Techniques")
* [ArmA: Mission Editing](ArmA__Mission_Editing "ArmA: Mission Editing")

Retrieved from "<https://community.bistudio.com/wiki?title=Arma_2:_External_Scripting_Quickstart&oldid=353515>"

[Category](offline_stub "Special:Categories"):

* [Arma 2: Tutorials](offline_stub "Category:Arma 2: Tutorials")