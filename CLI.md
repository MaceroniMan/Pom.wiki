# PomCode Commands
## Running a PomCode JSON file
To run a PomCode JSON file (see here), use `pom -pc pomcode.json`. This tells Pom to run the contents of `pomcode.json` through the PomCode interpreter.  
**Note: The command `pom --pom_code ect.` does the same thing.**

# Pom Language Commands

## Compiling a Pom File
To compile a Pom file, use `pom -c main.poml main`. This tells Pom to compile (-c) `main.poml` and put the compiled script in the file of `main`.  
**Note: The command `pom --compile ect.` does the same thing.**

## Running a Pom File
To run a compiled Pom file (for this we will be using the above `main` file), use `pom main`. This tells Pom to run the file of `main`.  

# Misc Commands

## Display Help Menu
To display the CLI help menu, use `pom -h` or `pom --help`.