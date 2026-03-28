From Bohemia Interactive Community

(Redirected from [Code Commands](index "Code Commands"))  

Category: [Scripting Topics](offline_stub "Category:Scripting Topics")

Since Armed Assault the convention to use quotation marks for [Strings](String "String") and curly braces for [Code](Code "Code") has been formalised.
Some "exceptions" exist, for example with [onMapSingleClick](onMapSingleClick "onMapSingleClick") and [onDoubleClick](onDoubleClick "onDoubleClick") that take [String](String "String") as [Code](Code "Code").  
When scripting, 'abc' or "abc" generally indicates a [String](String "String") data type, and brackets { } indicate [Code](Code "Code") data type.

In Operation Flashpoint, many language constructs (including [forEach](forEach "forEach")) use the concept of "code strings".
Code is passed as a string to them and they interpret it as code if they wish.  
Since [![Logo A0.png](/wikidata/images/thumb/0/04/Logo_A0.png/30px-Logo_A0.png)](offline_stub "Category:Introduced with Operation Flashpoint version 1.85") [1.85](offline_stub "Category:Introduced with Operation Flashpoint version 1.85"), [Code](Code "Code") is also accepted.

// Operation Flashpoint / Armed Assault only!
"_x setDammage 1" <forEach> _units;
// from Operation Flashpoint v1.85+ up to Arma 3
{ [_x](Magic_Variables#x) <setDamage> 1 } <forEach> _units;

## Code to String / String to Code

_code [=](a___b) { <hint> "Hello there (code)"; };
_string [=](a___b) "hint 'Hello there (string)';";
_stringCode [=](a___b) <compile> _string; // from string to code (Armed Assault v1.00)
_codeString [=](a___b) <toString> _code; // from code to string (Arma 3 v2.02)

## Code Commands

**Code commands** are any commands from the scripting language expecting a coded statement string as one of their parameters.
Earlier engines accepted code as such when it was provided as a [String](String "String") using quotation marks, *or* using braces.
Since Armed Assault the engine **specifically** requires braces.
Thus, because the way the engine determines whether it is dealing with code has changed, this list is presented here.

Commands passed as [Code](Code "Code") data type: (as of [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.02") [2.02](offline_stub "Category:Introduced with Arma 3 version 2.02"))

* [&&](__ "&&")
* [||](a_or_b "a or b")
* [addPublicVariableEventHandler](addPublicVariableEventHandler "addPublicVariableEventHandler")
* [and](and "and")
* [apply](apply "apply")
* [call](call "call")
* [catch](catch "catch")
* [collect3DENHistory](collect3DENHistory "collect3DENHistory")
* [count](count "count")
* [default](default "default")
* [deleteAt](deleteAt "deleteAt")
* [do](do "do")
* [else](else "else")
* [exitWith](exitWith "exitWith")
* [findIf](findIf "findIf")
* [forEachMemberAgent](forEachMemberAgent "forEachMemberAgent")
* [forEachMemberTeam](forEachMemberTeam "forEachMemberTeam")
* [forEachMember](forEachMember "forEachMember")
* [forEach](forEach "forEach")
* [for](for "for")
* [get](get "get")
* [if](if "if")
* [in](in "in")
* [isFinal](isFinal "isFinal")
* [isNil](isNil "isNil")
* [onCommandModeChanged](onCommandModeChanged "onCommandModeChanged")
* [onEachFrame](onEachFrame "onEachFrame")
* [onGroupIconClick](onGroupIconClick "onGroupIconClick")
* [onGroupIconOverEnter](onGroupIconOverEnter "onGroupIconOverEnter")
* [onGroupIconOverLeave](onGroupIconOverLeave "onGroupIconOverLeave")
* [onHCGroupSelectionChanged](onHCGroupSelectionChanged "onHCGroupSelectionChanged")
* [onMapSingleClick](onMapSingleClick "onMapSingleClick")
* [onPlayerConnected](onPlayerConnected "onPlayerConnected")
* [onPlayerDisconnected](onPlayerDisconnected "onPlayerDisconnected")
* [onPreloadFinished](onPreloadFinished "onPreloadFinished")
* [onPreloadStarted](onPreloadStarted "onPreloadStarted")
* [onTeamSwitch](onTeamSwitch "onTeamSwitch")
* [or](or "or")
* [select](select "select")
* [spawn](spawn "spawn")
* [switch](switch "switch")
* [then](then "then")
* [toString](toString "toString")
* [try](try "try")
* [waitUntil](waitUntil "waitUntil")
* [while](while "while")
* [with](with "with")

## String Commands

Commands passed as [String](String "String") data type:

* map [onDoubleClick](onDoubleClick "onDoubleClick") "[Code](Code "Code")"
* map [onMapSingleClick](onMapSingleClick "onMapSingleClick") "[Code](Code "Code")"

Retrieved from "<https://community.bistudio.com/wiki?title=Code_vs._Strings&oldid=378168#Code_Commands>"

[Category](offline_stub "Special:Categories"):

* [Scripting Topics](offline_stub "Category:Scripting Topics")