From Bohemia Interactive Community

Categories: [Operation Flashpoint: Modelling](offline_stub "Category:Operation Flashpoint: Modelling")[Operation Flashpoint: Elite: Modelling](offline_stub "Category:Operation Flashpoint: Elite: Modelling")[ArmA: Armed Assault: Addon Editing](offline_stub "Category:ArmA: Armed Assault: Addon Editing")

[![](/wikidata/images/thumb/4/44/AnimatedDoors.jpg/200px-AnimatedDoors.jpg)](offline_stub)

Car with animated doors & trunk

This articles talks about simple, single-p3d animations, where parts of a model rotate around an axis (like a car door, or a tank turret).

Complex animations for soldier's movements for example are a  [different issue](Rtm__Animation__File_Format "Rtm (Animation) File Format") altogether...

To create a model animations, these are the requirements:

Create the movable object in the  [ResolutionLOD](LOD#.3CResolution.3E "LOD") and give it a name.  
If the animation would affect the ( [Fire](LOD#Fire_Geometry "LOD")) [GeometryLOD](LOD#Geometry "LOD"), copy the selection into those LODs as well.  
In the  [MemoryLOD](LOD#Memory "LOD") define the rotational axis via two vertexes. Select both of those points and give them a name.  
Still in the  [MemoryLOD](LOD#Memory "LOD") create a single vertex (this will be the 'action point') and give it a name.

In the [Config.cpp](Config.cpp "Config.cpp") for your model you need to define two classes: Animations & UserActions.  
The Animations class defines *how* the object moves, and the UserActions class defines *when* it moves.

The following example is for an object that has been named 'door', which turns around an axis named 'door axis'.
The 'action point' (the position the player has to be close to, in order to be able to activate this animation) is called 'doorbell'.

```
class Animations
{
	class MoveDoor
	{
		type = "rotation";	// always "rotation"
		animPeriod = 1;		// how long it takes for the movevement to finish
		selection = "door";	// the name of the moving object
		axis = "door axis";	// the name of the axis
		angle0 = 0;			// the start angle
		angle1 = -2.0;		// the end angle, in radians (= degrees/57.3 = degrees * 180/pi)
	};
};

class UserActions
{
	class OpenDoor // action to open the door
	{
		displayName = "Open Door";	// string that's displayed in the action menu
		position = "doorbell";		// name of the 'action point'
		radius = 1.5;				// how close the player has to be see this action
		condition = "this animationPhase ""MoveDoor"" < 0.5";	// check whether the door has moved already
		statement = "this animate[""MoveDoor"", 1]";			// and if not, then start the animation
		onlyForPlayer = true;		// requirement by ArmA - presumably defines if AI can/cannot open doors etc
	};
	class CloseDoor // action to close the door
	{
		displayName = "Close Door";
		position = "doorbell";
		radius = 1.5;
		condition = "this animationPhase ""MoveDoor"" < 0.5";
		statement = "this animate[""MoveDoor"", 0]";
		onlyForPlayer = true;
	};
};
```

Retrieved from "<https://community.bistudio.com/wiki?title=Animations&oldid=349782>"

[Categories](offline_stub "Special:Categories"):

* [Operation Flashpoint: Modelling](offline_stub "Category:Operation Flashpoint: Modelling")
* [Operation Flashpoint: Elite: Modelling](offline_stub "Category:Operation Flashpoint: Elite: Modelling")
* [ArmA: Armed Assault: Addon Editing](offline_stub "Category:ArmA: Armed Assault: Addon Editing")