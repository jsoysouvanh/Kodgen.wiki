- [Create a MacroCodePropertyGen](#create-a-macropropertycodegen)
- [Override methods](#override-methods)
  - [getGenerationOrder](#getgenerationorder)
  - [shouldGenerateCode](#shouldgeneratecode)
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
The `MacroPropertyCodeGen` inherits from the [PropertyCodeGen class](PropertyCodeGen).


## Create a MacroPropertyCodeGen
To create a new `MacroPropertyCodeGen`, you must inherit from `MacroPropertyCodeGen` instead of `PropertyCodeGen`:

```cpp
#include <Kodgen/CodeGen/Macro/MacroPropertyCodeGen.h>

class ExamplePCG : public kodgen::MacroPropertyCodeGen
{
};
```

## Override methods
### getGenerationOrder
[Same as PropertyCodeGen::getGenerationOrder](PropertyCodeGen#getgenerationorder).

### shouldGenerateCode
[Same as PropertyCodeGen::shouldGenerateCode](PropertyCodeGen#shouldgeneratecode).

### initialGenerateCode
The `initialGenerateCode` method is sealed in the `MacroPropertyCodeGen` implementation. Instead, 3 methods are called once to initially generate code in each location:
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
The `finalGenerateCode` method is sealed in the `MacroPropertyCodeGen` implementation. Instead, 3 methods are called once to generate code in each location:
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
Called once before generating code for an eligible entity/property pair. Returns false to abort the code generation for the running `CodeGenUnit`.

```cpp
bool preGenerateCodeForEntity(kodgen::EntityInfo const& entity, kodgen::Property const& property, kodgen::uint8 propertyIndex, kodgen::MacroCodeGenEnv& env) noexcept override
{
    //Do some stuff
    return true; //return false if you want to abort the code generation for the running unit
}
```

### postGenerateCodeForEntity
Called once after generating code for an entity/property pair. Returns false to abort the code generation for the running CodeGenUnit.

```cpp
bool preGenerateCodeForEntity(kodgen::EntityInfo const& entity, kodgen::Property const& property, kodgen::uint8 propertyIndex, kodgen::MacroCodeGenEnv& env) noexcept override
{
    //Do some stuff
    return true; //return false if you want to abort the code generation for the running unit
}
```

### generateHeaderFileHeaderCodeForEntity
This method generates code for the attached entity in the HeaderFileHeader location ([see this section for more info about code generation locations](Code-injection)). Returns false to abort the code generation for the running CodeGenUnit.

```cpp
bool generateHeaderFileHeaderCodeForEntity(kodgen::EntityInfo const& entity, kodgen::Property const& property, kodgen::uint8 propertyIndex, kodgen::MacroCodeGenEnv& env, std::string& inout_result) noexcept override
{
    //TODO: Append generated code to inout_result here
    return true; //or return false if failure + abort
}
```

### generateClassFooterCodeForEntity
This method generates code for the attached entity in the ClassFooter location ([see this section for more info about code generation locations](Code-injection)). Note that this method is called only for properties attached to structs, classes, or struct/class nested entities. Returns false to abort the code generation for the running CodeGenUnit.

```cpp
bool generateClassFooterCodeForEntity(kodgen::EntityInfo const& entity, kodgen::Property const& property, kodgen::uint8 propertyIndex, kodgen::MacroCodeGenEnv& env, std::string& inout_result) noexcept override
{
    //TODO: Append generated code to inout_result here
    return true; //or return false if failure + abort
}
```

### generateHeaderFileFooterCodeForEntity
This method generates code for the attached entity in the HeaderFileFooter location ([see this section for more info about code generation locations](Code-injection)). Returns false to abort the code generation for the running CodeGenUnit.

```cpp
bool generateHeaderFileFooterCodeForEntity(kodgen::EntityInfo const& entity, kodgen::Property const& property, kodgen::uint8 propertyIndex, kodgen::MacroCodeGenEnv& env, std::string& inout_result) noexcept override
{
    //TODO: Append generated code to inout_result here
    return true; //or return false if failure + abort
}
```

### generateSourceFileHeaderCodeForEntity
This method generates code for the attached entity in the SourceFileHeader location ([see this section for more info about code generation locations](Code-injection)). Returns false to abort the code generation for the running CodeGenUnit.

```cpp
bool generateSourceFileHeaderCodeForEntity(kodgen::EntityInfo const& entity, kodgen::Property const& property, kodgen::uint8 propertyIndex, kodgen::MacroCodeGenEnv& env, std::string& inout_result) noexcept override
{
    //TODO: Append generated code to inout_result here
    return true; //or return false if failure + abort
}
```

## Tips
### Tip 1
You can use the MacroCodeGenEnv::getSeparator() method to insert spaces and generate human-readable (and more easily debuggable) code.  
[See this section for more details](MacroCodeGenModule#tip-1).