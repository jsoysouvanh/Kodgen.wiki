## Index

- [Introduction](#introduction)
- [Create a PropertyCodeGen](#create-a-propertycodegen)
- [Override methods](#override-methods)
  - [getGenerationOrder](#getgenerationorder)
  - [shouldGenerateCode](#shouldgeneratecode)
  - [initialGenerateCode](#initialgeneratecode)
  - [finalGenerateCode](#finalgeneratecode) 
  - [generateCodeForEntity](#generatecodeforentity-must-override)
- [Add a PropertyCodeGen to a CodeGenModule](#add-a-propertycodegen-to-a-codegenmodule)

## Introduction
In Kodgen, properties can be attached to entities (when [marking the entity](Mark-entities-for-parsing)):

```cpp
//The location of this file is based on the output directory we set in the CodeGenUnitSettings
#include "Generated/EntityMacros.h"

class Class(ExampleProperty1, ExampleProperty2) ExampleClass
{
};
```

Properties can also take arguments:

```cpp
//The location of this file is based on the output directory we set in the CodeGenUnitSettings
#include "Generated/EntityMacros.h"

class Class(ExampleProperty(Arg1, Arg2)) ExampleClass
{
};
```

The PropertyCodeGen class exists to catch and generate code for specific properties.

## Create a PropertyCodeGen
First, let's create a new class that inherits from `PropertyCodeGen`:

```cpp
#include <Kodgen/CodeGen/PropertyCodeGen.h>

class ExamplePropertyCodeGen : public kodgen::PropertyCodeGen
{
};
```
> Note: Some `CodeGenUnit` classes require to inherit from a different class when creating a `PropertyCodeGen`. Make sure to refer to the used `CodeGenUnit` documentation.

## Override methods
### getGenerationOrder
The **getGenerationOrder** method returns an integer defining in which order different code generators should execute. Code generators with a low generation order will execute first, and code generators with a high generation order will execute last. Code generators having the same generation order value will execute in an undefined order. The default value is 0, so you don't need to override this method if the generation order for your code generator doesn't matter.

```cpp
kodgen::int32 getGenerationOrder() const noexcept override
{
    //initialGenerateCode, generateCodeForEntity and finalGenerateCode for this class will run before default code generators
    return -1;
}
```

### shouldGenerateCode
The `shouldGenerateCode` is used to determine whether or not the `PropertyCodeGen` class should generate code for the passed entity/property. The class will generate code only if `shouldGenerateCode` returns true. When false is returned, the [generateCodeForEntity method](#generatecodeforentity-must-override) will not be called for the entity/property pair.
The default implementation returns true when the property has the same name as the property code generator name and the entity the property is attached to has a type matching with the `eligibleEntityMask` enum value used for constructing the `PropertyCodeGen`.

```cpp
bool shouldGenerateCode(kodgen::EntityInfo const& entity, kodgen::Property const& property, kodgen::uint8 propertyIndex) const noexcept override
{
    return PropertyCodeGen::shouldGenerateCode(entity, property, propertyIndex);
}
```

### initialGenerateCode
The `initialGenerateCode` method is called once at the very beginning of the generation process. It can be used to generate code that needs to be included only once per file. You can also use this method to initialize some data before starting generating code. Returning false will abort the code generation for the running `CodeGenUnit`. Try to log an explicit error that contains the reason of abort:

```cpp
bool initialGenerateCode(kodgen::CodeGenEnv& env, std::string& inout_result) noexcept override
{
    if (/* some problem occurs */)
    {
        //Log error message
        if (env.getLogger() != nullptr)
                env.getLogger()->log("Explicit error description.", kodgen::ILogger::ELogSeverity::Error);

        return false;
    }

    //Generate some code...
    inout_result += "Start generating code...";

    return true;
}
```

### finalGenerateCode
The `finalGenerateCode` method is called once after `generateCodeForEntity` has been called on each eligible entity/property pair of the parsed file. You can return false to abort code generation if anything is wrong. Try to log an explicit error that contains the reason of abort:

```cpp
bool finalGenerateCode(kodgen::CodeGenEnv& env, std::string& inout_result) noexcept override
{
    if (/* something went wrong */)
    {
        if (env.getLogger() != nullptr)
            env.getLogger()->log("Explicit error description.", kodgen::ILogger::ELogSeverity::Error);

        return false;
    }
        
    //Generate some final code...
    inout_result += "End code generation.";

    return true;
}
```

### generateCodeForEntity **(must override)**
The `generateCodeForEntity` method is called if the [shouldGenerateCode method](#shouldgeneratecode) previously returned true for a given entity/property pair. The generated code must be appended to the result string passed in 5th parameter.

```cpp
bool generateCodeForEntity(kodgen::EntityInfo const& entity, kodgen::Property const& property, kodgen::uint8 propertyIndex, kodgen::CodeGenEnv& env, std::string& inout_result) noexcept override
{
    if (/* something went wrong */)
    {
        if (env.getLogger() != nullptr)
            env.getLogger()->log("Explicit error description.", kodgen::ILogger::ELogSeverity::Error);

        return false;
    }

    inout_result += entity.name + " entity has a " + property.name + " property with " + std::to_string(property.arguments.size()) + " arguments.";

    return true;
}
```

## Add a PropertyCodeGen to a CodeGenModule
To make a PropertyCodeGen generate code, it must be added to a [[CodeGenModule]] that should itself be registered to a [[CodeGenUnit]]. To add a PropertyCodeGen to a CodeGenModule, [just use the CodeGenModule::addPropertyCodeGen](CodeGenModule#register-propertycodegen) in the CodeGenModule constructor.