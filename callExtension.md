From Bohemia Interactive Community

[![A2 OA Logo.png](/wikidata/images/thumb/5/5b/A2_OA_Logo.png/30px-A2_OA_Logo.png)](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.60") [1.60](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.60")[![tkoh logo small.png](/wikidata/images/thumb/d/db/tkoh_logo_small.png/30px-tkoh_logo_small.png)](offline_stub "Category:Introduced with Take On Helicopters version 1.00") [1.00](offline_stub "Category:Introduced with Take On Helicopters version 1.00")[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 0.50") [0.50](offline_stub "Category:Introduced with Arma 3 version 0.50")

Hover & click on the images for description

### Description

Description:
:   Calls custom .dll also known as [Extension](Extensions "Extensions"). The name of the extension is the name of the extension .dll without ".dll" part (or without "_x64.dll" part on 64-bit Arma). For example if the file is 'myExtension.dll' the name of the extension will be "myExtension". For 64-bit extensions, the name of the extension doesn't need to change and is still "myExtension". The game will automatically look for 'myExtension_x64.dll' when you use 64-bit Arma exe.
      
      
    This command is blocking, meaning that the game will wait for the extension to return before continuing. This may cause FPS drop if extension is not optimised. If extension takes too long, consider making asynchronous extension, where the result of the work of the extension is collected in a separate call.
      
      
    Currently there is no limit how much data you can send to the extension. However there is a limit on how much data you can return from extension in one call. The limit is known to the extension and is passed in int outputSize. The limit may or may not change in the future and is currently 10240 bytes. It is up to extension designer to handle multipart results if returned data exceeds output limit.
      
      
    Since Arma 3 v1.68 it is possible to pass array of arguments to extensions. The array of arguments could be anything and all elements will be converted to strings, however you might want to only send simple types like [Booleans](Boolean "Boolean"), [Strings](String "String"), [Numbers](Number "Number") and [Arrays](Array "Array") of all of the above. There is currently a limit on how many arguments can be sent and it is 2048 (since Arma 3 v1.92; previous limit: 1024). However an argument could be an [Array](Array "Array") itself, in this case extension maker will have to provide additional methods for parsing such arguments.
      
      
    Possible error codes:

    * 101: SYNTAX_ERROR_WRONG_PARAMS_SIZE
    * 102: SYNTAX_ERROR_WRONG_PARAMS_TYPE
    * 201: PARAMS_ERROR_TOO_MANY_ARGS
    * 301: EXECUTION_WARNING_TAKES_TOO_LONG
    * [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.22") [2.22](offline_stub "Category:Introduced with Arma 3 version 2.22") 400: EXTENSION_LOAD_FAILED
    * [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.22") [2.22](offline_stub "Category:Introduced with Arma 3 version 2.22") 403: EXTENSION_BLOCKED_BY_BATTLEYE
    * [![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/22px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 2.22") [2.22](offline_stub "Category:Introduced with Arma 3 version 2.22") 404: EXTENSION_NOT_FOUND

    Each error will have entry in .rpt file with more details.  
      
    The extension execution timeout, after which 301: EXECUTION_WARNING_TAKES_TOO_LONG warning is issued, is hardcoded on clients and is 1000.0 milliseconds (1 second). On the server the default limit is also 1 second, however it is possible to set custom limit with callExtReportLimit param (see  [Server Options](Arma_3__Server_Config_File#Server_Options "Arma 3: Server Config File")).
      
      
    If an extension with the given name cannot be found (or it is found but doesn't implement the required interface properly / at all) the following error will be written into the RPT (In this example the given dll-name was "MyExtension"):
    `14:27:07 CallExtension 'MyExtension' could not be found`
      
    If an extension is not whitelisted with BattlEye (see [Extensions](Extensions "Extensions") for more info) it will be blocked on clients running with enabled BattlEye protection. RPT message outputted however is a little obscure:
    `21:35:04 Call extension 'MyExtension' could not be loaded: Insufficient system resources exist to complete the requested service`
      
    Since Arma 3 v1.70, RVExtensionVersion interface (see source code example below) has been added, which is called by the engine on extension load and expects extension version. This interface is designed to work with both, Linux and Windows. The max buffer size is 32 bytes. The version information will then appear in .[rpt](rpt "rpt") file like so:
    `19:06:36 CallExtension loaded: test_extension (.\test_extension.dll) [1.0.0.1]`
      
    For more information see [Extensions](Extensions "Extensions").
      
      
    Linux specific  
    While on Windows the extension name is case-insensitive, on Linux the extension name is case-sensitive and should match the name of the .so file exactly (minus ".so" part).  
      

    ⚠

    If a user has **anti-virus software real time protection running**, this could cause brand new extension to stutter the game and return with EXECUTION_WARNING_TAKES_TOO_LONG when executed for the first time, because of the AV software scanning.

    After the extension is whitelisted by AV this should go away until a new version of the extension is installed.

    Perhaps a dummy call to the extension on init should be considered as a feature of implementation to account for that.

    **Extension Context**

    Since Arma 3 v2.12 the engine will call the RVExtensionContext method (if it exists, see [Example 4](#Example_4)) and pass the following data:

    * steamID of the client calling extension [getPlayerUID](getPlayerUID "getPlayerUID") or "0"
    * fileSource from which the extension was executed or "" if done on the fly
    * missionName [missionNameSource](missionNameSource "missionNameSource")
    * serverName [serverName](serverName "serverName")

Groups:
:   [System](offline_stub "Category:Command Group: System")

### Syntax

Syntax:
:   extension callExtension function

Parameters:
:   extension: [String](String "String") - extension name
:   function: [String](String "String") - data sent to the extension

Return Value:
:   [String](String "String") - data sent back from extension; If the extensiion was not found an empty String will be returned

[![Arma 3 logo black.png](/wikidata/images/thumb/8/80/Arma_3_logo_black.png/30px-Arma_3_logo_black.png)](offline_stub "Category:Introduced with Arma 3 version 1.68") [1.68](offline_stub "Category:Introduced with Arma 3 version 1.68")

### Alternative Syntax

Syntax:
:   extension callExtension [function, arguments]

Parameters:
:   extension: [String](String "String") - extension name
:   function: [String](String "String") - extension function identifier
:   arguments: [Array](Array "Array") of [Anything](Anything "Anything") - function arguments. Each element will be converted to [String](String "String") automatically. Current allowed max length of this array is 2048 (since Arma 3 v1.92; previous limit: 1024)

Return Value:
:   [Array](Array "Array") with [result, returnCode, errorCode]

    * result: [String](String "String") - data sent back from extension. It is up to extension maker what it is.
    * returnCode: [Number](Number "Number") - integer return from extension method. It is up to extension maker to define it.
    * errorCode: [Number](Number "Number") - error code in case of command error (see description). 0 means no errors.

### Examples

Example 1:
:   _return [=](a___b) "myExtension" callExtension "stringToBeParsed";

Example 2:
:   _result [=](a___b) "test_extension" callExtension <str> <weapons> <player>;
    _result [=](a___b) "test_extension" callExtension ["fnc1", <getUnitLoadout> <player>];
    _result [=](a___b) "test_extension" callExtension ["fnc2", <magazinesAmmoFull> <player>];
    _result [=](a___b) "test_extension" callExtension ["fnc1", [<weapons> <player>, <magazines> <player>]];

Example 3:
:   _result [=](a___b) "test_extension" callExtension ["fnc1", [1, "two", <true>, [4, "five", <false>]]];
    <parseSimpleArray> (_result <select> 0) <params> ["_number","_string","_boolean","_array"];
    <systemChat> <str> [_number,_string,_boolean,_array];

      
    Source Code ([Download .dll](http://data.bistudio.com/a3data/test_extension.zip))
    Show text

    This is an example of an extension compatible with both syntaxes. When using 1st syntax, the data is just copied from input to output. When using alt syntax, the arguments are parsed and then assembled back into string array in 2 ways: fnc1 and fnc2. fnc1 is a fraction faster.

    ```
    #include <string>
    #include <vector>
    #include <iterator>
    #include <sstream>

    #define CURRENT_VERSION "1.0.0.1"

    extern "C"
    {
    	//--- Engine called on extension load
    	__declspec (dllexport) void __stdcall RVExtensionVersion(char *output, int outputSize);
    	//--- STRING callExtension STRING
    	__declspec (dllexport) void __stdcall RVExtension(char *output, int outputSize, const char *function);
    	//--- STRING callExtension ARRAY
    	__declspec (dllexport) int __stdcall RVExtensionArgs(char *output, int outputSize, const char *function, const char **args, int argsCnt);
    }

    //--- Extension version information shown in .rpt file
    void __stdcall RVExtensionVersion(char *output, int outputSize)
    {
    	//--- max outputSize is 32 bytes
    	strncpy_s(output, outputSize, CURRENT_VERSION, _TRUNCATE);
    }

    //--- name callExtension function
    void __stdcall RVExtension(char *output, int outputSize, const char *function)
    {
    	std::string str = function;
    	strncpy_s(output, outputSize, ("Input Was: " + str).c_str(), _TRUNCATE);
    }

    //--- name callExtension [function, args]
    int __stdcall RVExtensionArgs(char *output, int outputSize, const char *function, const char **args, int argsCnt)
    {
    	if (strcmp(function, "fnc1") == 0)
    	{
    		//--- Manually assemble output array
    		int i = 0;
    		std::string str = "[";

    		//--- Each argument can be accessed via args[n]
    		if (argsCnt > 0)
    			str += args[i++];

    		while (i < argsCnt)
    		{
    			str += ",";
    			str += args[i++];
    		}

    		str += "]";

    		//--- Extension result
    		strncpy_s(output, outputSize, str.c_str(), _TRUNCATE);

    		//--- Extension return code
    		return 100;
    	}

    	else if (strcmp(function, "fnc2") == 0)
    	{
    		//--- Parse args into vector
    		std::vector<std::string> vec(args, std::next(args, argsCnt));

    		std::ostringstream oss;
    		if (!vec.empty())
    		{
    			//--- Assemble output array
    			std::copy(vec.begin(), vec.end() - 1, std::ostream_iterator<std::string>(oss, ","));
    			oss << vec.back();
    		}

    		//--- Extension result
    		strncpy_s(output, outputSize, ("[" + oss.str() + "]").c_str(), _TRUNCATE);

    		//--- Extension return code
    		return 200;
    	}

    	else
    	{
    		strncpy_s(output, outputSize, "Avaliable Functions: fnc1, fnc2", outputSize - 1);
    		return -1;
    	}
    }
    ```

    [↑ Back to spoiler's top](#bikisp69c276b19e2c8)

Example 4:
:   Since Arma 3 v2.12:

    <hint> ("myExtContext" callExtension "");

    Here is a minimal example: Show text

    ```
    #include <string>
    #include <vector>
    #include <iterator>
    #include <sstream>
    #include <iomanip>

    BOOL APIENTRY DllMain(	HMODULE hModule,
    						DWORD ul_reason_for_call,
    						LPVOID lpReserved)
    {
    	switch (ul_reason_for_call)
    	{
    		case DLL_PROCESS_ATTACH:
    		case DLL_THREAD_ATTACH:
    		case DLL_THREAD_DETACH:
    		case DLL_PROCESS_DETACH:
    			break;
    	}
    	return TRUE;
    }

    std::vector<std::string> contextInfo;

    extern "C"
    {
    	//--- User entry point
    	__declspec (dllexport) void __stdcall RVExtension(char *output, int outputSize, const char *function);
    	//--- Engine passed context
    	__declspec (dllexport) void __stdcall RVExtensionContext(const char **args, int argsCnt);
    }

    //--- name callExtension function
    void __stdcall RVExtension(char *output, int outputSize, const char *function)
    {
    	//--- Not used here
    	(void)function;

    	if (!contextInfo.empty())
    	{
    		std::ostringstream oss;
    		const char qt = '"';

    		for (auto it = contextInfo.begin(); it != contextInfo.end() - 1; ++it)
    			oss << std::quoted(*it, qt, qt) << ",";
    		oss << std::quoted(contextInfo.back(), qt, qt);

    		//--- Send context info back
    		strncpy_s(output, outputSize, ("[" + oss.str() + "]").c_str(), _TRUNCATE);
    	}
    }

    //--- Context is executed first, copy it
    void __stdcall RVExtensionContext(const char **args, int argsCnt)
    {
    	contextInfo.assign(args, std::next(args, argsCnt));
    }
    ```

    [↑ Back to spoiler's top](#bikisp69c276b1cdcaa)

### Additional Information

See also:
:   [freeExtension](freeExtension "freeExtension") [call](call "call") [compile](compile "compile") [parseSimpleArray](parseSimpleArray "parseSimpleArray") [Extensions](Extensions "Extensions")

### Notes

:   Report bugs on the [Feedback Tracker](http://feedback.arma3.com/) and/or discuss them on the [Arma Discord](https://discord.gg/arma).  
    **Only post proven facts here!**
    [Add Note](https://community.bistudio.com/wiki?title=callExtension&action=edit&section=new&preload=Template:Preload/Base&preloadparams%5B%5D=%7B%7Bsubst%3APreload%2FNote%7C1%3D%0D%0A%3C%21--%0D%0A%2A%20Write%20your%20comment%20here%20%28remove%20both%20%22arrows%22%20top%20and%20bottom%29%0D%0A%2A%20Pipe%20signs%20%22%7C%22%20MUST%20be%20written%20%7B%7B%21%7D%7D%0D%0A%2A%20New%20lines%20can%20be%20forced%20with%20%3Cbr%3E%0D%0A%2A%20Please%20-PREVIEW%20YOUR%20ADDITION%20BEFORE%20SAVING-%0D%0A%0D%0A%2A%20Video%20Tutorial%3A%20https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNtOl1gLz3Fo%0D%0A--%3E%0D%0A%7D%7D&preloadtitle=&summary=New+note&nosummary=true)

Retrieved from "<https://community.bistudio.com/wiki?title=callExtension&oldid=377814>"

[Categories](offline_stub "Special:Categories"):

* [Scripting Commands](offline_stub "Category:Scripting Commands")
* [Introduced with Arma 2: Operation Arrowhead version 1.60](offline_stub "Category:Introduced with Arma 2: Operation Arrowhead version 1.60")
* [Arma 2: Operation Arrowhead: New Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: New Scripting Commands")
* [Arma 2: Operation Arrowhead: Scripting Commands](offline_stub "Category:Arma 2: Operation Arrowhead: Scripting Commands")
* [Take On Helicopters: Scripting Commands](offline_stub "Category:Take On Helicopters: Scripting Commands")
* [Arma 3: Scripting Commands](offline_stub "Category:Arma 3: Scripting Commands")
* [Command Group: System](offline_stub "Category:Command Group: System")

Hidden category:

* [Maintenance/RV](offline_stub "Category:Maintenance/RV")