--Assignment2 :
#Overview 
*I used fork() : to create a new process resulting in a Parent Process and
 a Child Process.

*I used GCC: to compile the program and generate its output.

*I created a Makefile: to organize all the programs and compile 
them all together using a single command <make>.

#structure: 
*process_creation.c :create new process by using fork () ,
handle the parent process ,child process,process failure .

*simple_program.c: A simple program consisting of two files:
File 1: Contains a function that prints a specific word.
File 2: Contains the main() function, which calls the function
from File 1 to produce the output.
The ldd command is used to
display the shared libraries that the program depends on.

*makefile:Automate the compilation process,
Compile multiple C programs using one command: make.

*ansewers.txt:It explains the code and the basic concepts,
such as the Linker and Loader, 
along with explaining and clarifying the remaining lab examples.

#Requirements:
gcc:to compile c 
make:run program in makefile automaticly.

#compilation :
use make.

#How to Run :
open terminal 
write make :to compile all program.
run all programs using : ./name_program example:
./process_creation
