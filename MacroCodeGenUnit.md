## Index
- [MacroCodeGenUnitSettings](#MacroCodeGenUnitSettings)
  - [_generatedHeaderFileNamePattern](#_generatedheaderfilenamepattern)
  - [_generatedSourceFileNamePattern](#_generatedsourcefilenamepattern)
  - [_classFooterMacroPattern](#_classfootermacropattern)
  - [_headerFileFooterMacroPattern](#_headerfilefootermacropattern)

## Introduction
The MacroCodeGenUnit class is a CodeGenUnit implementation used to generate code to inject into your C++ files. It takes [MacroCodeGenUnitSettings](#macrocodegenunitsettings) instead of standard CodeGenUnitSettings and only accepts [[MacroCodeGenModule]].

## MacroCodeGenUnitSettings
The MacroCodeGenUnitSettings inherits the [CodeGenUnitSettings](#CodeGenUnit settings) settings, and introduce 4 more settings. We can assign MacroCodeGenUnitSettings to a MacroCodeGenUnit using the setSettings method:

```cpp
kodgen::MacroCodeGenUnit codeGenUnit;
kodgen::MacroCodeGenUnitSettings settings;

codeGenUnit.setSettings(settings);
```

### _generatedHeaderFileNamePattern
The generatedHeaderFileNamePattern setting defines the name of generated header files according to their original file name. All ##FILENAME## contained in the pattern will be replaced by the original file name (without extension). Default value is "##FILENAME##.h.h".

```cpp
settings.setGeneratedHeaderFileNamePattern("##FILENAME##.generated.h.h");
```

For example, if we have a file called "Example.h" and use it with the pattern "##FILENAME##.generated.h.h, the generated header file will be called "Example.generated.h.h (to include last in the Example.h file).

### _generatedSourceFileNamePattern
The generatedSourceFileNamePattern setting defines the name of generated source files according to their original file name. All ##FILENAME## contained in the pattern will be replaced by the original file name (without extension). Default value is "##FILENAME##.src.h".

```cpp
settings.setGeneratedSourceFileNamePattern("##FILENAME##.generated.src.h");
```

For example, if we have a file called "Example.h" and use it with the pattern "##FILENAME##.generated.src.h, the generated source file will be called "Example.generated.src.h (to include last in the Example.cpp file).

### _classFooterMacroPattern
The classFooterMacroPattern setting defines the name of the macro generated for each [marked](Mark-entities-for-parsing) struct and class. All ##CLASSNAME## and ##CLASSFULLNAME## contained in the pattern will be replaced respectively by the struct/class name and struct/class full name. The full name is composed of the name of each nested entity until the struct or class separated by underscores (see the following example):

```cpp
//Example.h
#include "Generated/Example.generated.h.h"

namespace ExampleNamespace Namespace()
{
    class Class() Example
    {
        //Class content here

        //Insert class generated macro here
    };
}
```

```cpp
settings.setClassFooterMacroPattern("##CLASSNAME##_GENERATED"); //output Example_GENERATED
settings.setClassFooterMacroPattern("##CLASSFULLNAME##_GENERATED"); //output ExampleNamespace_Example_GENERATED
```

> **Note:** ##CLASSFULLNAME## is useful to avoid macro ambiguity between 2 classes having the same name in different namespaces.

### _headerFileFooterMacroPattern
The headerFileFooterMacroPattern setting defines the name of the macro to insert at the end of each parsed file. All ##FILENAME## contained in the pattern will be replaced by the original file name (without extension). Default value is "File_##FILENAME##_GENERATED".

```cpp
settings.setHeaderFileFooterMacroPattern("File_##FILENAME##_GENERATED");
```

```cpp
//Example.h
#include "Generated/Example.generated.h.h"

//Write some stuff here

File_Example_GENERATED //Generated header file footer macro
```