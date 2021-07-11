## Introduction

This section is here to provide a brief description of each of the available settings. Some FileParser settings **MUST** be set for it to work correctly, but most of them are purely optional. You can retrieve and manipulate FileParser settings through the ParsingSettings class, which you can get with the following lines:

```cpp
#include <Kodgen/Parsing/FileParser.h>

//...

kodgen::FileParser fileParser;
kodgen::ParsingSettings& settings = fileParser.getSettings();

//Manipulate settings here
```

### Required settings
#### ParsingSettings::_projectIncludeDirectories

TODO

#### ParsingSettings::_compilerExeName

TODO

### Optional settings
#### ParsingSettings::shouldParseAllEntities

TODO

#### ParsingSettings::shouldAbortParsingOnFirstError

TODO

#### ParsingSettings::shouldLogDiagnostic

TODO

## Load settings from a TOML file
TODO

