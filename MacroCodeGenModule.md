- [Create a MacroCodeGenModule](#create-a-macrocodegenmodule)
- [Override methods](#override-methods)
  - [clone](#clone)
  - [initialize](#initialize)
  - [getGenerationOrder](#getgenerationorder)
  - [preGenerateCode](#pregeneratecode)
  - [postGenerateCode](#postgeneratecode)
  - [generateHeaderFileHeaderCode](#generateheaderfileheadercode)
  - [generateClassFooterCode](#generateclassfootercode)
  - [generateHeaderFileFooterCode](#generateheaderfilefootercode)
  - [generateSourceFileHeaderCode](#generatesourcefileheadercode)
- [Tips](#tips)

## Introduction
The MacroCodeGenModule inherits from [the CodeGenModule class](CodeGenModule). It only accepts [[MacroPropertyCodeGen]], and provides a few more methods to override to generate code.

## Create a MacroCodeGenModule
To create a new MacroCodeGenModule, you must inherit from MacroCodeGenModule instead of CodeGenModule:

```cpp
#include <Kodgen/CodeGen/Macro/MacroCodeGenModule.h>

class ExampleCGM : public kodgen::MacroCodeGenModule
{
};
```

## Override methods
Note that the [CodeGenModule::generateCode method](CodeGenModule#codegenmodulegeneratecode) is sealed, so we must override the other methods to generate code.

### clone
[Same as CodeGenModule::clone](CodeGenModule#codegenmoduleclone)

### initialize
[Same as CodeGenModule::initialize](CodeGenModule#codegenmoduleinitialize).  
However, make sure you call the MacroCodeGenModule base implementation instead of the CodeGenModule's one:

```cpp
bool initialize(kodgen::CodeGenEnv& env) noexcept override
{
    if (kodgen::MacroCodeGenModule::initialize(env))
    {
        //Initialize stuff here
        //Return true if initialization has been completed successfully, else false
        return true;
    }

    return false;
}
```

### getGenerationOrder
[Same as CodeGenModule::getGenerationOrder](CodeGenModule#codegenmodulegetgenerationorder).

### preGenerateCode
Called once before generating code for each entity. Returns false to abort the code generation for the running CodeGenUnit.

```cpp
bool preGenerateCode(kodgen::EntityInfo const* entity, kodgen::MacroCodeGenEnv& data) noexcept
{
    //Do some stuff
    return true; //return false if you want to abort the code generation for the running unit
}
```

### postGenerateCode
Called once after generating code for each entity. Returns false to abort the code generation for the running CodeGenUnit.

```cpp
bool postGenerateCode(kodgen::EntityInfo const* entity, kodgen::MacroCodeGenEnv& data) noexcept
{
    //Do some stuff
    return true; //return false if you want to abort the code generation for the running unit
}
```

### generateHeaderFileHeaderCode
This method generates code for the given entity in the HeaderFileHeader location.  
Check the [CodeGenModule::generateCode method documentation](CodeGenModule#codegenmodulegeneratecode) for more info on the returned value.

```cpp
kodgen::ETraversalBehaviour generateHeaderFileHeaderCode(kodgen::EntityInfo const* entity, kodgen::MacroCodeGenEnv& env, std::string& inout_result) noexcept override
{
    //Generate some code here by appending it to inout_result
    return kodgen::ETraversalBehaviour::Recurse;
}
```

### generateClassFooterCode
This method generates code for the given entity in the ClassFooter location.  
Check the [CodeGenModule::generateCode method documentation](CodeGenModule#codegenmodulegeneratecode) for more info on the returned value.

```cpp
kodgen::ETraversalBehaviour generateClassFooterCode(kodgen::EntityInfo const* entity, kodgen::MacroCodeGenEnv& env, std::string& inout_result) noexcept override
{
    //Generate some code here by appending it to inout_result
    return kodgen::ETraversalBehaviour::Recurse;
}
```

### generateHeaderFileFooterCode
This method generates code for the given entity in the HeaderFileFooter location.  
Check the [CodeGenModule::generateCode method documentation](CodeGenModule#codegenmodulegeneratecode) for more info on the returned value.

```cpp
kodgen::ETraversalBehaviour generateHeaderFileFooterCode(kodgen::EntityInfo const* entity, kodgen::MacroCodeGenEnv& env, std::string& inout_result) noexcept override
{
    //Generate some code here by appending it to inout_result
    return kodgen::ETraversalBehaviour::Recurse;
}
```

### generateSourceFileHeaderCode
This method generates code for the given entity in the SourceFileHeader location.  
Check the [CodeGenModule::generateCode method documentation](CodeGenModule#codegenmodulegeneratecode) for more info on the returned value.

```cpp
kodgen::ETraversalBehaviour generateSourceFileHeaderCode(kodgen::EntityInfo const* entity, kodgen::MacroCodeGenEnv& env, std::string& inout_result) noexcept override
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