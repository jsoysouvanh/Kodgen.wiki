Kodgen is architectured around 5 main classes:
- [[FileParser]]
- [[FileGenerator]]
- [[CodeGenUnit]]
- [[CodeGenModule]]
- [[PropertyCodeGen]]

Each of those classes intervenes in the generation flow as follow:  
//TODO: Insert image

1. First of all, the FileGenerator will analyze all files tagged for parsing to determine whether the generated code is up-to-date or not.
2. The content of each non-up-to-date file is parsed by a FileParser (can be multithreaded), and all entities are stored in a data structure.
3. Each data structure is then forwarded to a CodeGenUnit, that will dispatch code generation to the registered CodeGenModule:
    - During the pre-generation step, all the CodeGenModule and their PropertyCodeGen are initialized. The initialization can fail, in which case the generation process is aborted
    - Then, the CodeGenUnit will ask each registered CodeGenModule to generate code for each parsed C++ entity. It's up to the CodeGenModule to generate or not code for the forwarded entity. PropertyCodeGen might also generate code for the entity
    - During the post-generation step, the CodeGenUnit can manipulate the generated code. In most cases, it will generate one or multiple files and write the generated code, but it is completely up to your CodeGenUnit implementation.