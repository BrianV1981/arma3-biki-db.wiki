From Bohemia Interactive Community

(Redirected from [Arma 3 Briefing](index "Arma 3 Briefing"))  

Category: [Briefing](offline_stub "Category:Briefing")

[![](/wikidata/images/thumb/7/74/A3_CreateTaskModule_Attributes.jpg/400px-A3_CreateTaskModule_Attributes.jpg)](offline_stub)

The create task module has many options to customize tasks

Although a briefing is fully optional, it is the first thing a player sees when playing your mission and there is no second chance for a first impression.
There is no *default* briefing in Arma 3, but usually a briefing consists of:

* **Mission**
  + What is the mission about, tasks and goals.
* **Situation**
  + Some background story, why does the mission happen, what's the big picture?
* **Execution**
  + Steps the player is supposed to do chronologically sorted.
* **Signal**
  + Call signs of the HQ and groups.

ⓘ

Make sure that your briefing and task texts are free from spelling errors. If in doubt, let someone else proofread them!

## How to create a briefing and tasks

In Arma 3 briefings can be created either by using editor modules like the **Create Diary Module** or [scripting commands](offline_stub "Category:Command Group: Briefing").
Furthermore, to create tasks, one can either use the **Create Task Module** or [scripting commands](offline_stub "Category:Command Group: Briefing") and [functions](offline_stub "Category:Function Group: Tasks").

To find more information about how to create tasks see [Arma 3: Task Framework - Task Overhaul](Arma_3__Task_Framework#Task_Overhaul "Arma 3: Task Framework") or [Arma 3: Task Framework Tutorial](Arma_3__Task_Framework_Tutorial "Arma 3: Task Framework Tutorial").

### Formatting tags for tasks and briefings

There are many formatting tags that can be incorporated in the strings for tasks and notes:

* To add a link to a marker: `<marker name='obj1'>Link to Marker</marker>`
* To show an image: `<img image='somePic.jpg'/>`
  + Manipulate the image width and height like so: `<img image='somePic.jpg' width='200' height='200'/>`
* Coloured text: `<font color='#A52A2A'>Some text</font>`
* Line break can be added with: `<br/>`

#### Example

[![A3 Briefing Formatting Example.jpg](/wikidata/images/thumb/8/87/A3_Briefing_Formatting_Example.jpg/150px-A3_Briefing_Formatting_Example.jpg)](offline_stub)

```
<img image='\A3\weapons_F\Rifles\Khaybar\Data\UI\gear_Khaybar_GL_X_CA.paa' width='300' height='200'/>
<br/>
<font color='#A52A2A'>Some text</font>
<execute expression='systemChat str [0,0,0];'>Some expression</execute>
</font>
```

## See also

* [Tasks](Tasks "Tasks")
* [Briefing Commands](offline_stub "Category:Command Group: Briefing")
* [Briefing Functions](offline_stub "Category:Function Group: Tasks")
* [Structured Text](Structured_Text "Structured Text")

Retrieved from "<https://community.bistudio.com/wiki?title=Arma_3:_Briefing&oldid=377940>"

[Category](offline_stub "Special:Categories"):

* [Briefing](offline_stub "Category:Briefing")