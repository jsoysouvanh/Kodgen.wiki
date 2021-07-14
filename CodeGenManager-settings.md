- [Introduction](#introduction)
- [CodeGenManagerSettings](#codegenmanagersettings)
  - [_toProcessFiles](#codegenmanagersettings_toprocessfiles)
  - [_toProcessDirectories](#codegenmanagersettings_toprocessdirectories)
  - [_ignoredFiles](#codegenmanagersettings_ignoredfiles)
  - [_ignoredDirectories](#codegenmanagersettings_ignoreddirectories)
  - [_supportedExtensions](#codegenmanagersettings_supportedextensions)
  - [Example](#example)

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
Use the **addToProcessFile**, **removeToProcessFile**, **clearToProcessFiles** and **getToProcessFiles** methods to set the collection.

```cpp
settings.addToProcessFile("path/to/someFile.h"); //Add a file for code generation
settings.removeToProcessFile("path/to/someFile.h"); //Remove the file we've just added... interesting
settings.clearToProcessFiles(); //Remove all files from the collection

//In case you want to inspect processed files
settings.getToProcessFiles();
```

Note that only valid files can be added through the **addToProcessFile** method, so you won't be able to add non-existing or invalid files. You might check the returned boolean value to make sure the file was successfully added.

### CodeGenManagerSettings::_toProcessDirectories
Collection of (absolute or relative to the working directory) paths to directories that must be processed by the CodeGenManager. Directories are recursively processed, which means that all directories and files contained in processed directories are also considered for processing. Subdirectories contained in the [_ignoredDirectories](#codegenmanagersettings_ignoreddirectories) collection will not be processed. Ultimately, only files that are not part of [_ignoredFiles](#codegenmanagersettings_ignoredfiles) and have a valid extension (see [_supportedExtensions](#codegenmanagersettings_supportedextensions)) are forwarded to the code generation process.  
Use the **addToProcessDirectory**, **removeToProcessDirectory**, **clearToProcessDirectories** and **getToProcessDirectories** methods to set the collection.

```cpp
settings.addToProcessDirectory("path/to/some/directory"); //Add a directory to process
settings.removeToProcessDirectory("path/to/some/directory"); //Remove the directory we've just added... interesting
settings.clearToProcessDirectories(); //Remove all directories from the collection

//In case you want to inspect processed directories
settings.getToProcessDirectories();
```

Note that only valid directories can be added through the **addToProcessDirectory** method, so you won't be able to add non-existing or invalid directories. You might check the returned boolean value to make sure the directory was successfully added.

### CodeGenManagerSettings::_ignoredFiles
TODO

### CodeGenManagerSettings::_ignoredDirectories
TODO

### CodeGenManagerSettings::_supportedExtensions
TODO

### Example
TODO

## Load settings from a TOML file
TODO