From Bohemia Interactive Community

Category: [2D Editor](offline_stub "Category:2D Editor")

[![](/wikidata/images/thumb/b/b8/tkoh_editor_debug.jpg/300px-tkoh_editor_debug.jpg)](offline_stub)

Debug Console

### Starting

*Debug Console* is started by pressing *ESC* and *F1* while previewing a mission.

### Watch

Shows returned value of code written to one of four available fields. Refreshes it every 0.1 seconds, and will show scripting errors while you're writing the text.

Results of all fields are stored in _debug1 to _debug4 variables to which you can refer from other fields

* **Field 1**:`1 + 1`
  + Returns: 2
* **Field 2**:`_debug1 * 2`
  + Returns: 4

Content of all fields is stored into [profileNamespace](profileNamespace "profileNamespace") when console is closed and is restored again upon next start.

### Expression

Six fields where you can write any code and execute it. Button uses [execVM](execVM "execVM").

Alternatively, you can use keyboard shortcuts Ctrl1 to Ctrl+6 for each of the buttons.

Same as Watch fields, Expressions are stored persistently.

### Custom scripts

Executes ([execVM](execVM "execVM")) scripts on the given path.

```
\hsim\@debug\debug*.sqf
```

* is replaced by number written on a button, e.g. 1 executes \hsim\@debug\debug1.sqf

### Camera

Executes [Camera.sqs](Camera.sqs "Camera.sqs")

### Config

Launch [Config Viewer](Mission_Editor#Config_Viewer "Mission Editor")

### Functions

Launch [Functions Viewer](Mission_Editor#Functions "Mission Editor")

### Effects

*TBA*

Retrieved from "<https://community.bistudio.com/wiki?title=Take_On_Helicopters:_Debug_Console&oldid=337130>"

[Category](offline_stub "Special:Categories"):

* [2D Editor](offline_stub "Category:2D Editor")