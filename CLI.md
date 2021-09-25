# PomCode Commands
## Running a PomCode JSON file
To run a PomCode JSON file (see here), use `pom -pc pomcode.json`. This tells Pom to run the contents of `pomcode.json` through the PomCode interpreter.  
**Note: The command `pom --pom_code ect.` does the same thing.**

# Pom Language Commands

## Compiling a Pom File
To compile a Pom file, use `pom -c main.poml main`. This tells Pom to compile (-c) `main.poml` and put the compiled script in the file of `main`.  
**Note: The command `pom --compile ect.` does the same thing.**

## Running a Pom File
To run a compiled Pom file (for this use the above `main` file), use `pom main`. This tells Pom to run the file of `main`.  

## Using the Preprocessor
Pom has a built-in preprocessor to handle in-line text replacement. To add a value to the list of replacements, append the argument `-r replace1 value1`. This tells the preprocessor to replace the `replace1` tag with `value1` while it is compiling. **Note: Can only be used while compiling.**   
**Note: The command `pom --replace ect.` does the same thing.**

### Preprocessor Tags
To make a tag that the preprocessor will understand, use the syntax `{{value}}`. For the example above, `{{replace1}}` would be replaced with `value1`. **Note: The preprocessor does no type safety so errors might occur**

# Misc Commands

## Display Pom Shell
Pom has a simple shell to write a Pom script and then run it right from the command line. To use the Shell, just use `pom` all by itself. The Shell also has extra commands to help with navigating the Shell.

### Running
To run the code that has been written, use `:run`. This will tell the Shell to run the written code through the compiler, and then execute the PomCode.

### Exiting
To exit the Shell, use `:ext`. This will shut down the Shell and discard any code that has been written.

### Resetting
To reset the Shell, use `:res`. This will discard the written code but keep the Shell open for use.

### Dumping
To dump the Shell, use `:dmp`. This will compile the contents of the Shell and dump the compiled PomCode to `shelldump`

## Display Help Menu
To display the CLI help menu, use `pom -h` or `pom --help`.

## Display Version
To display the current Pom version (version [0.3](https://github.com/MaceroniMan/Pom/releases/tag/v0.3) onward), use `pom -v` or `pom --version`.

## List/Copy Examples
To see all of the example scripts, or copy an example script (version [0.4](https://github.com/MaceroniMan/Pom/releases/tag/v0.4) onward), use `pom -ex` to list all of the example scripts, and then `pom -ex countex` where `countex` is the name of the example file.    
**Note: The command `pom --example` command does the same thing.**

# Pom Simple
Pom simple is an easy way to compile and run a `.poml` file. It is only available through the `.bat` or `.sh` file, so calling pom by itself will not work.

## Run
To compile and run a `.poml` file, use `pom sr main.poml`. This will compile and run `main.poml`.

## Help
To see the Pom Simple Command line help menu, use `pom sh`.
