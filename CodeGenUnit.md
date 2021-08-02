The CodeGenUnit class has 3 main tasks:
- Tell whether the generated code is up-to-date or not for a given file;
- Call the [[CodeGenModule]]::generateCode method on each module/entity pair and store the generated code;
- Write the generated code to one or multiple files;

It's up to the user to define how those 3 tasks are fulfilled with some method overrides.

## Index
- [[CodeGenUnit settings]]
- [[Write your own CodeGenUnit]]