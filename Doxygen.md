From Bohemia Interactive Community

Categories: [Arma Reforger](offline_stub "Category:Arma Reforger")/[Modding](offline_stub "Category:Arma Reforger/Modding")/[Scripting](offline_stub "Category:Arma Reforger/Modding/Scripting")/[Guidelines](offline_stub "Category:Arma Reforger/Modding/Scripting/Guidelines")[Arma 4](offline_stub "Category:Arma 4")/[Modding](offline_stub "Category:Arma 4/Modding (page does not exist)")/[Scripting](offline_stub "Category:Arma 4/Modding/Scripting (page does not exist)")/[Guidelines](offline_stub "Category:Arma 4/Modding/Scripting/Guidelines (page does not exist)")

**Doxygen** is a tool that generates documentation from code comment respecting a certain format. This code documentation is used across [Enfusion](Enfusion "Enfusion") projects, starting with Arma Reforger.

ⓘ

* The official Doxygen format documentation can be found here: <https://www.doxygen.nl/manual/>
* See also [SCR_ExampleDoxygen](enfusion://ScriptEditor/scripts/Game/Examples/SCR_ExampleDoxygen.c;52) for "live" examples.

⚠

What is not documented does not exist!

## Project Documentation

| Game | File Location | Browse |
| --- | --- | --- |
| Arma Reforger | [Arma Reforger Tools](https://store.steampowered.com/app/1874910/Arma_Reforger_Tools/) \ Workbench\docs | [Arma Reforger Scripting Guidelines Hub](offline_stub "Category:Arma Reforger/Modding/Scripting/Guidelines") |

## Bohemia Interactive Guidelines

Documentation is important:

* Document what is **public** (protected methods go second - people should use public methods anyway)
* Document what is **important** (features, concepts, specifics like variables or constants, etc)
* Document what is **dangerous** (performance-wise, crash-wise)

Bohemia Interactive recommendations:

* use //! and //!<
  + /*! */, /// and /** */ are to be avoided (inline comment is preferred in order to remain able to comment big chunks of code with /* */ without conflict)
* do not go too much into details (e.g //! This method does xxx if provided Y but will not do it if Z is set to true at line 246 and ...)
* do not over-document code (e.g //! Get the name on string GetName() is of absolutely no value); again, code should be self-explanatory and a comment should explain a design decision (if needed)

See [Examples](#Examples) below.

⚠

Reminder: an eventual **code** comment tells ***why*** code is done this way,

**method** comment plainly explains ***what*** the method does / when it should be used,
and **class** comment explains the whole system / feature of this class.

For a system / feature that spans across multiple classes, Doxygen grouping is required. See [Doxygen Grouping](https://www.doxygen.nl/manual/grouping) documentation.

### Class

A class documentation explains what the class does. It can add said class to groups (see Doxygen's [grouping](https://www.doxygen.nl/manual/grouping) documentation).
Grouping is usually done in a different comment block than class comment.

//! This class is a databag used by the TAG_WholeSystemClass's WholeSystem feature.
//! Member variables are public for that purpose. It holds info X and Y related to Z.
class TAG_MyDataClass
{
[bool](enfusion://ScriptEditor/scripts/Core/generated/Types/bool.c;12) m_bIsValid;
[int](enfusion://ScriptEditor/scripts/Core/generated/Types/int.c;12) m_iNumber;
ref TAG_MyOtherDataClass m_OtherData;
}

//! \addtogroup TAG_WholeSystemClass
//! \{
//! This class is commented
class TAG_MyOtherDataClass
{
}
//! \}

### Method

A method documentation goes below the //--- separator and must ideally document the method's purpose, its **parameters**, and its **return value**.

⚠

**Always** amend the documentation when changing a method's signature/behaviour!

class Example
{
//------------------------------------------------------------------------------------------------
//! Documentation goes here with the same indent
[int](enfusion://ScriptEditor/scripts/Core/generated/Types/int.c;12) GetIntMethod1([bool](enfusion://ScriptEditor/scripts/Core/generated/Types/bool.c;12) returnPositive)
{
// method content
}
//------------------------------------------------------------------------------------------------
/*!
Alternative syntax - not recommended in Arma Reforger
Note that indentation is on the same level as the comment start
*/
[int](enfusion://ScriptEditor/scripts/Core/generated/Types/int.c;12) GetIntMethod2([bool](enfusion://ScriptEditor/scripts/Core/generated/Types/bool.c;12) returnPositive)
{
// method content
}
}

Various parameter formats:

//! \param[in] myParam parameter description
//! \param[out] myParam parameter description
//! \param[in,out] myParam parameter description

Only one return format:

//! \return return value description

To be used when a signature other than void is used.

### Variable

//! a member variable can be documented like this
protected [float](enfusion://ScriptEditor/scripts/Core/generated/Types/float.c;12) m_fVar1;
protected [float](enfusion://ScriptEditor/scripts/Core/generated/Types/float.c;12) m_fVar2; //!< or like this - the '<' symbol means "document what just precedes"

## Examples

### Do

This example is taken from [SCR_ObstacleDetector](enfusion://ScriptEditor/scripts/Game/Generators/Common/SCR_ObstacleDetector.c;7):

//------------------------------------------------------------------------------------------------
//! Detects obstacles based on current settings - a SCR_ObstacleDetector.RefreshObstaclesBy*() method must have been called earlier
//! \param[in] worldPos the location to check - only the 2D position will be checked
//! \param[in] exclusionList list of entities that should not be considered as obstacles
//! \return true if an obstacle has been detected or on error, false otherwise
[bool](enfusion://ScriptEditor/scripts/Core/generated/Types/bool.c;12) HasObstacle([vector](enfusion://ScriptEditor/scripts/Core/generated/Types/vector.c;12) worldPos, [array](enfusion://ScriptEditor/scripts/Core/proto/Types.c;153)<[IEntity](enfusion://ScriptEditor/scripts/Core/generated/Entities/IEntity.c;12)> exclusionList = null)

This comment is fine for multiple reasons:

* the main description states the method's goal and usage condition
* parameters are documented and specifics (when present) are explained
* the return value is described accurately
* error cases are covered

### Don't

| Example | Explanation |
| --- | --- |
| //------------------------------------------------------------------------------------------------ //! Returns true if has obstacle [bool](enfusion://ScriptEditor/scripts/Core/generated/Types/bool.c;12) HasObstacle([vector](enfusion://ScriptEditor/scripts/Core/generated/Types/vector.c;12) worldPos, [array](enfusion://ScriptEditor/scripts/Core/proto/Types.c;153)<[IEntity](enfusion://ScriptEditor/scripts/Core/generated/Entities/IEntity.c;12)> exclusionList = null) | * the description is straightforward but does not provide context * parameters are not described * return value is included in the description and only covers one case (when everything works) |
| //------------------------------------------------------------------------------------------------ //! Returns true if has obstacle //! \param[in] worldPos the world position //! \param[in] exclusionList the exclusion list //! \return true or false [bool](enfusion://ScriptEditor/scripts/Core/generated/Types/bool.c;12) HasObstacle([vector](enfusion://ScriptEditor/scripts/Core/generated/Types/vector.c;12) worldPos, [array](enfusion://ScriptEditor/scripts/Core/proto/Types.c;153)<[IEntity](enfusion://ScriptEditor/scripts/Core/generated/Entities/IEntity.c;12)> exclusionList = null) | * the description is still straightforward without context * parameter descriptions are based on their name and do not help understanding further * the return value's description describes the value itself and not the added value |
| //------------------------------------------------------------------------------------------------ //! Returns false when an obstacle is detected [bool](enfusion://ScriptEditor/scripts/Core/generated/Types/bool.c;12) HasObstacle([vector](enfusion://ScriptEditor/scripts/Core/generated/Types/vector.c;12) worldPos, [array](enfusion://ScriptEditor/scripts/Core/proto/Types.c;153)<[IEntity](enfusion://ScriptEditor/scripts/Core/generated/Entities/IEntity.c;12)> exclusionList = null) | This one is one of the worst possible cases: **no comment is better than a wrong comment**.  Prefer leaving it undocumented (ideally with a // TODO) if you do not have the time to document your code at the moment. |

## See Also

* <https://www.doxygen.nl/> - the official Doxygen website
* <https://www.doxygen.nl/manual/> - the official documentation
* <https://www.doxygen.nl/manual/commands.html> - \commands list

Retrieved from "<https://community.bistudio.com/wiki?title=Doxygen&oldid=371142>"

[Categories](offline_stub "Special:Categories"):

* [Arma Reforger/Modding/Scripting/Guidelines](offline_stub "Category:Arma Reforger/Modding/Scripting/Guidelines")
* [Arma 4/Modding/Scripting/Guidelines](offline_stub "Category:Arma 4/Modding/Scripting/Guidelines (page does not exist)")