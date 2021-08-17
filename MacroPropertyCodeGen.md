- [Create a MacroCodePropertyGen]()
- [Override methods](#override-methods)
  - [initialize](#initialize)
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

> **Note:** Each MacroPropertyCodeGen **MUST** be copy-constructible.

## Override methods
Note that the [PropertyCodeGen::generateCode method](PropertyCodeGen#propertycodegengeneratecode-virtual-pure) is sealed (final), so we must override the other methods to generate code.

### initialize

### preGenerateCode

### postGenerateCode

### generateHeaderFileHeaderCode

### generateClassFooterCode

### generateHeaderFileFooterCode

### generateSourceFileHeaderCode

## Tips
### Tip 1
You can use the MacroCodeGenEnv::getSeparator() method to insert spaces and generate human-readable (and more easily debuggable) code.  
[See this section for more details](MacroCodeGenModule#tip-1).