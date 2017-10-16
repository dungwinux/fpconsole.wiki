Welcome to the fpconsole wiki!

Follow below headers to find the perfect help or look into the sidebar beside to quickly got what you need.

# Quick Q&A

- What is FPConsole ?
> FPConsole is a tool that helps you directly write codes and get output with the Free Pascal Compiler (you can download it [here](https://freepascal.org/)). In other words, it is a debugging tool.
- _**Moore**_ details
> To make it easy, you can directly compile code as the argument or write it in a file. If that's not enough, go have a look at **[Feature](https://github.com/dungwinux/fpconsole/wiki/Home/_edit#feature)**
- As what you said, how can I compile code from source file ?
> Use `./fpconsole -f [Any File with any Extension]`
- No, I want to compile from a complete code source
> Then use `./fpconsole -fs [Any File with .pas Extension]` instead.
- Where does my code go ?
> You can review the code in %TMP%\FPConsole folder as we use it for your storing your code locally. Usually it will automatically be cleared except there is an error or an infinite loop and the program exited improperly. You can clear Temp folder remotely with `./fpconsole -c`.
- What's the latest version?
> _Release_: **[1.3](https://github.com/dungwinux/fpconsole/releases/tag/v1.3)** | _Working_: **1.5** _(We haven't release this yet so keep waiting)_
- How can I got this help offline ?
> Type in `./fpconsole -h` in Command Prompt or Terminal.

# Feature
- Test Code block files
- Test whole source file
- Test some cut-off functions, commands
- (1.5+) Open Editor to edit source before testing
- And More Being Updated...
# Basic Instruction
- Being Updated...
# Code Details

This place consists of everythings in source so that developer (you) can easily edit it.

## Global variables
- `dir` is a string locate the path to Free Pascal Compiler (ex. C:\path\to\fpc\fpc.exe on Windows)
- `fname` is the file name (without file extension) of the Pascal source code file (& its object & executable files) that the program deals with
- `tmp` is a string locate the path of the program's temporary folder, where the code is compiled, under a directory specified by TEMP (on Windows) and /tmp on Linux

## procedure ReadDat
Reads data from .dat files and write a complete Pascal source code to the temp source code file.  
Note: unit.dat, type.dat, const.dat are user's manually created files, the program will read them only when they are available.

## function Get
Attempt to find FPC, assuming the user put FPC in its default home directory.  
On Windows, it should be `C:\FPC\[FPC version name]\bin\i386-win32\fpc.exe`  
On Linux, it should be `/usr/bin/fpc`  
Return true if FPC is found in the FPC default home directory, false otherwise.

## function Find
Function for finding FPC executable in a given directory s.  
Return true if FPC is found, false otherwise.

## function sysFind
Look for FPC in directories specified by the PATH variable.  
Return true if FPC is found in any of the directories, false otherwise.

## function Execute
Compile the source code created and execute the output binary. Should remove the source code file (.pas), the object file (.o) and the executable (.exe) after execution.

## procedure Clear
Clear the temporary folder.  
In case the program causes a Runtime Error, the program will automatically stop working too (We have not yet implemented the error raising)

## More coming in next update . . .
