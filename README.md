# ML-to-C-Translator
C-based ML-to-C transpiler that compiles and runs ML code automatically
This C program is a lightweight ML-to-C transpiler and executor. It reads an .ml source file, translates it into equivalent C11 code,
compiles it using GCC, executes the result, and removes temporary files afterward — providing a clean end-to-end translation workflow.

WHAT THE PROGRAM DOES:
Reads a custom .ml file with statements like print, return, and variable assignments.
Translates it into valid C11 syntax with corresponding functions.
Compiles and executes the generated C code automatically.
Cleans up temporary files after successful execution.

SKILLS AND KNOWLEDGE DEMOSTRATED: 
C file handling and parsing using fgets, sscanf, and string functions.
Dynamic file generation and process handling using system() and remove().
Knowledge of compiler workflow — source → compile → execute → cleanup.
Error handling, temporary file management, and automation concepts.
