Instructions page for FPConsole. Alternatively, you can also see the instructions [here](https://github.com/dungwinux/fpconsole#instructions). Instructions in this wiki page have more details but that's it.  
In this wiki page, we will assume that you call FPConsole from the terminal using `fpconsole`. Each terminal has its own way of calling a program (i.e. In PowerShell, it's `.\fpconsole`. In Linux terminal, it's `./fpconsole`). So if you see an example like `fpconsole -fs myfile.pas` and you are using PowerShell, consider typing `.\fpconsole -fs myfile.pas` to get the example to work.
## Table of contents
1. [Generic options](#generic-options)
2. [Passing a Pascal command as argument](#passing-a-pascal-command-as-argument)
3. [Execute Pascal commands in a text file](#execute-pascal-commands-in-a-text-file)
4. [Compile and execute a Pascal source file](#compile-and-execute-a-pascal-source-file)
5. [Create a new Pascal source file, edit it, and run it](#create-a-new-pascal-source-file-edit-it-and-run-it)
6. [Creating additional files](#creating-additional-files)
    1. [Specifying Pascal units](#specifying-pascal-units)
    2. [Specifying user-defined types](#specifying-user-defined-types)
    3. [Specifying constants](#specifying-constants)
    4. [Specifying variables](#specifying-variables)
## Generic options
FPConsole 1.5 does not have any generic option.  
However, in version 1.2.2 and 1.3, there is a generic option `-h`, which prints out FPConsole's help page, and then FPConsole terminates:
```
fpconsole -h
```
So, typing `fpconsole -h` in your terminal (or command prompt, whatever) will print out something like this:  
```
INFO: FPConsole is a tool helps you directly write input and get output in Free Pascal Compiler
To be easy, you can directly write input right in param or copy it in file
Sometime, when there is error or forever-loop and the program exited not properly, you can look back the code in %TMP%\FPConsole Folder
All FPConsole Switch:
[blank]:   Read Function and Procedure by input
-c     :   Clear temp
-fs    :   Read the Whole File in Formatted Type (.pas)
-f     :   Read Text File with only Funcion and Procedure
-h     :   Show This Help
FPConsole is an Open-Source Program. Github:FPConsole
```
In version 1.5, if you want to get help, don't specify any argument:
```
fpconsole
```
## Passing a Pascal command as argument
```
fpconsole [command]
```
in which `[command]` is a Pascal command. I.e. `fpconsole "write('Hello World');"`  
You can only pass **one** Pascal command. If you specify two or more Pascal commands, FPConsole will only take the first one. So `./fpconsole "Writeln('Hello, World');" "Writeln('Hello, World');"` is the same as `fpconsole "write('Hello World');"`.
## Execute Pascal commands in a text file
```
fpconsole -f [filename]
```
in which `[filename]` is the name of a text file. The text file should only contain Pascal commands to be executed as the main program, without the `begin` and `end` keyword.
An example of such text files:
```
Writeln('There''s no need for Begin and End');
Readln;
```
Save it as test.txt, and when we execute `fpconsole -f test.txt`, we should get something like this printed to the console:
```
FPConsole 171106-2027 - Created by Winux8YT3
TEMP Folder: /tmp/FPConsole
Find FPC (Default):TRUE
FPC Dir:/usr/bin/fpc
[OUTPUT]
There's no need for Begin and End


--------------------
Execution Time: 1.5639996388927102 s
Process Exited with Exit code 0
```
In version 1.5, you can also pass arguments. Save this file as test.txt :
```
Writeln('We got yo arguments!');
Writeln('Here''s the first one: ' + ParamStr(1));
Writeln('The rest is ignored. You understand it now anyway.');
```
and when we execute `fpconsole -f test.txt myarg`, we should get an output like this:
```
FPConsole 171106-2027 - Created by Winux8YT3
TEMP Folder: /tmp/FPConsole
Find FPC (Default):TRUE
FPC Dir:/usr/bin/fpc
[OUTPUT]
We got yo arguments!
Here's the first one: myarg
The rest is ignored. You understand it now anyway.

--------------------
Execution Time: 0.0109999906271696 s
Process Exited with Exit code 0
```
## Compile and execute a Pascal source file
```
fpconsole -fs [filename]
```
in which `filename` is the name of a Pascal source file (.PAS extension).  
This switch is available in FPConsole version 1.2.2 and up.  
Example: `fpconsole -fs fpconsole.pas` (Yes! You can do that.)  
Again, in version 1.5, you can specify arguments.  
Example: `./fpconsole -fs fpconsole.pas -fs fpconsole.pas`
## Create a new Pascal source file, edit it, and run it
```
fpconsole -fe
```
Using the switch `-fe` creates a new Pascal source file in the program's temporary file folder, and open the default text editor on your operating system to edit it (On Windows, it's Notepad. On GNU/Linux, it's nano.). Upon exiting the editor, FPConsole will compile that source file and run it.  
This switch is only available in FPConsole version 1.5.
## Creating additional files
In case your Pascal code needs certain units, user-defined types, constants, or variables, then as an alternative of editing the source file, you can also specify them by creating additional files.
### Specifying Pascal units
To specify Pascal units that your code needs, create a file and name it `_unit.dat`, and write the name of those units there, each seperate with a comma, and the file needs to be ended with a comma, as well.  
By default, FPConsole imports some units for you, so you don't need to specify them (In version 1.5, FPConsole imports `CRT` and `SysUtils` by default. In earlier versions, it imports `CRT` only). But, if you were to execute a Pascal command that used another unit, say, the `DOS` unit, you could specify that unit in `_unit.dat`.  
For instance, the `GetEnv` function is one of the `DOS` unit's functions. If you type `fpconsole "Writeln(GetEnv('PATH'))"` without specifying the `DOS` unit in `_unit.dat`, you will get compile error:
```bash
$ ./fpconsole "Writeln(GetEnv('PATH'))"
FPConsole 171107-1739 - Created by Winux8YT3
TEMP Folder: /tmp/FPConsole
Find FPC (Default):TRUE
FPC Dir:/usr/bin/fpc
[OUTPUT]
[ERROR] COMPILE ERROR
$
```
Now, create a file with the name `_unit.dat` with the following content (notice that a comma is placed at the end of the file):
```
DOS,
```
and when you type the same command, you won't get compile error. This is an example output:
```bash
$ ./fpconsole "Writeln(GetEnv('PATH'))"
FPConsole 171107-1739 - Created by Winux8YT3
TEMP Folder: /tmp/FPConsole
Find FPC (Default):TRUE
FPC Dir:/usr/bin/fpc
[OUTPUT]
/home/novak_topofus/bin:/home/novak_topofus/.local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games:/snap/
bin

--------------------
Execution Time: 0.0120001612231135 s
Process Exited with Exit code 0
$
```
### Specifying user-defined types
User-defined types are defined using the `TYPE` keyword in Pascal. To specify your user-defined types, create a text file and name it `_type.dat`.  
Below is an example of a `_type.dat` file:
```pascal
A = Array[1..100] of Integer;
Date = Integer;
```
By default, in version 1.5, FPConsole specifies `_Int` as a user-defined type `Integer`, and in earlier versions, it specifies `Int` as a user-defined type `Integer`.
### Specifying constants
Constants can be specified in the text file `_const.dat`.  
For example, let this be the content of our `_const.dat`:
```
AnswerToEverything = 42;
```
And when we execute `fpconsole "Writeln('The answer to everything is: ', AnswerToEverything)"`, we should get an output like the following:
```
FPConsole 171107-1739 - Created by Winux8YT3
TEMP Folder: /tmp/FPConsole
Find FPC (Default):TRUE
FPC Dir:/usr/bin/fpc
[OUTPUT]
The answer to everything is: 42

--------------------
Execution Time: 0.0099998200312257 s
Process Exited with Exit code 0
```
By default, in version 1.5, FPConsole specifies `_Def` with a string value named `FPConsole` as a constant, and in earlier versions, it specifies `_Default` with a string value named `FPConsole`.
### Specifying variables
Variables can be specified in the text file `_var.dat`. Below is an example of the content of that file:
```
s: String;
i, j, m, n: Integer;
```
By default, in version 1.5, FPConsole specifies `_boo` as a boolean variable. In the first official release and version 1.1 final, however, FPConsole specifies `_nuStr` as a string, `_nInt` as an integer, and `_nReal` as a real number, by default. In version 1.2.2 and 1.3, it keeps defining those variables, plus `_nText` as a `text`.