- [Create a MacroCodePropertyGen]()
- [Override methods](#override-methods)
  - [initialize](#initialize)
  - [shouldGenerateCode](#shouldgeneratecode)
  - [preGenerateCode](#pregeneratecode)
  - [postGenerateCode](#postgeneratecode)
  - [generateHeaderFileHeaderCode](#generateheaderfileheadercode)
  - [generateClassFooterCode](#generateclassfootercode)
  - [generateHeaderFileFooterCode](#generateheaderfilefootercode)
  - [generateSourceFileHeaderCode](#generatesourcefileheadercode)
- [Tips](#tips)

## Introduction
The MacroPropertyCodeGen inherits from [the PropertyCodeGen class](PropertyCodeGen).


## Create a MacroPropertyCodeGen
To create a new MacroPropertyCodeGen, you must inherit from MacroPropertyCodeGen instead of PropertyCodeGen:

```cpp
#include <Kodgen/CodeGen/Macro/MacroPropertyCodeGen.h>

class ExamplePCG : public kodgen::MacroPropertyCodeGen
{
};
```

## Override methods
Note that the [PropertyCodeGen::generateCode method](PropertyCodeGen#propertycodegengeneratecode-virtual-pure) is sealed (final), so we must override the other methods to generate code.

### initialize
[Same as PropertyCodeGen::initialize](PropertyCodeGen#propertycodegeninitialize).  
However, make sure you call the MacroPropertyCodeGen base implementation instead of the PropertyCodeGen's one:

```cpp
bool initialize(kodgen::CodeGenEnv& env) noexcept override
{
    if (kodgen::MacroPropertyCodeGen::initialize(env))
    {
        //Initialize stuff here
        //Return true if initialization has been completed successfully, else false
        return true;
    }

    return false;
}
```

### shouldGenerateCode
[Same as PropertyCodeGen::shouldGenerateCode](PropertyCodeGen#propertycodegenshouldgeneratecode-virtual-pure).  
The method is virtual pure so it must be overridden.

### preGenerateCode
Called once before generating code for an eligible entity. Returns false to abort the code generation for the running CodeGenUnit.

```cpp
bool preGenerateCode(kodgen::EntityInfo const& entity, kodgen::Property const& property, kodgen::uint8 propertyIndex, kodgen::MacroCodeGenEnv& env) noexcept override
{
    //Do some stuff
    return true; //return false if you want to abort the code generation for the running unit
}
```

### postGenerateCode
Called once after generating code for an entity. Returns false to abort the code generation for the running CodeGenUnit.

```cpp
bool preGenerateCode(kodgen::EntityInfo const& entity, kodgen::Property const& property, kodgen::uint8 propertyIndex, kodgen::MacroCodeGenEnv& env) noexcept override
{
    //Do some stuff
    return true; //return false if you want to abort the code generation for the running unit
}
```

### generateHeaderFileHeaderCode
This method generates code for the attached entity in the HeaderFileHeader location ([see this section for more info about code generation locations](Code-injection)). Returns false to abort the code generation for the running CodeGenUnit.

```cpp
bool generateHeaderFileHeaderCode(kodgen::EntityInfo const& entity, kodgen::Property const& property, kodgen::uint8 propertyIndex, kodgen::MacroCodeGenEnv& env, std::string& inout_result) noexcept override
{
    //TODO: Append generated code to inout_result here
    return true; //or return false if failure + abort
}
```

### generateClassFooterCode
This method generates code for the attached entity in the ClassFooter location ([see this section for more info about code generation locations](Code-injection)). Note that this method is called only for properties attached to structs, classes, or struct/class nested entities. Returns false to abort the code generation for the running CodeGenUnit.

```cpp
bool generateClassFooterCode(kodgen::EntityInfo const& entity, kodgen::Property const& property, kodgen::uint8 propertyIndex, kodgen::MacroCodeGenEnv& env, std::string& inout_result) noexcept override
{
    //TODO: Append generated code to inout_result here
    return true; //or return false if failure + abort
}
```

### generateHeaderFileFooterCode
This method generates code for the attached entity in the HeaderFileFooter location ([see this section for more info about code generation locations](Code-injection)). Returns false to abort the code generation for the running CodeGenUnit.

```cpp
bool generateHeaderFileFooterCode(kodgen::EntityInfo const& entity, kodgen::Property const& property, kodgen::uint8 propertyIndex, kodgen::MacroCodeGenEnv& env, std::string& inout_result) noexcept override
{
    //TODO: Append generated code to inout_result here
    return true; //or return false if failure + abort
}
```

### generateSourceFileHeaderCode
This method generates code for the attached entity in the SourceFileHeader location ([see this section for more info about code generation locations](Code-injection)). Returns false to abort the code generation for the running CodeGenUnit.

```cpp
bool generateSourceFileHeaderCode(kodgen::EntityInfo const& entity, kodgen::Property const& property, kodgen::uint8 propertyIndex, kodgen::MacroCodeGenEnv& env, std::string& inout_result) noexcept override
{
    //TODO: Append generated code to inout_result here
    return true; //or return false if failure + abort
}
```

## Tips
### Tip 1
You can use the MacroCodeGenEnv::getSeparator() method to insert spaces and generate human-readable (and more easily debuggable) code.  
[See this section for more details](MacroCodeGenModule#tip-1).