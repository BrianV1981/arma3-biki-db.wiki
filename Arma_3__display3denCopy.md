From Bohemia Interactive Community

Categories: [GUI Topics](offline_stub "Category:GUI Topics")[Eden Editor: Modding](offline_stub "Category:Eden Editor: Modding")

[![](/wikidata/images/thumb/d/d1/A3_display3denCopy.png/500px-A3_display3denCopy.png)](offline_stub)

display3denCopy with some example text

In [Eden Editor](offline_stub "Category:Eden Editor"), display3denCopy can be accessed to offer the user a way to inspect and copy long texts.

## Open the Display

The display can be opened in [Eden Editor](offline_stub "Category:Eden Editor") by executing <findDisplay> 313 <createDisplay> "display3denCopy";. While the display is mainly meant to be used inside the Editor it can also be used outside of it. To do so, just replace 313 with the IDD of your parent display.

Note that the display can also be used outside of [Eden Editor](offline_stub "Category:Eden Editor").

(<call> <BIS_fnc_displayMission>) <createDisplay> "display3denCopy";

### Adding Custom Text

In order to display some text inside the edit box, one has to define the data. This is done via an [uiNamespace](uiNamespace "uiNamespace") variable like so:

<uiNamespace> <setVariable> ["display3DENCopy_data", ["Text displayed as header", "Text the user can copy and inspect"]];

Retrieved from "<https://community.bistudio.com/wiki?title=Arma_3:_display3denCopy&oldid=342138>"

[Categories](offline_stub "Special:Categories"):

* [GUI Topics](offline_stub "Category:GUI Topics")
* [Eden Editor: Modding](offline_stub "Category:Eden Editor: Modding")