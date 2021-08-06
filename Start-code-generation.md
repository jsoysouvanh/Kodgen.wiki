Once you have setup the CodeGenMgr, FileParser and CodeGenUnit, with some code that may look like this:

```cpp
//You can implement your own logger with the kodgen::ILogger interface
#include <Kodgen/Misc/DefaultLogger.h>
#include <Kodgen/Parsing/FileParser.h>
#include <Kodgen/CodeGen/CodeGenManager.h>
#include "ExampleCodeGenUnit.h"
#include "ExampleCodeGenModule.h"

//...

kodgen::DefaultLogger logger;

//FileParser
kodgen::FileParser fileParser;
fileParser.logger = &logger;
//Setup the FileParser here

//CodeGenUnit
ExampleCodeGenUnit codeGenUnit;
codeGenUnit.logger = &logger;
//Setup your code gen unit here

//CodeGenModule
ExampleCodeGenModule codeGenModule;
codeGenUnit.addModule(codeGenModule);

//CodeGenMgr
kodgen::CodeGenManager codeGenMgr;
codeGenMgr.logger = &logger;
//Setup the CodeGenManager here
```

You can kick-off the generation process by calling the CodeGenMgr::run method:

```cpp
kodgen::CodeGenResult genResult = codeGenMgr.run(fileParser, codeGenUnit);
```

The 3rd and 4th parameters are optional, and respectively give the possibility to force the regeneration of all files, and control the number of threads to run during the code generation.  

Check the CodeGenResult to get information about the generation:

```cpp
if (genResult.completed)
{
    logger.log("Generation completed successfully in " + std::to_string(genResult.duration) + " seconds.");
}
else
{
    logger.log("An error happened during code generation. Check the logs for more information.", kodgen::ILogger::ELogSeverity::Error);
}
```
