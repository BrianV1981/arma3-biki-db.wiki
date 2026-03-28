From Bohemia Interactive Community

Categories: [ArmA: Armed Assault: Editing](offline_stub "Category:ArmA: Armed Assault: Editing")[Arma 2: Editing](offline_stub "Category:Arma 2: Editing")[Arma 3: Editing](offline_stub "Category:Arma 3: Editing")[Take On Helicopters: Editing](offline_stub "Category:Take On Helicopters: Editing")

Defines an action to be associated with the current object class. Commonly used for operating doors on vehicles.

## Class Properties

* **displayName**: [String](String "String") - this is the name displayed in the action menu. It supports [Structured Text](Structured_Text "Structured Text") syntax, for including icons or changing the text appearance.
* **displayNameDefault**: [String](String "String") - this is the name displayed near mid screen. It supports [Structured Text](Structured_Text "Structured Text") syntax, for including icons or changing the text appearance. Often, only an icon is used in this case.
* **priority**: [Number](Number "Number") - priority value of the action. Actions will be arranged descending according to this. Value can be negative or decimal. Actions with same values will be arranged in order which they were made, newest at the bottom. Typical range is 0 (low priority) to 6 (high priority).
* **radius**: [Number](Number "Number") - defines the range to the object at which the action will become available. Value is in metres.
* **position**: [String](String "String") - memory point which acts as the centre for the radius check. [May be replaced with named selections (actionNamedSel) in Tac-Ops DLC](https://feedback.bistudio.com/T126930#1649747)
* **showWindow**: [Number](Number "Number") or [Boolean](Boolean "Boolean") - if set to 1 or [true](true "true"), players see the *displayNameDefault* name appear near mid screen as they approach the object if the priority is higher than other available actions. Set to 0 or [false](false "false") to turn it off.
* **hideOnUse**: [Number](Number "Number") or [Boolean](Boolean "Boolean") - if set to 1 or [true](true "true"), it will hide the action menu after selecting that action. If set to 0 or "false", it will leave the action menu open and visible after selecting that action, leaving the same action highlighted, for the purpose of allowing you to reselect that same action quickly, or to select another action.
* **onlyForPlayer**: [Number](Number "Number") or [Boolean](Boolean "Boolean") - prevents the action from appearing in the commanding menu's action list (`` ` `` → `6`) for an AI.
* **shortcut**: [String](String "String") - one of the [key mapping names](offline_stub "Category:Key Actions") defined in class CfgDefaultKeysMapping in bin.pbo (e.g. "moveForward").
* **condition**: [String](String "String") - code that must return true for the action to be available. Some standard variables can be used in the evaluation. Variable [this](Magic_Variables#this_2 "Magic Variables") references the object to which action is attached to.
* **statement**: [String](String "String") - code that is executed when the action is activated. Some standard variables can be used in the evaluation. Variable [this](Magic_Variables#this_2 "Magic Variables") references object to which action is attached to.
* **aiMaxRange**: [Number](Number "Number") radius at which an AI can see the action (in the commanding menu)

## Examples

Arma 3 example

```
class CfgVehicles
{
	class Civilian;

	class Civilian_F : Civilian
	{
		class UserActions
		{
			class GetInformation
			{
				displayName = "Get Information";
				displayNameDefault = "<img image='\a3\missions_f_oldman\data\img\holdactions\holdAction_talk_ca.paa'/>";
				priority = 10;
				radius = 10; // a too small radius might cause the action to not be visible
				position = "camera";
				showWindow = 0;
				hideOnUse = 1;
				onlyForPlayer = 0;
				shortcut = "";
				condition = "alive this && !isPlayer this"; // only show if the unit is alive and is not a player
				statement = "if (selectRandom [true, false]) then { hint 'I do not have information for you!' } else { hint 'I tell you everything I know!' };";
			};
		};
	};
};
```

## See Also

* [addAction](addAction "addAction")

Retrieved from "<https://community.bistudio.com/wiki?title=UserActions&oldid=369522>"

[Categories](offline_stub "Special:Categories"):

* [ArmA: Armed Assault: Editing](offline_stub "Category:ArmA: Armed Assault: Editing")
* [Arma 2: Editing](offline_stub "Category:Arma 2: Editing")
* [Arma 3: Editing](offline_stub "Category:Arma 3: Editing")
* [Take On Helicopters: Editing](offline_stub "Category:Take On Helicopters: Editing")