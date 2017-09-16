Welcome to the fpconsole wiki!

## Global variables
- dir is a string locate the path to Free Pascal Compiler (ex. C:\path\to\fpc\fpc.exe on Windows)
- fname is the file name (without file extension) of the Pascal source code file (& its object & executable files) that the program deals with
- tmp is a string locate the path of the program's temporary folder, where the code is compiled, under a directory specified by TEMP (on Windows) and /tmp on Linux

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

