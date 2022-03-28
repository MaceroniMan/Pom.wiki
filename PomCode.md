# About PomCode
PomCode is a Assembly language written in JSON. It has a very small set of instructions, that can be used to do math, check if, print to screen, and many other things.

# Structure
The structure of PomCode is a some JSON dict. They keys are strings and the values are lists.

## Keys
The keys are how PomCode knows where it is and where to jump by incrementing its count after every command except any kind of jump command.   
The keys are strings that go in numerical order. However, if using jump functions, as long as the program position never hits an invalid count value, they can be any number.

## Values
The values are 2 length long lists. They are how PomCode assembles what command to run and what parameters they take.

### First Value
The first value will always be an int of either `1` or `2`.   
A value of `1` tells to run the last assembled command as well as start assembling a new command. If it is the first command it skips the _run last command_ step.   
A value of `2` means that it represents a value. If it is after the first command (a value of `1`) then it will be append as a argument.

### Second Value
The second value represents the value.    
If the first value is a `1`, the second value must be a int representing what command is going to be run.   
If the first value is a `2`, the second value can be a int or a string depending on what the argument is.

An example of the structure is below.   
```python
{ 
  "0" : [2, "H"], # Key always starts with a string of 0
  "1" : [2, "i"], # Values must start with a int, either 1 or 2
  "2" : [1, 8],   # Values that start with a 1 must end with a number
  "3" : [2, 0],   # Values that start with a 2 can end with a string or a number
  "4" : [1, 8],   # This is the start of a command
  "5" : [2, 1],   # This is a parameter for the command
  "6" : [1, 0]    # All PomCode must have a EXIT signal (0) somewhere
}
```
This example will print "Hi" to the command line. **Note: Remember to remove the comments from the example above.**

# Commands
There is a small list of commands for PomCode.   

* `0` **STOP**

* `1` **COPY** `(arg1, location)` to `(arg2, location)`

* `2` **SET** `(arg1, location)` as `(arg2, char)`

* `3` **JUMP** `(arg1, location)`

* `4` **IF** `(arg1, location)` - `(arg2, location)` `(arg3, int[1, 2, 3, 4, 5, 6])` `(arg4, location)` - `(arg5, location)` do JUMP `(arg6[optional], location)` else JUMP `(arg7, location)`

* `5` **RREAD** register answer to `(arg1, location)` - `(arg2, location)` on line `(arg3[optional], int)`

* `6` **RSET** `(arg1, location)` - `(arg2, location)` from memory to `(arg3, int[1 or 2])` in register

* `7` **MATH** `(arg1, char[+, -, *, /])` register values 1 and 2

* `8` **PRINT** char in `(arg1, location)`

* `9` **FLUSH** the output buffer

* `10` **GET** user input and put it `(arg1, location)` with `(arg2, int)` length

* `11` **TYPE** change `(arg1, location)` type to the type of `(arg2, int[1-string or 2-int])`