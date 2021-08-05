- [Create your class](#create-your-class)
- [Custom settings](#custom-settings)
- [Override methods](#override-methods)
  - [isUpToDate (virtual pure)](#codegenunitisuptodate-virtual-pure)
  - [createCodeGenEnv](#codegenunitcreatecodegenenv)
  - [runCodeGenModuleOnEntity (virtual pure)](#codegenunitruncodegenmoduleonentity-virtual-pure)
  - [preGenerateCode](#codegenunitpregeneratecode)
  - [postGenerateCode](#codegenunitpostgeneratecode)
  - [checkSettings](#codegenunitchecksettings)

This section is a complete step-by-step tutorial to create your own CodeGenUnit class.

## Create your class
The first step is to create a new class inheriting from kodgen::CodeGenUnit:

```cpp
#include <string>
#include <Kodgen/CodeGen/CodeGenUnit.h>

class ExampleCodeGenUnit : public kodgen::CodeGenUnit
{
    private:
        //This variable is here to store the code generated during the generation process
        //You can of course use multiple strings to split the generated code
        std::string _generatedCode;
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
ExampleCodeGenUnitSettings const* castSettings = static_cast<ExampleCodeGenUnitSettings const*>(settings);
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
It is possible for a CodeGenUnit to share data and communicate with the CodeGenModule and PropertyCodeGen when generating code using the CodeGenEnv class. This method dynamically instantiates and returns a new instance of the type of CodeGenEnv to use.  Let's consider we want to share an integer variable to do some conditional stuff in a CodeGenModule and/or PropertyCodeGen. We first create our own CodeGenEnv:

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
ExampleCodeGenEnv* createCodeGenEnv() const noexcept override
{
    //The memory is later freed internally by Kodgen, you don't have to call delete yourself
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
This method defines how we want to generate code for each C++ entity/CodeGenModule pair.  
The most simple implementation looks like the following:

```cpp
kodgen::ETraversalBehaviour runCodeGenModuleOnEntity(kodgen::CodeGenModule& codeGenModule, kodgen::EntityInfo const& entity, kodgen::CodeGenEnv& env) noexcept override
{
    return codeGenModule.generateCode(&entity, env, _generatedCode);
}
```

We just call the generateCode method once with the provided module and entity, append the generated code to the ExampleCodeGenUnit::_generatedCode variable and return the result.  

An other possible implementation would be to call the generateCode method several times by altering the CodeGenEnv between each call like so:

```cpp
#include <Kodgen/CodeGen/CodeGenHelpers.h>

kodgen::ETraversalBehaviour runCodeGenModuleOnEntity(kodgen::CodeGenModule& codeGenModule, kodgen::EntityInfo const& entity, kodgen::CodeGenEnv& env) noexcept override
{
    ExampleCodeGenEnv& castEnv = static_cast<ExampleCodeGenEnv&>(env);

    castEnv.i = 0;
    kodgen::ETraversalBehaviour result1 = codeGenModule.generateCode(&entity, env, _generatedCode);

    castEnv.i = 42;
    kodgen::ETraversalBehaviour result2 = codeGenModule.generateCode(&entity, env, _generatedCode);

    return kodgen::CodeGenHelpers::combineTraversalBehaviours(result1, result2);
}
```

This time, for each entity the **CodeGenModule::generateCode** method is called twice with different ExampleCodeGenEnv states. Then, the result of the 2 **CodeGenModule::generateCode** calls is combined into a single result and returned. You can read more about the ETraversalBehaviour enum in [[this section]] (TODO). Just remember that you can combine multiple ETraversalBehaviour results in one using the **CodeGenHelpers::combineTraversalBehaviours** method (don't forget the include).

### CodeGenUnit::preGenerateCode
The preGenerateCode method runs just before [runCodeGenModuleOnEntity](#codegenunitruncodegenmoduleonentity-virtual-pure) is called on each module/entity pair. It allows to run pre-generation code. You can cancel the generation process for this unit by returning false. **If you override this method, you MUST call the base implementation since it performs internal initialization stuff.**

```cpp
bool preGenerateCode(kodgen::FileParsingResult const& parsingResult, kodgen::CodeGenEnv& env) noexcept override
{
    //Must call and check the base implementation result
    if (kodgen::CodeGenUnit::preGenerateCode(parsingResult, env))
    {
        //Write any pre-generation code here
        _generatedCode.clear();

        //Remember you can safely use your own CodeGenEnv and CodeGenSettings classes here with a simple cast
        ExampleCodeGenUnitSettings const* castSettings = static_cast<ExampleCodeGenUnitSettings const*>(settings);
        ExampleCodeGenEnv& castEnv = static_cast<ExampleCodeGenEnv&>(env);

        //Return true to continue the generation process, or false to cancel it
        return true;
    }

    return false;
}
```

### CodeGenUnit::postGenerateCode
The postGenerateCode method runs just after [runCodeGenModuleOnEntity](#codegenunitruncodegenmoduleonentity-virtual-pure) have been called on every module/entity pair, if the generation step ended successfully (postGenerateCode is not called if something goes wrong in the generation process). This is typically here that the generated code is written to one or multiple files.  
A simple implementation looks like this:

```cpp
#include <Kodgen/CodeGen/GeneratedFile.h>

bool postGenerateCode(kodgen::CodeGenEnv& env) noexcept override
{
    //Don't need to call the base implementation
    
    //Get the generated file path, you can of course use settings to determine the path
    fs::path generatedFilePath = env.getFileParsingResult()->parsedFile;
    generatedFilePath.replace_extension("generated.h");

    //GeneratedFile is a helper class to create and write stuff in a file
    //You can use something else to handle files creation and manipulation yourself
    kodgen::GeneratedFile generatedFile(generatedFilePath, env.getFileParsingResult()->parsedFile);

    //Write the generated code in the file
    generatedFile.writeLine(_generatedCode);

    return true;
}
```

### CodeGenUnit::checkSettings
The checkSettings method is called as soon as you call the CodeGenManager::run method. It is used to make sure the CodeGenUnit::settings variable content is valid. You can add any logic to check your own settings validity if necessary. **If you override this method, you MUST call the base implementation since it performs internal checks.**

```cpp
bool checkSettings() const noexcept override
{
    if (kodgen::CodeGenUnit::checkSettings())
    {
        ExampleCodeGenUnitSettings const* castSettings = static_cast<ExampleCodeGenUnitSettings const*>(settings);

        //Perform custom checks here, return true if everything is valid, else false to cancel the whole generation process
        return true;
    }

    return false;
}
```
> **Note:** This method is run once for the whole generation process, not once per created CodeGenerationUnit.