## Index
- [MacroCodeGenUnitSettings](#MacroCodeGenUnitSettings)
  - [_generatedHeaderFileNamePattern](#_generatedheaderfilenamepattern)
  - [_generatedSourceFileNamePattern](#_generatedsourcefilenamepattern)
  - [_classFooterMacroPattern](#_classfootermacropattern)
  - [_headerFileFooterMacroPattern](#_headerfilefootermacropattern)

## Introduction
The MacroCodeGenUnit class is a CodeGenUnit implementation used to generate code to inject into your C++ files. It takes [MacroCodeGenUnitSettings](#macrocodegenunitsettings) instead of standard CodeGenUnitSettings and only accepts [[MacroCodeGenModule]].

## MacroCodeGenUnitSettings
The MacroCodeGenUnitSettings inherits the [CodeGenUnitSettings](CodeGenUnit settings) settings, and introduce 4 more settings. You can assign MacroCodeGenUnitSettings to a MacroCodeGenUnit using the settings setter:

```cpp
kodgen::MacroCodeGenUnit codeGenUnit;
kodgen::MacroCodeGenUnitSettings settings;

codeGenUnit.setSettings(settings);
```

### _generatedHeaderFileNamePattern
The generatedHeaderFileNamePattern allows to define the name of the generated header file according to the original file name. To do so, we just have to insert ##FILENAME## in the pattern, and this part will be replaced by the original file name (without extension). Default value is "##FILENAME##.h.h".

```cpp
settings.setGeneratedHeaderFileNamePattern("##FILENAME##.generated.h.h");
```

For example, if we have a file called "ExampleFile.h" and use it with the pattern "##FILENAME##.generated.h.h, the generated header file will be called "ExampleFile.generated.h.h (to include last in the ExampleFile.h file).

### _generatedSourceFileNamePattern
The generatedSourceFileNamePattern allows to define the name of the generated source file according to the original file name. To do so, we just have to insert ##FILENAME## in the pattern, and this part will be replaced by the original file name (without extension). Default value is "##FILENAME##.src.h".

```cpp
settings.setGeneratedSourceFileNamePattern("##FILENAME##.generated.src.h");
```

For example, if we have a file called "ExampleFile.h" and use it with the pattern "##FILENAME##.generated.src.h, the generated source file will be called "ExampleFile.generated.src.h (to include last in the ExampleFile.cpp file).

### _classFooterMacroPattern
The classFooterMacroPattern allows to define the name of the macro generated for each [marked](Mark-entities-for-parsing) struct and class.

### _headerFileFooterMacroPattern
TODO