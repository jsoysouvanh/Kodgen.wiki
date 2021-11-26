- [Create a MacroCodeGenModule](#create-a-macrocodegenmodule)
- [Override methods](#override-methods)
  - [clone](#clone)
  - [getGenerationOrder](#getgenerationorder)
  - [initialGenerateCode](#initialgeneratecode)
  - [finalGenerateCode](#finalgeneratecode)
  - [preGenerateCodeForEntity](#pregeneratecodeforentity)
  - [postGenerateCodeForEntity](#postgeneratecodeforentity)
  - [generateHeaderFileHeaderCodeForEntity](#generateheaderfileheadercodeforentity)
  - [generateClassFooterCodeForEntity](#generateclassfootercodeforentity)
  - [generateHeaderFileFooterCodeForEntity](#generateheaderfilefootercodeforentity)
  - [generateSourceFileHeaderCodeForEntity](#generatesourcefileheadercodeforentity)
- [Tips](#tips)

## Introduction
The MacroCodeGenModule inherits from the [CodeGenModule class](CodeGenModule). It only accepts [[MacroPropertyCodeGen]], and provides a few more methods to override to generate code.

## Create a MacroCodeGenModule
To create a new MacroCodeGenModule, you must inherit from MacroCodeGenModule instead of CodeGenModule:

```cpp
#include <Kodgen/CodeGen/Macro/MacroCodeGenModule.h>

class ExampleCGM : public kodgen::MacroCodeGenModule
{
};
```

## Override methods
### clone
[Same as CodeGenModule::clone](CodeGenModule#codegenmoduleclone)

### getGenerationOrder
[Same as CodeGenModule::getGenerationOrder](CodeGenModule#codegenmodulegetgenerationorder).

### initialGenerateCode
The `initialGenerateCode` method is sealed in the `MacroCodeGenModule` implementation. Instead, 3 methods are called once to initially generate code in each location:
  - `initialGenerateHeaderFileHeaderCode`
  - `initialGenerateHeaderFileFooterCode`
  - `initialGenerateSourceFileHeaderCode`

```cpp
bool initialGenerateHeaderFileHeaderCode(kodgen::MacroCodeGenEnv& env, std::string& inout_result) noexcept override
{
    //Generate code at the beginning of the generated header file header
    //...

    return true;
}
```

### finalGenerateCode
The `finalGenerateCode` method is sealed in the `MacroCodeGenModule` implementation. Instead, 3 methods are called once to generate code in each location:
  - `finalGenerateHeaderFileHeaderCode`
  - `finalGenerateHeaderFileFooterCode`
  - `finalGenerateSourceFileHeaderCode`

```cpp
bool finalGenerateHeaderFileHeaderCode(kodgen::MacroCodeGenEnv& env, std::string& inout_result) noexcept override
{
    //Generate code at the end of the generated header file header
    //...

    return true;
}
```

### preGenerateCodeForEntity
Called once before generating code for each entity. Returns false to abort the code generation for the running `CodeGenUnit`.

```cpp
bool preGenerateCodeForEntity(kodgen::EntityInfo const& entity, kodgen::MacroCodeGenEnv& data) noexcept override
{
    //Do some stuff
    return true; //return false if you want to abort the code generation for the running unit
}
```

### postGenerateCodeForEntity
Called once after generating code for each entity. Returns false to abort the code generation for the running `CodeGenUnit`.

```cpp
bool postGenerateCodeForEntity(kodgen::EntityInfo const& entity, kodgen::MacroCodeGenEnv& data) noexcept override
{
    //Do some stuff
    return true; //return false if you want to abort the code generation for the running unit
}
```

### generateHeaderFileHeaderCodeForEntity
This method generates code for the given entity in the HeaderFileHeader location.  
Check the [CodeGenModule::generateCodeForEntity method documentation](CodeGenModule#generatecodeforentity) for more info on the returned value.

```cpp
kodgen::ETraversalBehaviour generateHeaderFileHeaderCodeForEntity(kodgen::EntityInfo const& entity, kodgen::MacroCodeGenEnv& env, std::string& inout_result) noexcept override
{
    //Generate some code here by appending it to inout_result
    return kodgen::ETraversalBehaviour::Recurse;
}
```

### generateClassFooterCodeForEntity
This method generates code for the given entity in the ClassFooter location.  
Check the [CodeGenModule::generateCodeForEntity method documentation](CodeGenModule#generatecodeforentity) for more info on the returned value.

```cpp
kodgen::ETraversalBehaviour generateClassFooterCodeForEntity(kodgen::EntityInfo const& entity, kodgen::MacroCodeGenEnv& env, std::string& inout_result) noexcept override
{
    //Generate some code here by appending it to inout_result
    return kodgen::ETraversalBehaviour::Recurse;
}
```

### generateHeaderFileFooterCodeForEntity
This method generates code for the given entity in the HeaderFileFooter location.  
Check the [CodeGenModule::generateCodeForEntity method documentation](CodeGenModule#generatecodeforentity) for more info on the returned value.

```cpp
kodgen::ETraversalBehaviour generateHeaderFileFooterCodeForEntity(kodgen::EntityInfo const& entity, kodgen::MacroCodeGenEnv& env, std::string& inout_result) noexcept override
{
    //Generate some code here by appending it to inout_result
    return kodgen::ETraversalBehaviour::Recurse;
}
```

### generateSourceFileHeaderCodeForEntity
This method generates code for the given entity in the SourceFileHeader location.  
Check the [CodeGenModule::generateCodeForEntity method documentation](CodeGenModule#codegenmodulegeneratecodeforentity) for more info on the returned value.

```cpp
kodgen::ETraversalBehaviour generateSourceFileHeaderCodeForEntity(kodgen::EntityInfo const& entity, kodgen::MacroCodeGenEnv& env, std::string& inout_result) noexcept override
{
    //Generate some code here by appending it to inout_result
    return kodgen::ETraversalBehaviour::Recurse;
}
```

## Tips
### Tip 1
You can use the MacroCodeGenEnv::getSeparator() method to insert spaces and generate human-readable (and more easily debuggable) code. It basically returns a backspace or backspace + \ depending on the generation location (if the code is generated in a macro, backspace + \ is returned).

```cpp
kodgen::ETraversalBehaviour generateClassFooterCode(kodgen::EntityInfo const* entity, kodgen::MacroCodeGenEnv& env, std::string& inout_result) noexcept override
{
    inout_result += "void someFunction(){}";
    inout_result += "void someFunction2(){}";

    return kodgen::ETraversalBehaviour::Recurse;
}
```

The above would generate something like:

```cpp
#define GENERATED_MACRO \
  void someFunction(){}void someFunction2(){}
```

Now, if we decide to use separators:

```cpp
kodgen::ETraversalBehaviour generateClassFooterCode(kodgen::EntityInfo const* entity, kodgen::MacroCodeGenEnv& env , std::string& inout_result) noexcept override
{
    inout_result += "void someFunction(){}" + env.getSeparator();
    inout_result += "void someFunction2(){}";

    return kodgen::ETraversalBehaviour::Recurse;
}
```

```cpp
#define GENERATED_MACRO \
  void someFunction(){} \
  void someFunction2(){}
```

### Tip 2
The default implementation for the 4 code generation methods return ETraversalBehaviour::Break, so one must override at least one of [generateHeaderFileHeaderCode](#generateheaderfileheadercode), [generateClassFooterCode](#generateclassfootercode), [generateHeaderFileFooterCode](#generateheaderfilefootercode) or [generateSourceFileHeaderCode](#generatesourcefileheadercode) to give a specific traversal behaviour to the module. The less restrictive returned [traversal behaviour](CodeGenModule#codegenmodulegeneratecode) will always have the priority over the others.   

The priority order is: AbortWithFailure > AbortWithSuccess > Recurse > Continue > Break.