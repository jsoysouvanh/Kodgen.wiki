Setup and start the "macro" code generation is quite simple, but requires following a few steps.

First, we need to setup the file parser:
```cpp
#include <Kodgen/Misc/DefaultLogger.h>
#include <Kodgen/Parsing/FileParser.h>

//...

kodgen::FileParser fileParser;
kodgen::DefaultLogger logger;
kodgen::ParsingSettings parsingSettings;

//Either load the settings from a toml file, or setup differents settings manually
//parsingSettings.loadFromFile("path/to/settings/file.toml"); //TODO: Create a section to describe all properties available in a TOML file
parsingSettings.setCompilerExeName("clang");

fileParser.logger = &logger;
fileParser.settings = &parsingSettings;
```

Then, we need to setup the code gen unit. The specific code gen unit class to use for "macro" code generation is MacroCodeGenUnit:
```cpp
#include <Kodgen/CodeGen/Macro/MacroCodeGenUnit.h>
#include <Kodgen/CodeGen/Macro/MacroCodeGenUnitSettings.h>

//...

kodgen::MacroCodeGenUnit codeGenUnit;
kodgen::MacroCodeGenUnitSettings cguSettings;

//Again, you can load settings through the cguSettings.loadFromFile("...") method, or setup them manually
cguSettings.setOutputDirectory("path/to/Generated");

codeGenUnit.logger = &logger;
codeGenUnit.setSettings(&cguSettings);

//Add the code generation modules you want to use here
YourCodeGenModule codeGenModule;
codeGenUnit.addModule(codeGenModule);
```

Finally, we can setup the FileGenerator:
```cpp
#include <Kodgen/CodeGen/FileGenerator.h>
#include <Kodgen/CodeGen/FileGeneratorSettings.h>

//...

kodgen::FileGenerator fileGenerator;
kodgen::FileGeneratorSettings fileGenSettings;

//Again, load settings through the fileGenSettings.loadFromFile("...") method, or setup them manually
fileGenSettings.addToParseDirectory("path/to/header/files/directory");
fileGenSettings.addIgnoredDirectory("path/to/Generated"); //don't parse generated files
fileGenSettings.addSupportedExtension(".h"); //parse all .h files contained in toParseDirectories

fileGenerator.logger = &logger;
fileGenerator.settings = &fileGenSettings;
```

Once everything has been correctly setup, we can kick off the code generation process:
```cpp

//...

kodgen::FileGenerationResult genResult = fileGenerator.generateFiles(fileParser, codeGenUnit);

if (genResult.completed)
{
    logger.log("Generation completed successfully in " + std::to_string(genResult.duration) + " seconds.");
}
else
{
    logger.log("An error happened during code generation.", kodgen::ILogger::ELogSeverity::Error);
}
```