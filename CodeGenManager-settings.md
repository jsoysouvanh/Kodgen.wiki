- [Introduction](#introduction)
- [CodeGenManagerSettings](#codegenmanagersettings)
  - [_toProcessFiles](codegenmanagersettings_toprocessfiles)
  - [_ignoredFiles](codegenmanagersettings_ignoredfiles)

## Introduction
This section is here to provide a brief description of each of the available settings for the CodeGenManager class. Those settings are hinting the CodeGenManager about what files should be processed during the code generation. You can manipulate CodeGenManager settings through the CodeGenManagerSettings class, publicly accessible through a CodeGenManager instance as follows:

```cpp
#include <Kodgen/CodeGen/CodeGenManager.h>

//...

kodgen::CodeGenManager codeGenMgr;
kodgen::CodeGenManagerSettings& settings = codeGenMgr.settings;

//Do stuff with settings here
```

## CodeGenManagerSettings
### CodeGenManagerSettings::_toProcessFiles
Collection of (absolute or relative to the working directory) paths to files that must be processed by the CodeGenManager. All files contained there will be processed no matter what other settings are.  
Use the **CodeGenManagerSettings::addToProcessFile**, **CodeGenManagerSettings::removeToProcessFile**, **CodeGenManagerSettings::clearToProcessFiles** and **CodeGenManagerSettings::getToProcessFiles** methods to set the collection. Note that only valid files can be added through the **addToProcessFile** method, so you won't be able to add non-existing or invalid files. You might check the returned boolean value to make sure the file was successfully added.

```cpp
settings.addToProcessFile("path/to/someFile.h"); //Add a file for code generation
settings.removeToProcessFile("path/to/someFile.h"); //Remove the file we've just added... interesting
settings.clearToProcessFiles(); //Remove all files from the collection

//In case you want to inspect files to process
settings.getToProcessFiles();
```

### CodeGenManagerSettings::_ignoredFiles