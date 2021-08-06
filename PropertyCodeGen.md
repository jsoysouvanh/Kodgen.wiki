## Index

- [Introduction](#introduction)
- [Create a PropertyCodeGen](#create-a-propertycodegen)
- [Override methods](#override-methods)
  - [initialize](#propertycodegeninitialize)
  - [shouldGenerateCode](#propertycodegenshouldgeneratecode-virtual-pure)
  - [generateCode](#propertycodegengeneratecode-virtual-pure)
- [Add a PropertyCodeGen to a CodeGenModule](#add-a-propertycodegen-to-a-codegenmodule)

## Introduction
In Kodgen, properties can be attached to entities (when [marking the entity](https://github.com/jsoysouvanh/Kodgen/wiki/Mark-entities-for-parsing)):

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
First, let's create a new class that inherits from PropertyCodeGen:

```cpp
#include <Kodgen/CodeGen/PropertyCodeGen.h>

class ExamplePropertyCodeGen : public kodgen::PropertyCodeGen
{
};
```
> Note: Some CodeGenUnit classes require to inherit from a different class when creating a PropertyCodeGen. Make sure to refer to the used CodeGenUnit documentation.

## Override methods
There are 3 methods we can override, including 2 that MUST be overridden.

### PropertyCodeGen::initialize
Used to optionally initialize stuff before the generation process starts (called only once per unit). Can abort the current unit generation process by returning false.

```cpp
bool initialize(CodeGenEnv& env) noexcept override
{
    //Initialize stuff here
    return true;
}
```

### PropertyCodeGen::shouldGenerateCode (virtual pure)
The shouldGenerateCode is used to determine whether or not the PropertyCodeGen class should generate code for the passed entity/property. The class will generate code only if shouldGenerateCode returns true. When false is returned, the [generateCode method](#propertycodegengeneratecode-virtual-pure) will not be called for the entity/property pair.  

For example, let's say we want to generate code for the "ExampleProperty" property, when this property is attached to a struct or class:

```cpp
bool shouldGenerateCode(kodgen::EntityInfo const& entity, kodgen::Property const& property, kodgen::uint8 /* propertyIndex */) const noexcept override
{
    //entityTypeOverlap is a helper method to check if 2 EEntityType enum values overlap
    return property.name == "ExampleProperty" && entityTypeOverlap(entity.entityType, kodgen::EEntityType::Struct | kodgen::EEntityType::Class);
}
```

### PropertyCodeGen::generateCode (virtual pure)
The generateCode method is called if the [shouldGenerateCode method](#propertycodegenshouldgeneratecode-virtual-pure) previously returned true for a given entity/property pair. Just like the [CodeGenModule::generateCode method](https://github.com/jsoysouvanh/Kodgen/wiki/CodeGenModule#codegenmodulegeneratecode), this method returns a boolean that indicates whether the code generation succeeded or not. The generated code must be appended to the result string passed in 5th parameter. We can access the entity and property information, and safely cast the CodeGenEnv to a more concrete CodeGenEnv type according to the [CodeGenUnit::createCodeGenEnv](https://github.com/jsoysouvanh/Kodgen/wiki/Write-your-own-CodeGenUnit#codegenunitcreatecodegenenv) returned type.

```cpp
bool generateCode(kodgen::EntityInfo const& entity, kodgen::Property const& property, kodgen::uint8 propertyIndex, kodgen::CodeGenEnv& env, std::string& inout_result) noexcept override
{
    inout_result += entity.name + " entity has a " + property.name + " with " + std::to_string(property.arguments.size()) + " arguments.";
}
```

## Add a PropertyCodeGen to a CodeGenModule
To make a PropertyCodeGen generate code, it must be added to a [[CodeGenModule]] that should itself be registered to a [[CodeGenUnit]]. To add a PropertyCodeGen to a CodeGenModule, [just use the CodeGenModule::addPropertyCodeGen](https://github.com/jsoysouvanh/Kodgen/wiki/CodeGenModule#register-propertycodegen) in the CodeGenModule constructor.