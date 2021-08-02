- [Create your class](#create-your-class)
- [Custom settings](#custom-settings)
- [Override methods](#override-methods)

This section is a complete step-by-step tutorial to create your own CodeGenUnit class.

## Create your class
The first step is to create a new class inheriting from kodgen::CodeGenUnit:

```cpp
#include <Kodgen/CodeGen/CodeGenUnit.h>

class ExampleCodeGenUnit : public kodgen::CodeGenUnit
{
};
```

## Custom settings
Your CodeGenUnit class will likely need a few more data from the user to work. For example, you might let the user decide the name of the generated files. If that is the case, you will have to create a new class inheriting from kodgen::CodeGenUnitSettings:

```cpp
#include <Kodgen/CodeGen/CodeGenUnitSettings.h>

class ExampleCodeGenUnitSettings : public kodgen::CodeGenUnitSettings
{
    //Add data / methods you want here
};
```

All the data we add in there will be available from the ExampleCodeGenUnit class. To use the new settings class with our ExampleCodeGenUnit class, we need to write our own setter. Having to write the setter ourselves is not the most convenient thing to do, but it has been designed this way to make sure the right class is provided to each CodeGenUnit without having to use RTTI (RunTime Type Information). In our case, we would write the following:

```cpp
#include <Kodgen/CodeGen/CodeGenUnit.h>
#include "ExampleCodeGenUnitSettings.h" //Include the settings class we've just written

class ExampleCodeGenUnit : public kodgen::CodeGenUnit
{
    void setSettings(ExampleCodeGenUnitSettings const& cguSettings)
    {
        //We have to set the CodeGenUnit::settings field in the setter
        settings = &cguSettings;
    }
};
```

We can now assert that the settings field contains a ExampleCodeGenUnitSettings instance, or null if the field has not been set. Therefore, we can safely cast settings to our concrete type and use it from inside the ExampleCodeGenUnit class:

```cpp
ExampleCodeGenUnitSettings const* concreteSettings = static_cast<ExampleCodeGenUnitSettings const*>(settings);
```

## Override methods
The CodeGenUnit class contains 4 virtual methods and 2 virtual pure methods. We will go through each of these methods and provide an in-depth explanation.

### CodeGenUnit::isUpToDate (virtual pure)
TODO

### CodeGenUnit::createCodeGenEnv
TODO

### CodeGenUnit::runCodeGenModuleOnEntity (virtual pure)
TODO

### CodeGenUnit::preGenerateCode
TODO

### CodeGenUnit::postGenerateCode
TODO

### CodeGenUnit::checkSettings
TODO