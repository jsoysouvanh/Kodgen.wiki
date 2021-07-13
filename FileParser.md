As its name suggests, the FileParser class's role is to parse and extract C++ entities from C++ files. It can retrieve data about namespaces, enums, variables, functions, classes/structs, fields, and methods. By default, only entities tagged with a suitable macro will be parsed. The FileParser class is to use as is (there's no need to inherit/override anything), but some settings are available to customize its behavior.

## Index
- [[FileParser settings]]
- [[Mark entities for parsing]]