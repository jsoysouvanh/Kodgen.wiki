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
The CodeGenUnit class contains 4 virtual methods and 2 virtual pure methods. We obviously have to implement the virtual pure methods, but we will probably also have to override the 4 others depending on what we are trying to achieve.

### CodeGenUnit::isUpToDate (virtual pure)
The **isUpToDate** method allows to evaluate whether a given file should run through the generation process or not. The method returning true means that the generated code is already up-to-date so the file won't be processed. Depending on how many files our code generation unit generates, the checks performed by this method should vary.  
For our example, let's consider the ExampleCodeGenUnit class generates a single file from the generated code:

```cpp
bool isUpToDate(fs::path const& sourceFile) const noexcept override
{
    //Get the name of the generated file - we can use our custom settings if needed
    //For the example, we consider generated files have the .h extension replaced by .generated.h
    fs::path generatedFile = sourceFile;
    generatedFile.replace_extension("generated.h");

    //The file is up-to-date if the generated file exists and is newer than the source file
    //Note: isFileNewerThan is a utility method provided by the CodeGenUnit class.
    return fs::exists(generatedFile) && isFileNewerThan(generatedFile, sourceFile);
}
```

### CodeGenUnit::createCodeGenEnv
It is possible for a CodeGenUnit to share data and communicate with the CodeGenModule when generating code using the CodeGenEnv class. This method dynamically instantiates and returns a new instance of the type of CodeGenEnv to use.  Let's consider we want to share an integer variable to do some conditional stuff in a CodeGenModule. We first create our own CodeGenEnv:

```cpp
#include <Kodgen/CodeGen/CodeGenEnv.h>

class ExampleCodeGenEnv : public kodgen::CodeGenEnv
{
    public:
        int i;
};
```

We then just have to return an instance of this class in the createCodeGenEnv method override:

```cpp
ExampleCodeGenEnv* createCodeGenEnv() const noexcept
{
    return new ExampleCodeGenEnv();
}
```

We can now safely cast the CodeGenEnv to a ExampleCodeGenEnv from the ExampleCodeGenUnit or any module registered to a ExampleCodeGenUnit to share data:

```cpp
//We can do that in any CodeGenUnit/CodeGenModule/PropertyCodeGen method providing a CodeGenEnv
ExampleCodeGenEnv& castEnv = static_cast<ExampleCodeGenEnv&>(env);

//Do stuff with castEnv
```

### CodeGenUnit::runCodeGenModuleOnEntity (virtual pure)
TODO

### CodeGenUnit::preGenerateCode
TODO

### CodeGenUnit::postGenerateCode
TODO

### CodeGenUnit::checkSettings
TODO