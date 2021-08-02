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
TODO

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